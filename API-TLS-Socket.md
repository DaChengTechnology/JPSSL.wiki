# TLS socket 封装层

头文件：`include/tls_socket.hpp`，命名空间 `jpssl::tls`。

在消息级 TLS API（`tls.hpp`）之上提供跨平台（Windows Winsock / Linux POSIX）的 **TLS-over-TCP** 封装：

- `tls_connection`：客户端 `connect(host, port, trust_store)` 或服务端 `server_handshake(cert_manager)` 完成 TLS 1.3 握手；`send` / `recv` 收发加密应用数据。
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
if (conn.connect("example.com", 443, &trust_mgr)) {  // 自动完成 TCP + TLS 1.3 客户端握手
    conn.send("GET / HTTP/1.1\r\nHost: example.com\r\n\r\n");

    std::vector<uint8_t> resp;
    if (conn.recv(resp)) {
        // resp 为完整应用消息（多条 record 已自动合并）
    }
}
```

## 成员一览

| 成员 | 说明 |
|------|------|
| `tls_socket_init(error)` | 初始化 socket 子系统（Windows 下执行一次 WSAStartup；POSIX 为空操作），`connect` / `listen` 内部会自动调用 |
| `tls_connection::connect(host, port, trust_store, error)` | 客户端：TCP 连接 + TLS 1.3 握手。`trust_store` 可选，包含按 SNI 名称查找的服务器证书（校验 CertificateVerify） |
| `tls_connection::server_handshake(cert_manager, error)` | 服务端：对已建立的 TCP 连接执行 TLS 1.3 握手（通常由 `accept` 调用） |
| `tls_connection::send(data, len, error)` | 发送应用数据，自动按 ≤16KiB 分片为多条 TLS record |
| `tls_connection::recv(out, error)` | 读取应用数据，同一突发到达的多条 record 自动合并后一次返回 |
| `tls_connection::close()` / `is_open()` | 关闭连接 / 连接状态 |
| `tls_connection::session()` | 访问底层 `tls_session`（套件、密钥、序列号等） |
| `tls_connection::native()` | 原生 socket 句柄 |
| `tls_listener::listen(port, bind_addr, error)` | 监听端口（默认 `0.0.0.0`） |
| `tls_listener::accept(conn, cert_manager, error)` | 接受连接并自动完成服务端握手 |
| `tls_listener::close()` | 关闭监听 socket |

## 注意

客户端握手校验依赖调用方提供的 `tls_certificate_manager`（按 SNI 名称查找预期服务器证书并校验 CertificateVerify），完整证书链 / CT 校验由上层自行完成。

## 相关示例

- [HTTPS + 证书透明示例](Certificate-Transparency)：`examples/https/` 的服务器与客户端基于本封装层实现，演示完整 HTTP 消息往返与 CT 审计端点。
