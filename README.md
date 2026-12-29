# Monline for TerraMaster TOS 7 (`monline-outkastm`)

**Monthly spending, clearly.** Monline is a self-hosted subscription, recurring payment, and budget tracking web application built with a React frontend, a Node.js backend, and embedded SQLite storage — packaged for TerraMaster OS 7 (TOS 7) NAS systems by **OutkastM**.

---

## Overview & Key Features

- **Subscription & Recurring Payment Tracking:** Manage billing cycles, active/inactive states, scheduled future price changes, automatic service logos, and quick payment confirmations.
- **Payment Calendar & Yearly Breakdowns:** View daily payments, record historical or independent payments, drag payments across dates, and inspect monthly/3-month/6-month/yearly budget overviews and category insights.
- **Multi-Currency, People & Sharing:** Track multiple currencies, payment methods, payers, bank statement imports, and consent-based subscription sharing across user accounts.
- **Backups & Portability:** Export per-account JSON backups or full server `.tar.gz` instance archives (SQLite database + uploaded assets).

## First-Time Setup & Login

1. Open **TOS App Center** and install **Monline** (`monline-outkastm`).
2. Launch Monline from the TOS 7 desktop or navigate to `http://<NAS_IP>:3240`.
3. On first launch, no default password is pre-configured — follow the **guided setup wizard** to create the initial administrator account, choose your default currency, monthly budget, theme, and optional SMTP notification settings (or restore an existing `.tar.gz` instance backup).

## Port, Storage & Permissions

- **WebUI URL:** `http://<NAS_IP>:3240` (Host port `3240` -> Container port `3000`, HTTP)
- **Container Image:** `caglaryalcin/monline:1.26.3` (multi-arch `linux/amd64` & `linux/arm64`)
- **Persistent Data Mount:** `/data` -> `/data:rw` (SQLite database and uploaded assets are stored under `/data/monline` inside the app's TOS 7 DockerAppData folder)
- **Container User:** Runs as unprivileged user `1000:1000` (`PUID=1000`, `PGID=1000`). Ensure the host data folder mounted to `/data` grants read/write permissions to UID/GID `1000:1000`.

---

# Privacy Policy & Open-Source License Notice

## Part 1: Privacy Policy

### 1. Package Maintainer & Build Disclaimer
This TOS 7 Docker Compose package (`monline-outkastm`) is assembled and maintained by **OutkastM** (`https://tmnascommunity.eu`) using the official upstream multi-arch Docker image `caglaryalcin/monline:1.26.3` published by **Çağlar Yalçın**. The maintainer does not modify the upstream container image, does not operate any backend servers for Monline, and does not collect, receive, or have access to any user data.

### 2. Local Data Processing
Monline runs locally on your TerraMaster NAS. All user accounts, subscriptions, payment history, budgets, statement imports, notification preferences, and uploaded files are stored exclusively in the local SQLite database and file storage under `/data/monline`.

### 3. Third-Party APIs & Network Data Flow

| Endpoint / Interface | Direction | Purpose | Required? |
| --- | --- | --- | --- |
| `http://<NAS_IP>:3240` (`/api/health`, WebUI) | Local LAN Inbound | Local web interface, REST API, and Docker health checks | Required (Local only) |
| `api.github.com` (`caglaryalcin/Monline` releases) | Outbound HTTPS | Optional periodic check (cached 1h) to display newer Monline releases in the sidebar | Automatic (read-only) |
| User-configured SMTP / Notification / Webhook / OIDC / Exchange-Rate APIs | Outbound | Only contacted if explicitly configured by the administrator in **Administration** | Optional (Opt-in) |
| External logo/favicon providers | Outbound HTTPS | Optional automatic lookup of subscription service logos when adding services | Optional |

No advertising SDKs, third-party analytics, or maintainer telemetry are included.

### 4. Data Retention & Deletion
All application data resides solely on your NAS volume. You may export backups or delete accounts/records inside Monline at any time, or permanently delete all data by uninstalling the package and removing its `DockerAppData` directory.

### 5. Security Measures
- Runs strictly as non-root user `1000:1000` without `privileged` mode or `host` networking.
- Includes built-in HTTP rate limiting and authentication protections provided by upstream Monline.
- Database and attachment directories are isolated within the mounted `/data/monline` volume.

## Part 2: Upstream Open-Source Software License

Monline is free and open-source software licensed under the **GNU General Public License v3.0 (`GPL-3.0-only`)**.

- **Copyright:** Copyright (C) Çağlar Yalçın and Monline contributors
- **License Text:** <https://github.com/caglaryalcin/Monline/blob/main/LICENSE>
- **Source Code:** <https://github.com/caglaryalcin/Monline>

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License v3.0 for more details.

## Part 3: Contact & Support

- **Community Page & Downloads (OutkastM):** <https://tmnascommunity.eu/download/monline-docker>
- **Upstream Project & Issue Tracker:** <https://github.com/caglaryalcin/Monline>

---

# 隐私政策与开源软件许可声明（中文版）

## 第一部分：隐私政策

### 1. 打包维护者与免责声明
本 TOS 7 Docker Compose 安装包（`monline-outkastm`）由社区维护者 **OutkastM**（`https://tmnascommunity.eu`）基于上游作者 **Çağlar Yalçın** 发布的官方多架构镜像 `caglaryalcin/monline:1.26.3` 打包维护。维护者未修改上游容器镜像，不运营任何后台服务器，也不会收集、接收或访问您的任何数据。

### 2. 本地数据处理
Monline 完全运行在您的铁威马 TerraMaster NAS 本地环境中。所有用户账号、订阅记录、付款历史、预算设置、账单导入数据、通知偏好及上传文件均仅保存在本地挂载卷 `/data/monline` 的 SQLite 数据库与文件目录中。

### 3. 第三方接口与网络数据流向

| 接口 / 地址 | 方向 | 用途 | 是否必需 |
| --- | --- | --- | --- |
| `http://<NAS_IP>:3240`（`/api/health`、WebUI） | 局域网本地入站 | 本地网页界面、API 与容器健康检查 | 必需（仅本地） |
| `api.github.com`（`caglaryalcin/Monline` 发布页） | 出站 HTTPS | 自动检查 Monline 新版本并在侧边栏提示（缓存 1 小时） | 自动（只读） |
| 管理员自行配置的 SMTP / 通知渠道 / OIDC / 汇率 API | 出站 | 仅在管理员于 **Administration** 中主动启用并配置后才会连接 | 可选（需手动开启） |
| 外部服务图标查询接口 | 出站 HTTPS | 添加订阅时可选自动获取服务商图标 | 可选 |

本应用不包含任何广告 SDK、第三方统计分析或维护者遥测组件。

### 4. 数据保留与删除
所有数据均完全由您掌控并保存在您的 NAS 存储中。您可随时在应用内导出备份或删除记录，或通过卸载应用并清理其 `DockerAppData` 目录来彻底删除全部数据。

### 5. 安全措施
- 容器严格以非 root 用户 `1000:1000` 运行，不启用 `privileged` 特权模式，不使用 `host` 网络模式。
- 具备上游 Monline 内置的登录认证与 HTTP 请求频率限制保护。
- 数据与附件严格隔离在 `/data/monline` 持久化目录中。

## 第二部分：上游开源软件许可

Monline 为自由开源软件，采用 **GNU 通用公共许可证 v3.0（`GPL-3.0-only`）** 发布。

- **版权归属：** Copyright (C) Çağlar Yalçın 及 Monline 贡献者
- **完整许可证文本：** <https://github.com/caglaryalcin/Monline/blob/main/LICENSE>
- **上游源代码仓库：** <https://github.com/caglaryalcin/Monline>

本程序按“原样”发布，不附带任何明示或暗示的担保，详情请参阅 GNU General Public License v3.0 协议条款。

## 第三部分：联系与支持

- **社区下载与支持页面（OutkastM）：** <https://tmnascommunity.eu/download/monline-docker>
- **上游项目与问题反馈：** <https://github.com/caglaryalcin/Monline>
