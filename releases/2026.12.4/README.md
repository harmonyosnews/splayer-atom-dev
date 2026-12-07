# SPlayer Atom Core 2026.12.4 构建产物

> 构建日期：2026-12-07
>
> 源码提交：`ab1d2488b888061c71c32499eb8635f8d213651c`
>
> 使用手册：`docs/manual/SPlayer-Atom-使用手册-v2026.12.4.pdf`

## 产物

| 文件 | 大小 | SHA256 |
| --- | ---: | --- |
| `splayer-atom-core-2026.12.4-ab1d2488-20261207-linux-x86_64-multi.tar.gz` | 93,879,937 B | `afa9b20a53e11667c13327b996ab13a3809b8e8b914bc32ce970d40b0d89c82a` |
| `splayer-atom-core-2026.12.4-ab1d2488-20261207-linux-aarch64-multi.tar.gz` | 56,871,462 B | `e634aaba702e50b6177b263f20f7b52c9c8c8779dcdeefefb90a3baba0c7b0d9` |

## 构建信息

- x86_64：`.128` Debian 11.11 Docker builder；容器 glibc 2.31；变体 `v1/v2/v3/v4/zen4`（v1 为 ALSA-only），SDK 148；所有变体 glibc 要求最高 `2.30`。
- aarch64：`.111`（RK3588 / Ubuntu 24.04）原生构建，Rust 1.100.1，SDK 148；native glibc 要求最高 `2.38`。
- 运行时：Node `24.22.2`，better-sqlite3 `13.0.3`。
- 打包与闸门：`scripts/atom/package-multiarch.sh` + `scripts/atom/check-multiarch-package.sh`，两个包均 PASS。

## 校验

```bash
sha256sum -c splayer-atom-core-2026.12.4-ab1d2488-20261207-linux-x86_64-multi.tar.gz.sha256
sha256sum -c splayer-atom-core-2026.12.4-ab1d2488-20261207-linux-aarch64-multi.tar.gz.sha256
```
