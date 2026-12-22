# linux-builds

用 GitHub Actions 编译各软件的静态/多端版本，产物发在本仓库 Releases。

| Workflow | 说明 |
|---|---|
| `nginx.yml` | nginx 静态版（Linux x86_64/aarch64，全库 latest，后量子 TLS） |
| `wget.yml` | GNU Wget 静态版（Linux + Windows，全功能库） |
| `wget2.yml` | GNU Wget2 静态版（Linux + Windows，HTTP/2） |
| `clash.yml` | Clash-Client 未签名版（iOS/tvOS/macOS） |
| `chromium.yml` | Chromium iOS |
| `candytunnel.yml` | CandyTunnel |
| `wireguardgo-build.yml` | wireguard-go |
| `build-linux.yml` | Linux 内核 + 可启动 ISO |
| `tower.yml` | Tower |

## 用法

Actions 页手动触发对应 workflow，填版本号即可；产物在 Releases 下载。
同版本号重复触发会覆盖更新该 Release，换版本号则新建。
