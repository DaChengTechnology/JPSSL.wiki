# JPSSL 维基

欢迎来到 **JPSSL** 维基。JPSSL 是一个使用 C++20 编写的高性能跨平台密码学库，同时支持 **CPU 优化**（AES-NI / AVX2 / AVX-512 / Montgomery 汇编）与可选的 **MUSA GPU 加速**（实验性）。

## 特性一览

- **对称加密**：AES-128/192/256（[FIPS 197](https://csrc.nist.gov/publications/detail/fips/197/final)，ECB / CBC+PKCS7 / [GCM](https://csrc.nist.gov/pubs/sp/800/38d/final) / [CCM](https://csrc.nist.gov/pubs/sp/800/38c/final)）、ChaCha20-Poly1305（[RFC 8439](https://www.rfc-editor.org/rfc/rfc8439)）、SM4（[GM/T 0002](https://www.oscca.gov.cn/)，ECB / CBC / GCM / CCM）
- **哈希 / MAC / KDF**：SHA-256、SHA-384/512（[FIPS 180-4](https://csrc.nist.gov/pubs/fips/180-4/final)）、SHA3-256/384/512（[FIPS 202](https://csrc.nist.gov/pubs/fips/202/final)）、SM3（[GM/T 0004](https://www.oscca.gov.cn/)）、HMAC（[RFC 2104](https://www.rfc-editor.org/rfc/rfc2104)）、HKDF（[RFC 5869](https://www.rfc-editor.org/rfc/rfc5869)）
- **非对称加密**：RSA-2048/4096（[RFC 8017](https://www.rfc-editor.org/rfc/rfc8017)，PKCS#1 v1.5 / OAEP / PSS）、ECDSA P-256（[FIPS 186-4](https://csrc.nist.gov/pubs/fips/186-4/final)）、Ed25519 / Ed448（[RFC 8032](https://www.rfc-editor.org/rfc/rfc8032)）、X25519 / X448（[RFC 7748](https://www.rfc-editor.org/rfc/rfc7748)）、SM2（[GM/T 0003](https://www.oscca.gov.cn/)，签名 / 验签 / 密钥交换）
- **证书**：X.509 v3 DER / PEM 编解码、自签名证书、证书链验证（[RFC 5280](https://www.rfc-editor.org/rfc/rfc5280)），支持 RSA / Ed25519 / Ed448 / ECDSA / SM2 五种密钥类型；私钥（PKCS#8/PKCS#1/SEC1/加密 PEM）与 CSR（PKCS#10）读取
- **TLS**：TLS 1.2（[RFC 5246](https://www.rfc-editor.org/rfc/rfc5246)）与 TLS 1.3（[RFC 8446](https://www.rfc-editor.org/rfc/rfc8446)）完整握手、0-RTT / PSK 会话恢复、SNI 多证书管理、**[RFC 8998 国密套件](https://www.rfc-editor.org/rfc/rfc8998)**（TLS_SM4_GCM_SM3 + SM2）
- **证书透明（CT）**：基于 [RFC 6962](https://www.rfc-editor.org/rfc/rfc6962) 的国际 CT（SHA-256 + ECDSA P-256 / RSA）与国密 CT（SM3 + SM2，参考 GM/T 草案）
- **工具链**：`jpssl-cert` 证书命令行工具、`jpssl-crypt` 加解密命令行工具、TLS socket 封装层（TCP + UDP 数据报、支持外部 fd 托管）、HTTPS + CT 示例
- **性能**：运行时 CPU 特性检测自动分派（AES-NI / AVX2 / AVX-512 / SHA-NI / BMI2+ADX），多数算法在基准中与 OpenSSL 持平或反超

## 开始使用

- [快速开始](Getting-Started) — 环境要求、Linux / Windows 构建、安装与链接
- [构建选项与产物](Build-Options) — CMake 选项、静态/动态库、平台差异
- [命令行工具](Command-Line-Tools) — `jpssl-cert` 与 `jpssl-crypt` 用法

## API 参考

- [算法支持总览](Algorithm-Support)
- [对称加密 API](API-Symmetric) — AES、ChaCha20-Poly1305、SM4、SM4-GCM、SM4-CCM、Base64
- [哈希 / MAC / KDF API](API-Hash-MAC-KDF) — SHA-2、SHA-3、SM3、HMAC、HKDF
- [非对称加密 API](API-Asymmetric) — RSA、ECDSA、Ed25519、X25519、Ed448、X448、SM2
- [X.509 证书 API](API-X509)
- [TLS API](API-TLS) — TLS 1.2 / 1.3、0-RTT、[RFC 8998 国密套件](https://www.rfc-editor.org/rfc/rfc8998)
- [TLS socket 封装层](API-TLS-Socket)
- [证书透明（CT）](Certificate-Transparency)

## 进阶主题

- [MUSA GPU 加速](MUSA-GPU)
- [性能基准](Benchmarks)
- [测试与 CI](Testing)

## 相关链接

- 项目主页：<https://github.com/DaChengTechnology/JPSSL>
- 更新日志：[CHANGELOG.md](https://github.com/DaChengTechnology/JPSSL/blob/main/CHANGELOG.md)
