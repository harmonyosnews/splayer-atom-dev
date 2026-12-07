---
name: splayer-atom-build
description: 重新构建 SPlayer Atom Core 的 x86_64-multi 与 aarch64-multi 发布包。当用户说“编译/构建 SPlayer Atom”“出 x86 v1 v2 v3 v4 变体”“用 .128 的 Debian 11 Docker 编译”“arm64 到 .111 编译”“出多架构包”时使用。覆盖 Debian 11 容器内 x86 变体、.111 原生 aarch64、打包与闸门。
---

# SPlayer Atom 多架构构建

产出两个包：

- `splayer-atom-core-<version>-<commit8>-<date>-linux-x86_64-multi.tar.gz`
- `splayer-atom-core-<version>-<commit8>-<date>-linux-aarch64-multi.tar.gz`

x86 包固定包含 `v1/v2/v3/v4/zen4`；`v1` 是 ALSA-only，其余带 Diretta SDK 148。arm 包只含 `arm64`。

## 0. 准备

仓库默认：`/home/kele/splayer-atom-core`。

构建机与访问方式：

| 用途                 | 主机                                                         | 访问                                                            |
| -------------------- | ------------------------------------------------------------ | --------------------------------------------------------------- |
| x86 Debian 11 Docker | `.128` / `192.168.101.128`（宿主 Debian 13，主机名 Diretta） | `~/.dsh-secrets/ap128.sh` 或 `/home/kele/splayer-deploy/rsh128` |
| aarch64 原生         | `.111` / `10.0.0.111`（RK3588 / Ubuntu 24.04）               | `~/.dsh-secrets/ap111.sh` 或 `~/.ssh/askpass-123456.sh`         |

密码只从上述 askpass 文件读取，不要把密码写进命令或技能。建议定义这几个函数，后续示例直接用：

```bash
ssh128() {
  SSH_ASKPASS="$HOME/.dsh-secrets/ap128.sh" SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
  setsid -w ssh -F /dev/null -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no \
    -o PreferredAuthentications=keyboard-interactive,password -o PubkeyAuthentication=no \
    -o NumberOfPasswordPrompts=1 root@192.168.101.128 "$@"
}
ssh111() {
  SSH_ASKPASS="$HOME/.dsh-secrets/ap111.sh" SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
  setsid -w ssh -F /dev/null -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no \
    -o PreferredAuthentications=keyboard-interactive,password -o PubkeyAuthentication=no \
    -o NumberOfPasswordPrompts=1 root@10.0.0.111 "$@"
}
scp128() {
  SSH_ASKPASS="$HOME/.dsh-secrets/ap128.sh" SSH_ASKPASS_REQUIRE=force DISPLAY=:0 \
  setsid -w scp -F /dev/null -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no \
    -o PreferredAuthentications=keyboard-interactive,password -o PubkeyAuthentication=no \
    -o NumberOfPasswordPrompts=1 "$@"
}
```

用法：`ssh128 '<command>'`、`ssh111 '<command>'`；二进制 stdin 也适用（如 `ssh111 'tar xzf -' < file`）。

先确认源码身份。正式构建必须用**已在远端发布的提交**；`build-core-system.ts` 会拒绝未发布提交。`--allow-unpublished` 只用于本地测试包。

```bash
cd /home/kele/splayer-atom-core
git fetch origin
git rev-parse HEAD
node -p "require('./package.json').version"
git status --porcelain   # 应为空；未跟踪文件不要混进构建
```

在 `.128` 上准备一个干净 worktree（示例用 `splayer-atom-release-1.3.2` 作为已有克隆）：

```bash
SRC=/root/splayer-atom-release-1.3.2
WT=/root/splayer-atom-build-$(date +%Y%m%d)
git -C "$SRC" fetch origin dev
git -C "$SRC" worktree remove --force "$WT" 2>/dev/null || true
git -C "$SRC" worktree add --detach "$WT" <commit>
```

`.128` 的镜像与卷已存在时直接复用：`splayer-atom-debian11-builder:latest`，卷 `splayer-atom-debian11-{node-modules,pnpm-store,cargo-registry,cargo-git,target}`。SDK 148 在 `/root/DirettaHostSDK_148`。

## 1. x86 基础包

在 `.128` 上，用 Debian 11.11 容器构建完整基础包（bundled Node + better-sqlite3 + Core/Web）：

```bash
cd "$WT"
DIRETTA_SDK_ROOT=/root/DirettaHostSDK_148 \
  sh scripts/atom/build-debian11-bundled.sh \
  --bundle-runtime --with-diretta --diretta-variant=v2
```

输出在 `out/`，名字形如：

```text
splayer-atom-core-<version>-<commit8>-<date>-...-debian11-with-diretta-v2.tar.gz
```

这一步同时会：

- `pnpm install --frozen-lockfile`
- 在 Debian 11 内编译 `better-sqlite3`，产出 `prebuilds/linux-x64.node`
- 构建 Core JS、Web Control、native v2
- 生成 bundled-runtime 归档并执行 glibc ≤ 2.31 检查

基础包的 native 只用于满足打包输入，后续会被 `package-multiarch.sh` 替换。

## 2. x86 五变体

在同一个 Debian 11 镜像里逐个构建 native。**不要**在 `.128` 宿主直接构建 x86 native，否则 glibc 会超过 Debian 11。

```bash
docker run --rm --network host --name splayer-atom-variants \
  -v "$WT":/src \
  -v splayer-atom-debian11-node-modules:/src/node_modules \
  -v splayer-atom-debian11-target:/src/target \
  -v splayer-atom-debian11-pnpm-store:/root/.local/share/pnpm/store \
  -v splayer-atom-debian11-cargo-registry:/root/.cargo/registry \
  -v splayer-atom-debian11-cargo-git:/root/.cargo/git \
  -v /root/DirettaHostSDK_148:/opt/diretta-sdk:ro \
  -e CARGO_HOME=/root/.cargo \
  --workdir /src splayer-atom-debian11-builder:latest \
  sh -c '
    set -eu
    for v in v1 v2 v3 v4 zen4; do
      echo "[variants] $v"
      if [ "$v" = v1 ]; then
        env -u DIRETTA_SDK_ROOT -u DIRETTA_CPU_VARIANT \
          pnpm exec tsx scripts/atom/build-core-native.ts --output-dir "out/native/$v"
      else
        DIRETTA_SDK_ROOT=/opt/diretta-sdk DIRETTA_CPU_VARIANT="$v" \
          pnpm exec tsx scripts/atom/build-core-native.ts \
            --require-diretta --diretta-variant="$v" --output-dir "out/native/$v"
      fi
    done
  '
```

说明：

- `v1` 必须显式 `env -u DIRETTA_SDK_ROOT -u DIRETTA_CPU_VARIANT`，否则会带 Diretta。
- `package-multiarch.sh` 和闸门要求变体列表**恰好**是 `v1 v2 v3 v4 zen4`；即使用户只要求 v1–v4，也要构建 zen4。
- 每个变体输出 `out/native/<v>/{audio-engine.node,streaming-api.node,build.json}`。
- `build.json` 应记录 `arch=x64`、`diretta=true`（v1 为 false）、`direttaSdkRelease=148`、`direttaCpuVariant=<v>`。

## 3. 打包 x86_64

```bash
cd "$WT"
BASE=$(ls -1 out/*-debian11-with-diretta-v2.tar.gz | head -1)
sh scripts/atom/package-multiarch.sh \
  --arch x86_64 --base "$BASE" --native-root out/native --out out
sh scripts/atom/check-multiarch-package.sh out/*-linux-x86_64-multi.tar.gz
```

闸门会检查包名/架构/变体表、install.sh、Node/sqlite 架构、五个变体的 ELF + runtime.json + build.json、SHA256SUMS。

## 4. aarch64 原生

在 `.111` 上准备源码与工具链。首次需要：

```bash
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y --no-install-recommends \
  build-essential ca-certificates clang libclang-dev libasound2-dev \
  libssl-dev pkg-config wget xz-utils binutils
wget -qO- https://sh.rustup.rs | sh -s -- -y --profile minimal
. /root/.cargo/env
```

同步源码（GitHub 可直连）：

```bash
git clone --branch dev --single-branch https://github.com/bnqzzdf/splayer-atom.git \
  /root/splayer-atom-build-$(date +%Y%m%d)
git -C /root/splayer-atom-build-$(date +%Y%m%d) checkout -q <commit>
```

只复制 SDK 148 的 aarch64 头文件与两个静态库，不需要 x64 库：

```bash
# 在 WSL 上从 .128 下载后上传到 .111
ssh128 'tar czf - -C /root/DirettaHostSDK_148 \
  Host lib/libDirettaHost_aarch64-linux-15-nolog.a lib/libACQUA_aarch64-linux-15-nolog.a' \
  > /tmp/sdk148-arm.tgz
ssh111 'mkdir -p /root/DirettaHostSDK_148 && tar xzf - -C /root/DirettaHostSDK_148' \
  < /tmp/sdk148-arm.tgz
```

构建：

```bash
cd /root/splayer-atom-build-$(date +%Y%m%d)
. /root/.cargo/env
DIRETTA_SDK_ROOT=/root/DirettaHostSDK_148 sh scripts/atom/build-arm64-native.sh
```

输出 `out/native/arm64/{audio-engine.node,streaming-api.node,build.json}`。检查：

```bash
file out/native/arm64/*.node
readelf --version-info out/native/arm64/audio-engine.node | grep -oE 'GLIBC_[0-9.]+' | sort -V | tail -1
```

`.111` 的 glibc 是 2.39，但当前工具链产物应最高只到 `GLIBC_2.38`；如果升到 2.39，需要在报告里标明目标机兼容性变化。

## 5. 打包 aarch64

arm 包需要：

- 与 x86 基础包相同的 `app/renderer/node_modules/runtime` 共享 base
- `.111` 产出的 `out/native/arm64`
- arm64 Node 与 better-sqlite3 prebuild

从上一版 arm 多架构包提取 Node/sqlite（确保 Node `24.22.2`、better-sqlite3 `13.0.3`）：

```bash
P=<previous-arm-multi.tar.gz>
T=$(mktemp -d)
tar xzf "$P" -C "$T"
R=$(find "$T" -maxdepth 1 -mindepth 1 -type d | head -1)
mkdir -p /root/atom-arm-inputs
cp "$R/runtime/bin/node" /root/atom-arm-inputs/node
cp "$R/runtime/LICENSE" /root/atom-arm-inputs/LICENSE
cp "$R/node_modules/better-sqlite3/prebuilds/linux-arm64.node" /root/atom-arm-inputs/linux-arm64.node
```

把 `.111` 的 `out/native/arm64` 传回 `.128` 的 `$WT/out/native/arm64`，然后：

```bash
cd "$WT"
sh scripts/atom/package-multiarch.sh \
  --arch aarch64 --base "$BASE" --native-root out/native --out out \
  --arm-node /root/atom-arm-inputs/node \
  --arm-sqlite /root/atom-arm-inputs/linux-arm64.node
sh scripts/atom/check-multiarch-package.sh out/*-linux-aarch64-multi.tar.gz
```

## 6. 取回与核对

```bash
cd /home/kele/splayer-atom-core
scp128 "root@192.168.101.128:$WT/out/splayer-atom-core-*-multi.tar.gz*" out/
(cd out && sha256sum -c splayer-atom-core-<version>-<commit8>-<date>-linux-x86_64-multi.tar.gz.sha256)
(cd out && sha256sum -c splayer-atom-core-<version>-<commit8>-<date>-linux-aarch64-multi.tar.gz.sha256)
sh scripts/atom/check-multiarch-package.sh out/*-linux-x86_64-multi.tar.gz
sh scripts/atom/check-multiarch-package.sh out/*-linux-aarch64-multi.tar.gz
```

最终应满足：

| 检查           | 期望                |
| -------------- | ------------------- |
| x86 variants   | `v1 v2 v3 v4 zen4`  |
| x86 glibc      | 所有变体最高 `2.30` |
| arm64 glibc    | 最高 `2.38`         |
| arm Node       | `24.22.2`           |
| better-sqlite3 | `13.0.3`            |
| 闸门           | 两包均 PASS         |
| SHA256         | 本地与远端一致      |

## 常见坑

- `.128` 宿主是 Debian 13，x86 native 必须在 Debian 11 容器里构建；不要在宿主直接跑 `build-core-native.ts`。
- Docker 必须 `--network host`；宿主 IPv4 forwarding 是关闭的。
- 共享 target 卷时不要并发跑两个 Docker 构建。
- `better-sqlite3` 单线程编译较慢，不要误判为卡死。
- 源码身份校验要求提交已在网络远端；本地未推送提交会失败。只做本地测试时用 `--allow-unpublished`。
- SDK 148 是硬要求；构建脚本会拒绝其他 release。
- v1 不能带 Diretta；不要给 v1 设置 `DIRETTA_SDK_ROOT`。
- arm 包不要用 x86 的 `better-sqlite3/prebuilds/linux-x64.node`；必须换成 `linux-arm64.node`。
- 生成的 `runtime.json` 是发布溯源依据；不要手改版本或 commit。
