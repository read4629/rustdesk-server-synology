# RustDesk 相关仓库

本账号（read4629）下的 RustDesk 系列仓库汇总：

| 仓库 | 说明 | 来源 |
|---|---|---|
| [rustdesk](https://github.com/read4629/rustdesk) | RustDesk 客户端主仓库（Rust + Flutter UI），含 `librustdesk.dll` 与 Windows 安装包构建链路 | `rustdesk/rustdesk` 上游镜像，master @ 79131554c (v1.5.4) |
| [rustdesk-server](https://github.com/read4629/rustdesk-server) | RustDesk 服务端（hbbs / hbbr，Rust） | `rustdesk/rustdesk-server` 上游镜像 |
| [rustdesk-api](https://github.com/read4629/rustdesk-api] | rustdesk-api 的部署产物与配置（Dockerfile / conf / Swagger 文档 / admin 前端资源） | 本地 `D:/dev/rustdesk/rustdesk-api` 备份 |
| [rustdesk-server-synology](https://github.com/read4629/rustdesk-server-synology) | 群晖 NAS 上 hbbs + hbbr + rustdesk-api 三容器的 Docker Compose 编排 | 本地 `D:/dev/rustdesk/rustdesk-server-synology` 备份 |

## 客户端本地构建环境

本机构建工具链统一放在 `D:\dev\buildtools`：

- Rust 1.75 → `D:\dev\buildtools\cargo`
- Flutter 3.24.5 → `D:\dev\buildtools\flutter`
- VS2022 Build Tools + Windows SDK 10.0.26100 → `D:\dev\buildtools\VS2022`
- vcpkg → `D:\dev\buildtools\vcpkg`
- 环境变量脚本 → `D:\dev\buildtools\rdenv.sh`（`source` 后再构建）

## 注意事项

- `rustdesk` 与 `rustdesk-server` 是**独立镜像**而非 GitHub fork（fork 被 GitHub 以 403 拒绝），
  提交历史与上游一致，但没有上游同步入口。更新方式：
  ```
  git remote add upstream https://github.com/rustdesk/rustdesk.git
  git fetch upstream && git merge upstream/master
  git push origin master
  ```
- `rustdesk-api` 仓库不包含 `apimain` 二进制与 `linux-amd64.tar.gz`（体积大且可从上游重新获取），
  需要构建产物时从 <https://github.com/lejianwen/rustdesk-api> 获取。
- `flutter/pubspec.lock` 在本地指向 `pub.flutter-io.cn` 镜像（国内网络），未提交到仓库。
