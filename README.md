# linux-builds

用 GitHub Actions 编译各软件的静态/多端版本，产物发在本仓库 Releases。

| Workflow | 说明 |
|---|---|
| `nginx.yml` | nginx 静态版：Linux x86_64/aarch64，全库 latest 静态编入，OpenSSL 后量子 TLS + HTTP/3，带 acme/brotli/zstd 模块 |
| `wget.yml` | GNU Wget 静态版：Linux x86_64/aarch64 + Windows x86_64，推荐+可选库全加（metalink/gpgme/libproxy 等），Windows 读系统证书库 |
| `wget2.yml` | GNU Wget2 静态版：同上三端，HTTP/2 + brotli/zstd/bzip2/lzma 解压 |
| `curl.yml` | curl 静态版：同上三端，HTTP/2 + HTTP/3、brotli/zstd、c-ares、SCP/SFTP，Windows 读系统证书库；附带 trurl |
| `aria2.yml` | aria2 静态版：同上三端，多源多连接/BT/Metalink/RPC，Windows 用 WinTLS 读系统证书库 |
| `nettools.yml` | 网络工具箱压缩包：iperf3/rsync/socat/dig/mtr 静态版，仅 Linux x86_64/aarch64（官方不支持原生 Windows） |
| `clash.yml` | ProjectClash/Clash-Client 未签名版：iOS/tvOS/macOS，内核用预置 SDK（优先 Clash Actions 产物，镜像 Release 回退） |
| `chromium.yml` | Chromium iOS 137：macos runner 编译，产物发 Release |
| `candytunnel.yml` | AmiRCandy/CandyTunnel（Rust）：Linux + macOS |
| `wireguardgo-build.yml` | wireguard-go：Linux/macOS 的 amd64/arm64 |
| `build-linux.yml` | Linux 内核 + BusyBox 打包可启动 ISO，内核版本与 config 类型可填 |
| `tower.yml` | pengchujin/tower iOS 应用，未签名 |

## 用法

Actions 页手动触发对应 workflow，填版本号即可；产物在 Releases 下载。
同版本号重复触发会覆盖更新该 Release，换版本号则新建。
