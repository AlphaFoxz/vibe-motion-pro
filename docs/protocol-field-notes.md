# 真机协议实测记录（2026-11-13，一天打通全链路）

本文档记录当天对真实网关（宝武 ArrayOS94）逐层打通过程中实证的协议细节。
所有结论都有真机日志或字节转储佐证，与 `docs/ghidra-tasks.md` 的静态逆向互补。

## 1. TLS 层

- **强制 TLS 1.2**：网关对 TLS 1.3"握手成功但请求装死"（原版 INI `TLSV_12=true` 实证）
- **ALPN `http/1.1` 必须声明**：前端是 `Reverse Proxy Server/2.8.1`，无 ALPN 时按 HTTP/2 语义丢弃 HTTP/1.1 文本（curl 对照 0.24s 返回 200 定位）
- **禁用会话复用**：AG 网关 resume 后的连接会被 RST（10054）
- 响应体为 `Transfer-Encoding: chunked`（无 Content-Length）

## 2. 登录（两跳）

1. **门户**（vpn.baowugroup.com）：`GET /` 种会话 → `GET /restservice/vpnLogin/getImage?d=&uuid=`（预校验前置，浏览器流程必经）→ `POST /restservice/vpnLogin/nextVpnNumberPhone`（`t=t&userCode=&pwd=&code=`）→ 期望 `{"message":"Success"}`
2. **AG 网关**（表单 action 解析自门户首页，vpntoken.baosteel.com）：`POST /prx/000/http/localhost/login`（`method=test&uname=&pwd=&authCode=`）→ 302 → `/welcome` + `ANsession<ts>` cookie

注意：POST 请求头必须以空行 `\r\n\r\n` 终止（缺失时服务器永远等待更多头）。

## 3. 隧道握手（AG 网关，同 cookie）

- `GET /prx/000/http/localhost/vpntunnel`，头：`Cookie: ANStandalone=true;<ANsession>`、`x-devtype`、`appid: SSPVPN`、`clientid`、`cpuid`、`hostname`、**`PAYLOAD-IP-VERSION: 6`（无条件携带——网关的载荷转发开关，缺失时控制帧正常但单播数据被静默丢弃）**
- 200（Server: ArrayOS94）后进入二进制帧模式：
  - 16B 帧头：`[0]=类型字符`，**长度字段在 `[12..16]`（LE）**（不是 [4..8]）
  - `P`（空载荷）→ `Q`（56B 二进制通用配置，内容待解析）
  - `T`（48B：本机 IP×5 + MAC）→ `U`（网络配置）
- **'U' 载荷 = JSON（带 tab/换行缩进，尾带 1 个 NUL 填充字节，解析前必须剔除）**：

```jsonc
{
  "resource_group_flag": 8,
  "client_ipv4": 1599363850,       // 小端 u32：to_le_bytes → 10.91.x.x
  "client_ipv4_mask": 15794175,    // → 255.255.240.0
  "include_network_resource": { "ipv4": [{"ip":..LE,"mask":..LE,"protocol":4,"port_type":2,"ports":[0,65535,0,0,0]}] },
  "exclude_network_resource": {...},
  "dns_servers": [{"ipv4": [..LE, ..LE]}]
}
```

- 未带 PAYLOAD-IP-VERSION 时 'U' 只有 1812B 截断 JSON（帧头声明 3548），全量 10986B

## 4. 数据面

- **裸 IP 直传**（无封装头），背靠背流式；解帧按 IPv4 总长/IPv6 载荷长切分
- **心跳 = 20B 伪 IPv4 包**（`45 00 00 14`，TTL=0、协议号 255、count=1、当日毫秒时间戳、隧道类型），**间隔 ~200ms**（原版 pktmon 实测 4.4/s；服务器 15s 无心跳判死）
- 网关对心跳/广播包回 `ICMP type=11`（TTL 超时，src=2.255.255.253）属正常现象，勿当作错误
- MTU 1400

## 5. Windows 系统集成（真机踩坑集）

- `route add` 参数必须逐个独立传递：合并 `addr mask x.x.x.x` 成一个参数时 route.exe 解析失败**且退出码仍为 0**（静默无路由）
- 路由必须显式 `if <索引>` 绑定 TUN：wintun IP 注册有竞态，否则路由落到物理网卡
- 装路由前先删同前缀旧路由：会话残留会与当前路由竞争（表现为 ping 时通时不通）
- wintun.dll 需随构建部署到 exe 旁（build.rs 自动拷贝，入库于 `crates/mp-daemon/wintun/`）
- Windows 新 TUN 网卡会自发 IPv6 ND / LLMNR / mDNS 广播进隧道，属噪音

## 6. 与本地代理工具（V2RayN 等）共存（2026-12-02 分析）

原版客户端的经典故障（用户报告）：连接后启动 V2RayN 并开 proxy 模式 → 原版断连
**并留下损坏的虚拟网卡（ping 127.0.0.1 失败，TCP/IP 栈被搞坏）**。根因与本项目差异：

### 原版为什么坏

1. **抢同一组全局注册表键**：原版数据面之外的"资源访问"依赖系统代理接管
   （`ArraySetIEProxySettingsW`，见 protocol-clues.md；vl3vpn.dll `http_proxy.c`
   运行期动态生成 PAC——`FindProxyForURL` 把匹配网段导到 `127.0.0.1:<port>`
   本地代理，见 decomp/vl3vpn.c @ FUN_1008f000 一带）。V2RayN proxy 模式写的
   正是同一组 WinINET 键（`HKCU\...\Internet Settings`），互相覆盖 → 原版代理
   路径被旁路 → 断连。
2. **断连清理不干净**：原版 = TAP 网卡（"Array Networks VPN Adapter"）+ 用户态
   lwIP 栈（vl3vpn.dll）。异常断开时 TAP 残留、lwIP 与协议栈绑定损坏 →
   `ping 127.0.0.1` 失败（典型 Winsock/TAP 栈损坏症状，需 winsock reset/重启）。

### 本项目为什么免疫（按层）

- **不碰系统代理**：L3 数据面是纯路由转发（split tunnel `route add`），控制
  通道/隧道是 `tokio TcpStream` + rustls 直连——不读 WinINET 设置。V2RayN
  系统代理模式对裸 TCP 连接零影响 → **该场景下不会断连**（原版故障的触发
  条件根本不存在）。
- **网卡换代**：wintun 0.14.1（WireGuard 驱动，随应用分发）。无 LSP、无
  用户态协议栈 → 结构上不可能损坏系统栈/环回；`should_forward` 出站过滤
  显式丢弃 127/8，隧道永不承载环回流量。
- **适配器生命周期自愈**（wintun 0.14 语义）：
  - 正常断开：`Adapter::Drop → WintunCloseAdapter` → **创建的适配器即删**
  - daemon 崩溃/被杀：DLL 加载时 `AdapterCleanupLegacyDevices`（DllMain）按
    属主进程存活性清理孤儿适配器 → 下次重连自动回收（其他 wintun 用户如
    V2RayN/sing-box 加载 DLL 时也会清）
  - SWD 软件设备非持久，重启不残留
- **路由/DNS 只动自己的**：路由显式绑定 `if <idx>` 且装前删残留（route_pre）；
  DNS 只设在 mp-tun 网卡本身（不全局劫持）→ 网卡删除即配置消失。
- **断连检测快且清理有多重兜底**：心跳 200ms×225=45s 判死 + 写阻塞 5s 看门狗；
  `reap_tunnel`（1s tick）→ TunLink::teardown（停读写线程 + 路由/DNS 逆序回滚）
  + 服务端 logout；`TunLink::Drop` 再兜底。

### 预期行为矩阵

| 场景 | 原版 | 本项目 |
|---|---|---|
| 已连接 → 开 V2RayN **系统代理**模式 | 断连 + 损坏网卡 | **不断连**（互不干扰，可共存） |
| 已连接 → 开 V2RayN **TUN**模式 | 断连 + 损坏网卡 | 断连（两 VPN 抢默认路由的固有冲突，~45s 判死）但**断得干净**：无残留网卡/路由/DNS，关掉后可立即重连 |
| 断连后立即重连 | 可能因残留路由/坏栈失败 | route_pre 清残留 + 全新 wintun 适配器 |

### 遗留边界

- daemon 侧自动重连未接线（`Engine::on_link_dead` 的 Reconnecting 状态机已实现
  但数据面死亡路径直接 `engine.stop()` 回 Disconnected）——TUN 模式冲突断开后
  需手动重连（重连本身无障碍）。
- daemon 被强杀时 DNS revert 可能残留（见 §6 遗留事项；实际影响极小，DNS 在
  网卡本身上）。

## 7. 遗留事项

- [ ] Q 帧 56B 二进制配置解析（MTU/能力位图？）
- [ ] TLS 严格证书校验（rootca pinning，替换 NoVerify）
- [ ] DNS 接管验证（U 帧已下发 10.250.243.11/.10，set_dns 已调用未真机验证域名解析）
- [ ] 断开时路由/DNS 回滚的边界情况（daemon 被杀时残留）
- [ ] HWID（cpuid 头）算法：vpnhwidtool_x64.exe 未分析
- [ ] 心跳 miss 上限与重连策略调优（当前 200ms×225）
- [ ] 真机验证 V2RayN 共存矩阵（§6 表格：系统代理不断连 / TUN 模式干净断开且
      `ping 127.0.0.1` 正常、`route print` 无残留、Get-NetAdapter 无 mp-tun、
      立即可重连）
