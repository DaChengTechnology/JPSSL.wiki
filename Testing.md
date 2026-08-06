# 测试与 CI

## 运行测试

构建后（见 [快速开始](Getting-Started)），通过 CTest 运行全部单元测试：

```bash
# Linux
ctest --test-dir build --output-on-failure

# Windows
ctest --test-dir build-win --output-on-failure
```

未安装 OpenSSL 时，OpenSSL 对比测试自动跳过；安装后自动启用更多交叉验证。

## 单元测试目标

| CTest 名称 | 覆盖内容 |
|------------|----------|
| `test_aes` | AES 全覆盖单元测试（OpenSSL 对比） |
| `test_aes_modes` | AES 全模式 × 全密钥长度（单块/ECB/CBC/GCM 软件/auto/AVX2/AVX512/CCM，OpenSSL 交叉验证与篡改检测） |
| `test_aes_ccm` | AES-CCM 单元测试 |
| `test_gcm_simple` | GCM 基础测试 |
| `test_sha1` | SHA-1（NIST 向量、边界长度、增量更新、AVX2/AVX512 多缓冲交叉验证、批量分派、OpenSSL 对比） |
| `test_sha3` / `test_sha512` | SHA-3、SHA-384/512（OpenSSL 对比） |
| `test_tls` | TLS 1.2/1.3 单元测试 |
| `test_tls448` | TLS 1.3 X448/Ed448 握手测试（OpenSSL 对比） |
| `test_tls_sm` | TLS 国密套件（[RFC 8998](https://www.rfc-editor.org/rfc/rfc8998)）测试 |
| `test_tls_socket` | TLS socket 封装层回环测试 |
| `test_tls_stability` | TLS 稳定性 / 稳压测试（反复握手 + 数据传输，泄漏启发式检测） |
| `test_tls_large_msg` | TLS 大消息自动分片 / 合并（16KiB 边界、64KiB 长度字段边界、256KiB、TLS 1.2、socket 端到端 128KiB） |
| `test_x509` | X.509 v3 证书单元测试 |
| `test_ct` | 证书透明（国密 + 国际）单元测试 |
| `test_base64` | Base64（[RFC 4648](https://www.rfc-editor.org/rfc/rfc4648) 向量、全长度随机往返、SIMD 交叉验证、非法输入，484 断言） |
| `test_ed25519_rfc` / `test_ed448_rfc` | [RFC 8032](https://www.rfc-editor.org/rfc/rfc8032) 向量（OpenSSL 对比） |
| `test_ed25519_debug` / `test_ed448_debug` | 调试测试 |
| `test_ed25519_batch` / `test_ed448_batch` | 批量验签测试 |
| `test_x25519_rfc` / `test_x448_rfc` / `test_x448_batch` | [RFC 7748](https://www.rfc-editor.org/rfc/rfc7748) 向量与批量测试 |
| `test_x25519_ossl` | X25519 OpenSSL 对比 |
| `test_ecdsa` | ECDSA 单元测试（OpenSSL 对比） |
| `test_sm` | 国密 SM2/SM3/SM4 测试（OpenSSL 对比） |
| `test_ghash` / `test_ghash_debug` | GHASH 测试（OpenSSL 对比） |
| `test_openssl_compare` | OpenSSL 综合比较测试 |
| `test_verify_direct` / `test_ossl_verify` | 验证测试（OpenSSL 对比） |

## TLS 稳定性测试

`tests/test_tls_stability.cpp`（CTest 目标 `test_tls_stability`）在单次运行内反复执行：

- TLS 1.3（Ed25519 / ECDSA P-256 / RSA-2048 证书轮换）
- TLS 1.2（RSA）
- 0-RTT / PSK 会话恢复
- TLS-over-TCP socket 端到端握手与分块数据传输

并统计各阶段耗时、失败次数与进程内存增长（泄漏启发式检测）。

```bash
# 默认参数（约 10s，适合 CTest）
ctest --test-dir build-win -R test_tls_stability --output-on-failure

# 长稳压测：2000 轮 TLS 1.3 + 4 个并发 worker，每 worker 100 轮 socket 握手
./build-win/tests/test_tls_stability --iters 2000 --socket-iters 100 --threads 4
```

迭代次数可用 `--iters` / `--tls12-iters` / `--psk-iters` / `--socket-iters` / `--threads` / `--leak-mb` 等参数控制，也支持 `JPSSL_STRESS_*` 环境变量。

## 主测试程序

`jpssl-test` 是构建产出的主测试程序（`src/main.cpp`），覆盖各算法模块的冒烟验证：

```bash
LD_LIBRARY_PATH=/usr/local/musa/lib ./jpssl-test
```

## 持续集成

仓库包含两个 GitHub Actions 工作流：

### `.github/workflows/ci.yml`（Linux）

- **build-test**：`ubuntu-latest` 上安装 `build-essential cmake libssl-dev`，Release 构建后运行 `ctest --output-on-failure`
- **bench**：`-DJP_ENABLE_BENCH=ON` 仅验证所有基准目标可编译（MUSA OFF 时 GPU 段由 `JP_MUSA` 守卫跳过）

### `.github/workflows/windows.yml`（Windows MSVC）

- 通过 choco 安装 OpenSSL（失败仅警告，对比测试自动跳过）
- **build-test**：Visual Studio 2022 x64 配置 + Release 构建，`ctest -E bench`（排除计时敏感的基准）
- **bench**：安装 OpenSSL 后 `-DJP_ENABLE_BENCH=ON` 构建基准（只编译不运行）

另有 `.gitlab-ci.yml` 支持 GitLab CI。
