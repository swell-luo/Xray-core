# Xray-core 代码导览（写给没学过 Go 的你）

> 本文档目标：不要求你懂 Go，只要求你懂一点点编程常识（比如学过 Python），就能看懂这个项目"长什么样"、"数据怎么流动"、"每个文件夹是干嘛的"。
>
> 阅读顺序建议：先看第 1、2 章建立大局观 → 跳到第 4 章看"一次请求的旅程" → 再按第 6 章的路线图逐个文件夹精读。

---

## 1. 这个项目是什么？

**Xray-core 是一个用 Go 语言写的"网络代理平台"**。

一句话理解：你在电脑上运行它，它就能把你的网络流量"接住"（入站），按照规则"加工"（路由、加密），再"转发"出去（出站）。

```
你的浏览器 ──► Xray 客户端(加密) ──► 互联网 ──► Xray 服务端(解密) ──► 目标网站
```

它支持很多"协议"（可以理解为不同的加密对话方式），比如 VLESS、VMess、Trojan、Shadowsocks、WireGuard 等——这就是代码里 `proxy/` 文件夹下那一堆子文件夹的由来。

**技术栈速览**（来自 `go.mod`）：
- 语言：Go 1.26
- 关键第三方库：`quic-go`（QUIC 协议）、`utls`（TLS 指纹伪装）、`grpc`（远程调用）、`wireguard`（VPN 协议）、`gvisor`（用户态网络栈）

---

## 2. 整体架构：一个"机场"的比喻

把 Xray 想象成一座国际机场，数据包就是旅客：

| 机场部门 | 对应代码目录 | 职责 |
|---|---|---|
| 航站楼入口 | `main/` | 程序入口，接收命令行指令（`xray run -c config.json`） |
| 机场运营总部 | `core/` | 创建和管理整个"机场"实例（Instance） |
| 值机柜台 | `app/proxyman/`（inbound） | 旅客（数据）从哪里进来 |
| 安检+海关 | `app/dispatcher/` + `app/router/` | 检查旅客身份（嗅探协议）、决定去哪个登机口（路由分流） |
| 问询处 | `app/dns/` | 查"地址簿"：把域名翻译成 IP 地址 |
| 登机口 | `app/proxyman/`（outbound） | 旅客从哪个口出去 |
| 各国航班 | `proxy/` | 不同的"航线"：VLESS、VMess、Trojan...（决定怎么加密包裹） |
| 跑道/公路 | `transport/` | 底层通道：TCP、WebSocket、gRPC、QUIC...（决定包裹走什么路） |
| 机场规章手册 | `features/` | 只写"规定"不干活：定义各部门必须遵守的接口 |
| 水电工具房 | `common/` | 全机场共用的工具：缓冲区、错误处理、加密小工具 |
| 建筑设计图 | `infra/conf/` | 解析你的 JSON/TOML/YAML 配置文件 |

**最重要的一条设计原则（记住这个，看代码就不会迷路）：**

> 依赖方向永远是从上往下：`main` → `core` → `app` → `proxy`/`transport` → `common`。
> 而 `features/` 只定义"接口"（规定每个岗位的职责），`app` 层拿着接口干活，不关心具体是哪个协议在实现。

用 Python 的话说：`features/` 里全是"抽象基类"（类似 `abc.ABC`），`proxy/` 里全是具体实现。这叫**依赖倒置**——高层模块（app）不依赖低层模块（proxy），两者都依赖抽象（features）。

---

## 3. 目录树详解（核心章节）

```
xray/
├── main/          ← 第 3.1 章：程序入口（你最先读这里）
├── core/          ← 第 3.2 章：实例管理
├── app/           ← 第 3.3 章：功能编排层（项目的"大脑"）
├── features/      ← 第 3.4 章：接口定义层（项目的"合同"）
├── proxy/         ← 第 3.5 章：协议实现层
├── transport/     ← 第 3.6 章：传输层
├── common/        ← 第 3.7 章：公共工具库
├── infra/         ← 第 3.8 章：配置解析
├── testing/       ← 第 3.9 章：测试辅助
├── go.mod / go.sum        ← Go 的"依赖清单"（类似 Python 的 requirements.txt + pipfile.lock）
├── .github/               ← CI/CD 自动构建脚本（GitHub Actions）
└── LICENSE / README.md    ← 许可证（MPL 2.0）与说明
```

### 3.1 `main/` —— 程序入口（"航站楼大门"）

```
main/
├── main.go              ← 一切开始的地方：main() 函数
├── run.go               ← "xray run" 命令：加载配置、启动服务器
├── version.go           ← "xray version" 命令
├── commands/            ← 其他子命令
│   ├── all/
│   │   ├── api/         ← xray api 命令：运行时查询统计、增删用户等
│   │   ├── convert/     ← 配置格式转换（JSON ↔ protobuf）
│   │   ├── tls/         ← 生成证书、测试 TLS 连通性
│   │   ├── uuid.go      ← 生成 UUID（用户身份标识）
│   │   ├── x25519.go    ← 生成 X25519 密钥对
│   │   └── wg.go        ← 生成 WireGuard 密钥
│   └── base/            ← 命令行框架（类似 Python 的 argparse/click）
├── confloader/          ← 加载配置文件（支持本地文件、HTTP、外部目录）
├── distro/all/          ← 【重要】注册所有模块的"总开关"文件
├── json/ toml/ yaml/    ← 三种配置格式的解析入口
```

**新手必懂点**：
- `main.go` 里的 `main()` 是 Go 程序的唯一入口，相当于 Python 脚本最顶层的代码。
- 第 8 行 `_ "github.com/xtls/xray-core/main/distro/all"` 这种下划线开头的 import 叫**空导入**：不直接用它的代码，只为触发它的 `init()` 函数（Go 的 `init()` 类似 Python 模块导入时自动执行的顶层代码）。`distro/all/all.go` 里写满了空导入，把所有协议、所有传输方式全部"注册"进系统——这是 Go 项目常见的"插件注册"手法。

### 3.2 `core/` —— 实例管理（"机场运营总部"）

```
core/
├── core.go       ← Instance 结构体：一个运行中的 Xray 实例
├── xray.go       ← 创建/关闭实例的 New()、Start()、Close()
├── config.go     ← LoadConfig()：加载配置（JSON/protobuf）
├── context.go    ← 在"上下文"里传递实例（Go 版的"全局变量"，但是安全传递）
├── functions.go  ← 高层便捷 API：StartInstance() 一键启动
└── mocks.go      ← 测试用的假实例
```

**新手必懂点**：
- Go 没有 Python 的可选参数/关键字参数，配置复杂对象靠 `Option` 函数模式（`core.New(config)`）。
- `context.Context` 是 Go 的精髓概念：一根"贯穿调用链的传递带"，上面挂着取消信号、超时、实例信息。可以理解为 Python 里到处传的一个特殊字典 `ctx`，但它是并发安全、可级联取消的。这个项目几乎所有函数的第一个参数都是 `ctx`。

### 3.3 `app/` —— 功能编排层（项目的"大脑"，最值得精读）

```
app/
├── dispatcher/       ← 【必读】总调度器：每个连接的生命周期管理
│   ├── default.go    ← DefaultDispatcher：收包→嗅探→路由→分发
│   └── sniffer.go    ← 流量嗅探：从数据内容判断是 HTTP/TLS/BitTorrent...
├── router/           ← 【必读】路由分流：决定流量走哪个出站
│   ├── router.go     ← 按"域名/IP/端口/协议"规则匹配
│   ├── condition.go  ← 各种匹配条件（域名后缀、IP 段、端口范围...）
│   └── strategy_*.go ← 负载均衡策略（随机/最快响应/最低负载）
├── dns/              ← DNS 解析：支持 DoH/DoQ/DTLS 多种加密查询
│   ├── dns.go        ← 并发查询多个 DNS 服务器，先回先用
│   └── nameserver_*.go ← 各种 DNS 服务器实现
├── proxyman/         ← 入站/出站管理器
│   ├── inbound/      ← 监听端口，接受连接
│   └── outbound/     ← 管理出站处理器，处理失败自动重试
├── policy/           ← 流量策略：限速、超时、连接数限制
├── stats/            ← 统计计数器：流量、在线用户数（API 查询用）
├── log/              ← 日志系统
├── observatory/      ← 出站健康检查：定时 ping 各服务器测质量
├── metrics/          ← Prometheus 监控指标暴露
├── fakedns/          ← FakeDNS：返回假 IP 加速代理流程，回头再查真 IP
├── reverse/          ← 反向代理（内网穿透场景）
├── commander/        ← gRPC 管理 API 服务端
└── version/          ← 版本上报
```

**dispatcher 是理解全项目的钥匙**：每个进来的连接都会被它处理，流程是 `接收 → 嗅探(这是什么流量?) → 路由(该走哪?) → 分发(交给对应出站)`。

### 3.4 `features/` —— 接口定义层（项目的"合同"）

```
features/
├── inbound/outbound.go   ← Inbound/Outbound 接口：必须实现 Process()
├── routing/router.go     ← Router 接口
├── dns/client.go         ← DNS 客户端接口
├── stats/stats.go        ← 计数器接口
└── ...
```

**新手必懂点**：
- Go 的 `interface` 是隐式实现的：不像 Python/Java 要写 `class Foo(Interface)`，Go 里只要你的结构体恰好拥有接口要求的那几个方法，它就自动"是"这个接口。这叫**鸭子类型**（走得像鸭子叫得像鸭子，那就是鸭子）——Python 佬应该很亲切，Go 只是把这件事写进了类型系统。
- 为什么单独建个文件夹放接口？→ 解耦。`app/dispatcher` 只 import `features`，不 import 具体的 `proxy/vless`，所以将来新增协议完全不用改 dispatcher 的代码。

### 3.5 `proxy/` —— 协议实现层（"各国航班"）

```
proxy/
├── vless/            ← 项目亲儿子协议（无加密开销，靠外层 TLS 保证安全）
│   ├── inbound/      ← 服务端逻辑：验证用户、解密请求头
│   ├── outbound/     ← 客户端逻辑：加密请求头、转发
│   ├── encoding/     ← 协议编解码
│   └── encryption/   ← X25519 / ML-KEM-768 抗量子加密握手
├── vmess/            ← 老牌协议（自带加密，支持 AES-128-GCM 等）
├── trojan/           ← 伪装成 HTTPS 的协议
├── shadowsocks/      ← 经典 SS 协议（含 2022 版）
├── shadowsocks_2022/ ← Shadowsocks 2022（修复了重放攻击的新版）
├── wireguard/        ← WireGuard VPN 协议
├── hysteria/         ← 基于 QUIC 的高速协议
├── http/ socks/      ← 明文代理协议（HTTP 代理 / SOCKS4/5）
├── blackhole/        ← "黑洞"出站：直接丢弃流量（屏蔽广告用）
├── freedom/          ← "自由"出站：直连，不经过任何代理
├── dokodemo/         ← "任意门"入站：把本地端口流量原样转走
├── loopback/         ← 回环出站：把流量送回本机另一个入站
├── tun/              ← TUN 网卡模式：接管系统全部流量（透明代理）
└── dns/              ← DNS 出站代理
```

**共同套路**（学会一个就懂全部）：每个协议都实现 `Process(ctx, link, dialer)` 方法——左边读入数据、加密、右边写出。入站(inbound)负责"解密+验证"，出站(outbound)负责"加密+转发"，像机场的出发层和到达层，同一个航站楼的两个方向。

### 3.6 `transport/` —— 传输层（"跑道与公路"）

```
transport/
├── internet/            ← 所有传输方式的总入口
│   ├── dialer.go        ← 统一拨号入口：出站连接都从这走
│   ├── system_dialer.go ← 直接调用操作系统 socket 建连接
│   ├── tcp_hub.go       ← 统一监听入口：入站端口都在这监听
│   ├── tcp/             ← 明文 TCP（通常配合 TLS 用）
│   ├── tls/             ← TLS 加密层（含 REALITY 依赖的证书逻辑）
│   ├── reality/         ← REALITY：伪装成访问真实网站的 TLS（本项目招牌）
│   ├── websocket/       ← WebSocket 传输（可过 CDN）
│   ├── grpc/            ← gRPC 传输
│   ├── httpupgrade/     ← HTTP Upgrade 传输
│   ├── splithttp/       ← XHTTP：分块多路 HTTP 传输（新一代 CDN 方案）
│   ├── kcp/             ← KCP（低延迟 UDP 可靠传输）
│   ├── quic/            ← QUIC 检测（配合 hysteria）
│   └── sockopt_*.go     ← 各操作系统的 socket 参数调优（每个系统一个文件）
└── pipe/                ← 内存管道：模块之间传数据的"传送带"
```

**proxy 和 transport 的关系**：proxy 决定"包裹里装什么、怎么加密"（应用层），transport 决定"包裹走高速还是国道"（传输通道）。可以自由组合，比如 VLESS over WebSocket over TLS。

### 3.7 `common/` —— 公共工具库（"水电工具房"）

```
common/
├── buf/         ← 【性能核心】缓冲区池：内存反复利用，避免频繁分配
├── mux/         ← 多路复用：把多条逻辑流塞进一条物理连接
├── errors/      ← 错误处理库（带上下文追踪，比原生 error 好用）
├── net/         ← 网络基础类型：地址、端口、目标（含各系统查进程名）
├── protocol/    ← 协议基础工具：TLS 嗅探、HTTP 头解析、用户体系
├── crypto/      ← 加密工具：AES/ChaCha20、认证头
├── session/     ← 会话：连接的"身份档案"（源 IP、用户、入站出站信息）
├── signal/      ← 信号工具：done(结束通知)、pubsub(发布订阅)、semaphore(信号量)
├── task/        ← 定时任务/周期任务
├── uuid/        ← UUID 生成与解析
├── geodata/     ← GeoIP/GeoSite 规则文件加载（分流时判断"这是哪个国家的 IP"）
├── singbridge/  ← 适配层：桥接 sagernet/sing 生态的库
├── platform/    ← 跨平台差异处理（Windows/Unix 文件路径等）
└── ...          ← 其他小工具
```

**新手必懂点（buf 为什么重要）**：
Go 和 Python 一样有垃圾回收（GC），但网络程序每秒收发上万个包，每次都 `make([]byte, 4096)` 会让 GC 疯狂工作导致卡顿。`common/buf` 用了**对象池**模式：用完的内存不扔，放回池子里下次接着用——相当于 Python 的 `queue.Queue` 预分配复用，是这个项目高性能的秘诀之一。

### 3.8 `infra/conf/` —— 配置解析（"建筑设计图"）

```
infra/conf/
├── conf.go          ← 配置总入口：JSON → 内部结构
├── xray.go          ← 顶层配置结构（对应 config.json 的每个字段）
├── dns.go           ← DNS 配置
├── router.go        ← 路由规则配置
├── vless.go         ← VLESS 配置（其他协议同理，一协议一文件）
├── transport_*.go   ← 传输层配置
└── json/ serial/    ← JSON 读取与序列化辅助
```

**两阶段配置**：用户写的人类友好 JSON（`infra/conf` 解析）→ 转换成机器高效处理的 protobuf 结构（`*.pb.go`）。`.pb.go` 文件都是**自动生成的**，千万别手改（它们由 `*.proto` 文件用 protoc 工具生成，`.proto` 是接口的"定义稿"）。

### 3.9 `testing/` —— 测试辅助

```
testing/
├── scenarios/   ← 端到端集成测试：真实起客户端+服务端跑各协议
├── mocks/       ← 各接口的假实现（用于单元测试隔离依赖）
└── servers/     ← 测试用的 HTTP/TCP/UDP 服务器
```

各包内部还有 `*_test.go` 文件——Go 的测试和源码放一起，文件名以 `_test.go` 结尾，用 `go test ./...` 运行，不需要 pytest 这种外部工具。

---

## 4. 一次请求的完整旅程（串起所有模块）

以"浏览器通过 Xray 客户端访问 `https://google.com`"为例：

```
 ①浏览器设置 SOCKS 代理 → ②Xray 在 1080 端口收到连接
        │
        ▼
[main] 程序启动时: main() → distro/all 注册全部模块 → core.New() 创建实例
        │
        ▼
[app/proxyman/inbound] SOCKS 入站接受连接，读出目标地址 google.com:443
        │
        ▼
[app/dispatcher] 接管连接，创建会话档案(common/session)
        │
        ├─► [app/dispatcher/sniffer] 嗅探前几个字节: 是 TLS ClientHello!
        ├─► [app/dns] 把 google.com 解析成 IP (并发查询多个DNS，先回先用)
        │
        ▼
[app/router] 匹配规则: "国外网站 → 走 proxy 出站"
        │
        ▼
[app/proxyman/outbound] 拿到名为 "proxy" 的出站处理器
        │
        ▼
[proxy/vless/outbound] 用 VLESS 协议打包: 目标地址 + 用户ID → 加密
        │
        ▼
[transport/internet/tls+reality] 套上 REALITY 伪装的 TLS 外壳
        │
        ▼
[transport/internet/dialer] 建立到你服务器的 TCP 连接，数据发出
        │
        ═══════ 互联网 ═══════
        │
        ▼
[服务端反向走一遍] transport 解包 → vless 解密验证 → router 决定
        │
        ▼
[proxy/freedom] 直连 google.com:443，原样转发，响应沿原路返回
```

---

## 5. Go 语言速成（给 Python 使用者的 7 个概念）

| Go 概念 | 一句话解释 | Python 类比 |
|---|---|---|
| `package` | 每个文件夹是一个包，文件夹名即包名 | 模块/module |
| 首字母大写 = 公开 | `Foo` 外部可用，`foo` 仅包内可用 | `__all__` 和 `_` 前缀约定 |
| `goroutine` | `go func()` 一行启动轻量线程 | `asyncio.create_task()`，但便宜得多，可以开几十万个 |
| `chan` (channel) | goroutine 之间传数据的管道 | `asyncio.Queue` |
| `defer` | 函数退出时必定执行（释放资源用） | `try/finally` 或 `with` |
| `error` 返回值 | 错误不抛异常，而是当返回值层层返回 | 没有 traceback 的 errno 风格 |
| `nil` | 空指针（对它取字段会崩溃） | `None`，但 Go 不会帮你捕获 |

**看代码时的两个提醒**：
1. 见到 `go someFunc(...)` 前面单独一个 `go`，意思是"开个新线程异步跑它，不等待"。
2. `if err != nil { return err }` 这个模式会刷屏——这就是 Go 的错误处理日常，不是 bug。

---

## 6. 新手阅读路线图

按依赖关系"从底层往上"或"从入口往下"都行，推荐**从入口往下**（先见森林再见树木）：

```
第 1 站  main/main.go (60行)          → 看程序怎么启动
第 2 站  main/run.go                   → 看配置怎么加载、服务怎么起
第 3 站  core/xray.go                  → 看 Instance 生命周期
第 4 站  app/proxyman/inbound/inbound.go → 看端口怎么监听
第 5 站  app/dispatcher/default.go     → 看连接怎么被调度分发（重点！）
第 6 站  app/router/router.go          → 看分流规则怎么匹配
第 7 站  proxy/blackhole/blackhole.go  → 最简单的协议(20行)，理解 Process() 签名
第 8 站  proxy/socks/                  → 稍复杂的明文协议
第 9 站  proxy/vless/                  → 核心协议 + 加密握手
第10 站  common/buf/ + common/mux/     → 性能核心：缓冲池与多路复用
```

**动手实验命令**：

```bash
go build ./...          # 编译整个项目（不用 IDE 也能验证代码没写坏）
go test ./app/dns/...   # 跑某个包的测试
go vet ./...            # 静态检查（类似 pylint）
go run ./main run -c config.json  # 直接运行
```

---

## 7. 常见疑问 FAQ

**Q: `.pb.go` 和 `.proto` 文件是什么？**
A: `.proto` 是用 Protobuf 语法定义的数据结构（Google 的序列化格式），`.pb.go` 是工具自动生成的 Go 代码。规则：**只改 .proto，然后重新生成，永远不手改 .pb.go**。

**Q: 为什么同一个功能有 `_linux.go` / `_windows.go` / `_darwin.go` 三个文件？**
A: Go 的"构建标签"机制：编译时按操作系统自动选择对应文件。比如 `find_process_windows.go` 在 Windows 编译时生效，其他系统用 `find_process_others.go`。这是 Go 处理跨平台的原生方案，不需要 `if platform ==` 这种运行时判断。

**Q: 入站(inbound)和出站(outbound)到底啥区别？**
A: 入站 = 别人连我（我是服务端视角）；出站 = 我连别人（我是客户端视角）。同一个 Xray 实例可以同时有多个入站和多个出站，流量从入站进来、被路由规则分配到某个出站离开。

**Q: 我该先看哪一行代码？**
A: `main/main.go` 第 11 行 `func main()`。整个几十万行的项目，一切都从这里开始。

---

*文档生成日期：2026-08-20 | 基于当前仓库代码结构编写*
