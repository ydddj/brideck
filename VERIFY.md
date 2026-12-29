# BriDeck（舰桥）制品校验与验签指南

每次正式 Release 均随制品发布确定性排序的 `SHA256SUMS` 校验和文件与 `cosign` 签名材料（单二进制在线自更新另配编译期锁定的 Ed25519 签名校验）。上线或升级前，请按以下步骤核验完整性与来源真实性。

---

## 一、校验二进制归档 SHA-256

下载对应版本的 Release 归档与 `SHA256SUMS` 后执行：

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

预期输出中所有已下载归档均为 `OK`，退出码为 `0`。

> **反向隧道 Agent 一键安装说明**：Hub 内嵌的 `/install-agent.sh` 会先从所选下载源（`official` / `cn` / `custom`）获取同源 `SHA256SUMS` 并解析匹配当前架构的归档条目，再下载对应归档并执行 SHA-256 强校验；任一步校验失败立即中止且绝不写入目标二进制目录。

---

## 二、使用 `cosign` 验证 Release 归档 / `SHA256SUMS` 签名

### 2.1 基于公钥（`cosign.pub`）与 Sigstore Bundle 验证（离线/无 Rekor 模式）

```bash
cosign verify-blob \
  --key cosign.pub \
  --bundle SHA256SUMS.bundle \
  --rekor-threshold=0 \
  --timestamp-threshold=0 \
  SHA256SUMS
```

（若发布时已启用透明度日志 Rekor 与时间戳服务，可移除 `--rekor-threshold=0 --timestamp-threshold=0` 以启用完整 Rekor/时间戳校验。）

### 2.2 基于 OIDC Keyless 验证（启用透明度日志时）

```bash
cosign verify-blob \
  --bundle SHA256SUMS.bundle \
  --certificate-identity-regexp '^https://github\.com/ydddj/brideck.*' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  SHA256SUMS
```

---

## 三、使用 `cosign` 验证容器镜像签名并绑定部署 Digest

始终按不可变 digest（`@sha256:...`）验证容器镜像，并将**同一个已验签的 digest** 写入 `.env` 的 `BRIDECK_IMAGE_DIGEST`，供 `docker-compose.yml` 直接引用（避免验签与拉起之间被可变 tag 替换）：

```bash
export BRIDECK_IMAGE_DIGEST="sha256:<64位十六进制摘要>"
```

### 3.1 基于公钥验证

```bash
cosign verify \
  --key cosign.pub \
  "ghcr.io/ydddj/brideck@${BRIDECK_IMAGE_DIGEST}"
```

### 3.2 基于 OIDC Keyless 验证

```bash
cosign verify \
  --certificate-identity-regexp '^https://github\.com/ydddj/brideck.*' \
  --certificate-oidc-issuer 'https://token.actions.githubusercontent.com' \
  "ghcr.io/ydddj/brideck@${BRIDECK_IMAGE_DIGEST}"
```

### 3.3 将已验签 Digest 绑定至 `docker-compose.yml`

验签通过后，在 `.env` 中写入相同的 `BRIDECK_IMAGE_DIGEST=sha256:<64位十六进制摘要>`，并确认解析结果：

```bash
docker compose config | grep 'image:'
# 预期输出：image: ghcr.io/ydddj/brideck@sha256:<64位十六进制摘要>
```

---

## 四、二进制加固属性与自更新签名核验（可选）

解压对应平台归档后，可确认二进制已纯静态链接、已剥离符号表与 DWARF 调试段且无本地源码路径泄露：

```bash
file ./brideck
readelf -SW ./brideck | grep -E '\.symtab|\.debug_' || echo "OK: stripped (no symtab/DWARF)"
go version -m ./brideck | grep -E 'CGO_ENABLED|-trimpath'
```

对于单二进制（含 `--mode=agent`）在线自更新，BriDeck 内置编译期锁定的 Ed25519 公钥，强制同时校验 `SHA256SUMS.sig` 与目标平台归档 SHA-256，并在原子替换后执行健康探活，探活失败自动回切旧版本二进制。
