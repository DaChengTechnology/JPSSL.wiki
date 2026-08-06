# TLS socket 封装层

头文件：`include/tls_socket.hpp`，命名空间 `jpssl::tls`。

在消息级 TLS API（`tls.hpp`）之上提供跨平台（Windows Winsock / Linux POSIX）的 **TLS-over-TCP** 封装（TLS 1.3，[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)）：

- `tls_connection`：客户端 `connect(host, port, trust_store)` 或服务端 `server_handshake(cert_manager)` 完成 TLS 1.3 握手；`send` / `recv` 收发加密应用数据。
- 客户端默认**只信任系统信任库**：不传 `trust_store`（或传 `nullptr`）时自动通过 `tls_trust_store::from_system()` 加载系统 CA bundle，对服务端证书链执行 x509 验证（含主机名匹配），验证失败或系统信任库不可用则握手失败。
- `tls_listener`：`listen(port)` + `accept(conn, cert_manager)`，接受连接并自动完成服务端握手。
- record 层自动处理半包 / 粘包、握手消息封装与加密 record 透传。

## 服务端示例

```cpp
#include "tls_socket.hpp"
using namespace jpssl::tls;

// 准备证书管理器
tls_certificate_manager cert_mgr;
// ... add_certificate("example.com", ...) ...

tls_listener listener;
if (!listener.listen(443, "0.0.0.0")) {
    // 绑定失败
}

tls_connection conn;
if (listener.accept(conn, cert_mgr)) {   // accept 内自动完成 TLS 1.3 服务端握手
    std::vector<uint8_t> req;
    if (conn.recv(req)) {
        conn.send("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nok");
    }
}
```

## 客户端示例

```cpp
tls_connection conn;
// 默认只信任系统信任库（无需显式 trust_store）：
// 自动加载系统 CA bundle 并验证服务端证书链
if (conn.connect("example.com", 443)) {
    conn.send("GET / HTTP/1.1\r\nHost: example.com\r\n\r\n");

    std::vector<uint8_t> resp;
    if (conn.recv(resp)) {
        // resp 为完整应用消息（多条 record 已自动合并）
    }
}

// 也可显式指定自定义 CA 根：
tls_trust_store trust = tls_trust_store::from_pem_file("ca.crt");
tls_connection conn2;
if (conn2.connect("example.com", 443, trust)) { /* ... */ }
```

## 成员一览

| 成员 | 说明 |
|------|------|
| `tls_socket_init(error)` | 初始化 socket 子系统（Windows 下执行一次 WSAStartup；POSIX 为空操作），`connect` / `listen` 内部会自动调用 |
| `tls_connection::connect(host, port, trust_store, error)` | 客户端：TCP 连接 + TLS 1.3 握手。默认（`trust_store == nullptr`）只信任系统信任库（`tls_trust_store::from_system()`）；传 `tls_certificate_manager*` 保持按 SNI 查找预期证书的旧行为 |
| `tls_connection::connect(host, port, trust, error)` | 客户端：TCP 连接 + TLS 1.3 握手，按 `tls_trust_store&`（自定义 CA 根）验证服务端证书链 |
| `tls_connection::server_handshake(cert_manager, error)` | 服务端：对已建立的 TCP 连接执行 TLS 1.3 握手（通常由 `accept` 调用） |
| `tls_connection::send(data, len, error)` | 发送应用数据，自动按 ≤16KiB 分片为多条 TLS record |
| `tls_connection::recv(out, error)` | 读取应用数据，同一突发到达的多条 record 自动合并后一次返回 |
| `tls_connection::close()` / `is_open()` | 关闭连接 / 连接状态 |
| `tls_connection::session()` | 访问底层 `tls_session`（套件、密钥、序列号等） |
| `tls_connection::native()` | 原生 socket 句柄 |
| `tls_listener::listen(port, bind_addr, error)` | 监听端口（默认 `0.0.0.0`） |
| `tls_listener::accept(conn, cert_manager, error)` | 接受连接并自动完成服务端握手 |
| `tls_listener::close()` | 关闭监听 socket |
| `tls_connection::set_nonblocking(enable, error)` | 设置/取消非阻塞模式（可在 `connect` 之前调用）；非阻塞下 `send`/`recv` 遇 EAGAIN 立即返回 `false` + would-block |
| `tls_connection::would_block()` | 最近一次 I/O 是否因资源暂不可用而返回（仅非阻塞模式） |
| `tls_connection::wait_readable(ms)` / `wait_writable(ms)` | 等待 socket 可读 / 可写（事件循环用，`ms < 0` 无限等待） |
| `tls_connection::set_handshake_timeout(ms)` | 握手阶段有界等待超时（默认 30000 ms） |
| `tls_listener::set_nonblocking(enable, error)` | 监听 socket 非阻塞；`accept` 出的连接继承非阻塞状态 |
| `tls_connection::attach_co_executor(ex)` | 绑定协程执行器（`co_send`/`co_recv` 前置） |
| `tls_connection::co_send(data, len, error)` | 协程发送：写缓冲暂满时协程挂起，可写后由执行器恢复 |
| `tls_connection::co_recv(out, error)` | 协程接收：语义与 `recv()` 一致，无数据时挂起等待可读 |
| `tls_co_executor::run_once(ms)` / `run(ms)` | 驱动协程执行器：poll 就绪 + 恢复挂起协程 |

## 非阻塞模式（事件循环）

`tls_connection` / `tls_listener` 支持非阻塞模式，便于单线程事件循环复用同一线程服务大量连接：

```cpp
tls_listener listener;
listener.listen(443, "0.0.0.0");
listener.set_nonblocking(true);          // 无连接时 accept 返回 would-block

for (;;) {
    tls_connection conn;
    if (!listener.accept(conn, cert_mgr)) {
        if (listener.would_block()) { listener.wait_readable(100); continue; }
        break;                           // 真实错误
    }
    // accept 出的连接继承非阻塞状态
    std::vector<uint8_t> msg;
    if (!conn.recv(msg)) {
        if (conn.would_block()) { conn.wait_readable(100); continue; }
        break;
    }
    if (!conn.send("HTTP/1.1 200 OK\r\n\r\n")) {
        if (conn.would_block()) conn.wait_writable(100);
    }
}
```

- `set_nonblocking(true)` 可在 `connect` / `listen` 之前调用；非阻塞 `connect` 走 `EINPROGRESS` + poll 等待可写 + `SO_ERROR` 检查。
- `send()` / `recv()` 遇 `EAGAIN/EWOULDBLOCK` 立即返回 `false`（连接保持打开），配合 `would_block()` + `wait_readable()` / `wait_writable()` 重试。
- 握手阶段为有界等待（`set_handshake_timeout`，默认 30 秒），不会永久阻塞。

## 协程 I/O（C++20）

应用数据收发可写成协程：`co_send` / `co_recv` 在 socket 暂不可用时挂起，由执行器 `tls_co_executor` 在可读 / 可写时恢复，不阻塞任何线程：

```cpp
tls_co_executor ex;                   // 单线程 poll 驱动执行器，多连接共享

tls_connection conn;
conn.set_nonblocking(true);
conn.attach_co_executor(&ex);

tls_co_task<void> session() {         // 顶层协程任务（由持有者析构清理）
    bool ok = co_await conn.co_send("GET / HTTP/1.1\r\n\r\n");
    std::vector<uint8_t> resp;
    co_await conn.co_recv(resp);
}
auto task = session();
ex.run();                             // 驱动：poll 就绪并恢复挂起协程
```

- `tls_co_task<T>`：泛型协程任务（热启动 + 对称转换，零外部依赖）。
- `tls_co_executor`：单线程 poll 驱动执行器，多个连接共享；`run_once()` / `run()` 在 socket 就绪时恢复挂起协程。
- `co_send` / `co_recv` 语义与 `send` / `recv` 一致（自动分片/合并 record、跳过 NewSessionTicket）；使用前需 `set_nonblocking(true)` 并 `attach_co_executor(&ex)`。
- 可选增强：通过绑定的协程线程池（需 `threadpool` submodule）可使协程体并行运行在线程池工作线程上，相关内容在独立功能分支维护。

## 客户端验证

- **默认（推荐）**：只信任系统信任库中的 CA 根证书（`tls_trust_store::from_system()`，自动探测 `SSL_CERT_FILE` 环境变量与常见系统路径），对服务端证书链执行 x509 验证，含叶子证书主机名匹配。
- **显式自定义信任库**：`tls_trust_store::from_pem` / `from_pem_file` 加载自管 CA 根后传入 `connect`。
- **兼容旧行为**：传 `tls_certificate_manager*` 时按 SNI 名称查找预期服务器证书校验 CertificateVerify。

## 相关示例

- [HTTPS + 证书透明示例](Certificate-Transparency)
- [非阻塞 socket 示例](https://git.jphc.cn/lvshicheng/jpssl/-/tree/main/examples/tls_socket)：`nonblocking_echo` — 非阻塞监听 + 收发事件循环回环
- [协程 I/O 示例](https://git.jphc.cn/lvshicheng/jpssl/-/tree/main/examples/tls_socket)：`coroutine_echo` — 双端协程回环
：`examples/https/` 的服务器与客户端基于本封装层实现，演示完整 HTTP 消息往返与 CT 审计端点。
