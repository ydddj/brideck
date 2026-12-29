# BriDeck（舰桥）公开部署仓

<p align="center">
  <img src="./assets/logo.svg" alt="BriDeck Logo" width="72" height="72" />
</p>

**BriDeck（舰桥）** 是一套面向自托管 Docker 宿主机的轻量级 Go 单静态二进制控制面，聚焦 **Docker 容器/Compose 全生命周期、macvlan/IPVLAN 双栈网络配置与 IPv4 地址台账及现网双重冲突校验、Linux `netlink` shim 与静态路由声明式管理、可扩展插件体系、多机联邦与出站反向隧道 Agent，以及不可跳过持久化审计**。

> 本仓库仅包含公开部署模板、配置说明与制品验签文档（**零业务源码、零凭据**）。

---

## 一、核心能力概览

1. **Docker 与 Compose 控制面**：容器启停/重建/日志 SSE/实时状态、Compose 编排视图、镜像管理与 M11-A 自身容器防误杀及 `self-update-helper` 探活自动回滚更新。
2. **macvlan / IPVLAN & Linux `netlink` shim 管理**：支持 IPv4/IPv6 双栈网络配置与辅助地址、IPv4 地址台账与现网状态双重冲突拦截、宿主机 shim 接口与静态路由声明式巡检/维护。
3. **M10 插件体系**：
   - **Tier 1 官方内建插件**：`housekeeping`（安全清理）、`container-health-guard`（容器健康与重启频次巡查）、`host-resource-guard`（宿主机资源告警）、`image-update-watch`（镜像更新监测，含 Registry 429 限流退避）、`net-shim-doctor`（网络与 shim 体检）、`log-quota-auditor`（容器日志轮转与体积审计）、`docker-security-audit`（容器安全基线巡查）、`compose-backup-snapshot`（Compose 配置热备）；
   - **Tier 2 外部隔离插件运行时（M10-B）**：支持受控发现与隔离执行外部只读/回调插件。
4. **M11 多机联邦与出站反向隧道 Agent**：
   - **直连联邦（M8）**：Hub 通过最小权限 Scoped Token（`bd_tok_`）纳管局域网/组网直连节点；
   - **出站反向隧道 Agent（`--mode=agent`）**：同一静态二进制切换至 Agent 模式，**默认 0 入站端口**，经 Yamux-over-WSS（HTTPS/443）主动连回 Hub，支持本地只读硬锁、本地 Fail-Closed 审计及 M11-C Ed25519 验签自更新；
   - **三源一键配对安装（`#968`）**：Hub `#peers` 提供内嵌只读 `/install-agent.sh` 脚本（支持官方源 `official`、国内加速源 `cn`、自定义源 `custom`），**强制校验 `SHA256SUMS`**，通过环境变量 `BRIDECK_ENROLL_TOKEN` 传递 10 分钟单次配对令牌，并生成加固 `systemd` 单元或 Docker 一键部署命令。

---

## 二、安全与鉴权基线（必读）

1. **内建管理员鉴权基线（开箱即用，严禁匿名裸奔）**：
   - 默认仅监听本机回环 `127.0.0.1:19080`，并经 HTTPS 反向代理对外访问；
   - 直接采用 BriDeck **内建管理员鉴权体系**：未初始化前控制面与只读摘要 API 均处于 `503` 锁定态，首启交互式设密后启用 **Argon2id 密码哈希 + HMAC HttpOnly Session Cookie + CSRF 校验 + 登录限流**；
   - 仅在用户显式需要外层 SSO 时，才按需在反代侧额外叠加 Authelia 等外层鉴权作为可选纵深加固；
   - 仅在受控反代之后且显式配置 `BRIDECK_TRUSTED_PROXY_CIDRS` 时，才开启 `BRIDECK_TRUST_PROXY_HEADERS=true` 与 `BRIDECK_COOKIE_SECURE=true`。
2. **最小权限运行时**：
   - **严禁启用特权容器模式**（`privileged: false`）；
   - 按需挂载 `/var/run/docker.sock`（仅当管理本机 Docker 时）；
   - 按需启用 `network_mode: host` 与 `cap_add: [NET_ADMIN]`（仅当需要维护本机 macvlan shim 与主机路由时；纯只读或无 shim 节点无需授予 `NET_ADMIN`）。
3. **破坏性操作双保险**：
   - 删除容器/网络、变更 macvlan IP 台账、变更宿主机 shim/路由或触发更新均需显式二次确认令牌（节点/对象绑定），并强制落盘至持久化 SQLite 审计日志（`fail-closed`）。

---

## 三、快速部署（Docker Compose · Server / Hub 模式）

1. 复制环境变量模板并收紧权限（**切勿提交真实 `.env`**）：
   ```bash
   cp .env.example .env
   chmod 0600 .env
   ```
2. 提前创建并收紧持久化数据目录权限：
   ```bash
   mkdir -p ./data
   chmod 0700 ./data
   ```
3. 按 [`VERIFY.md`](./VERIFY.md) 取得本次 Release 的不可变镜像 digest（`sha256:...`）并完成 `cosign verify` 验签，将同一个已验签的 digest 写入 `.env` 中的 `BRIDECK_IMAGE_DIGEST=sha256:<已验签摘要>`（未设置时 `docker compose` 会主动报错拦截，绝不静默回退到可变 tag），确认解析后再启动服务：
   ```bash
   docker compose config | grep 'image:'
   docker compose up -d
   ```
4. 首次经 HTTPS 反代（或本地 SSH 隧道）访问管理页 `/admin/`，完成首启管理员初始化。

---

## 四、添加反向隧道边缘节点（`--mode=agent` 一键部署）

对于位于 NAT 后、无公网入站端口或低内存（512 MB–1 GB）的边缘宿主机，无需额外部署 WireGuard/Tailscale：

1. 在 Hub 管理页打开 `#peers`（节点联邦）→ 点击「**添加反向隧道 Agent**」，输入节点名称并按需勾选「仅只读模式」；
2. 选择下载源（**官方源** / **国内加速源** / **自定义源**）与部署形态（**Linux `systemd` 单二进制** 或 **Docker 容器**）；
3. 复制生成的单次配对命令在目标机执行（令牌 10 分钟有效、单次消费、仅经 `BRIDECK_ENROLL_TOKEN` 环境变量传入且执行完自动 `unset`；Linux 一键脚本强制校验 `SHA256SUMS` 后原子安装并配置加固 `brideck-agent.service`）。

---

## 五、多站点 `readonly` 先行接入说明

BriDeck 遵循「每台受管 Docker 宿主机独立部署」原则，通过 `BRIDECK_SITE_ID` 与 `BRIDECK_HOST_ID` 区分不同站点与宿主机的 macvlan 台账及 shim 配置。首次接入现网宿主机时，建议：

1. 先以 **不授 `NET_ADMIN`** + shim Profile `readonly` 模式启动；
2. 核对现网容器、macvlan 租约与静态路由零漂移，并确认 systemd shim 一键回退预案就绪；
3. 确认无误后再按需切换为受控维护模式。

---

## 六、与 RelayHub 松耦合集成

BriDeck 与对外通知入口 **RelayHub** 物理隔离、独立部署：

- **门铃事件推送（可选）**：配置 `BRIDECK_RELAYHUB_WEBHOOK_URL`、`BRIDECK_RELAYHUB_WEBHOOK_SOURCE` 与宿主机本地生成的 `BRIDECK_RELAYHUB_WEBHOOK_SECRET`，由 BriDeck 单向推送告警/状态事件至 RelayHub `POST /webhook/{source}`；
- **单向只读状态拉取（可选）**：在 BriDeck 内签发最小权限 `bd_tok_` Scoped Token，供 RelayHub 插件单向拉取 `GET /api/v1/readonly/summary` 展示健康摘要，**严禁开放反向写通道**；所有写操作统一跳转至启用内建管理员鉴权的 BriDeck 管理页执行。

---

## 七、制品验签

在部署或升级任意 Release 版本前，请按 [`VERIFY.md`](./VERIFY.md) 完成 `SHA256SUMS` 校验与 `cosign` 签名验证。
