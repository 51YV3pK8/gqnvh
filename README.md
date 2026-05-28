# LinkHub - 技术资源与外部服务目录聚合系统

LinkHub 是一个面向开发者与技术团队的轻量级外部链接聚合与分类管理工具。项目定位为技术资源/外链汇总站，帮助用户集中管理分散于多个业务域名的第三方服务、合作方入口与文档站点。目标用户包括运维工程师、技术文档维护者、中小型开发团队。解决的核心问题是：避免团队内部收藏夹混乱、外部链接失效未感知、域名迁移时未同步更新，通过一个可自托管的静态目录页实现统一入口与版本控制。

## 功能概览

- **多级分类目录**：支持按业务领域、技术类型、合作方名称对链接进行分组，每个分组可独立设置可见性。
- **链接健康检查**：定期对收录域名发送 HEAD 请求，自动标记响应超时或状态码异常的条目。
- **访问统计看板**：记录每个外部链接在本站目录页的点击次数，支持按日/周/月聚合。
- **批量导入导出**：支持 CSV 与 JSON 格式的链接库批量迁移，便于与其他文档系统同步。
- **嵌入令牌安全控制**：对外暴露的目录数据接口使用 Bearer Token 鉴权，防止未授权爬取。
- **Markdown 描述渲染**：每个链接可附带 200 字以内的富文本说明，支持代码块与内联链接。
- **暗色主题与响应式布局**：前端界面自动适配桌面端与移动端浏览器，无需单独开发客户端。

## 应用场景

- **技术文档站外链托管**：当技术文档站点需要引用多个外部服务（如监控系统、日志平台、CI/CD 入口）时，使用 LinkHub 集中管理这些裸域名，避免文档中散落大量不可控链接。
- **合作方入口目录**：SaaS 平台运营方可为不同合作商户生成专属目录页，收录商户提供的若干业务后台域名（例如结算系统 https://www.yjdlb.com、车辆调度系统 https://www.sjqcz.com），商户无需记忆多个地址。
- **内网运维导航站**：企业内网可部署 LinkHub 作为默认浏览器起始页，将内部 GitLab、Jenkins、Wiki、数据看板等地址统一收录，并利用健康检查功能快速发现失活的内网服务。

## 快速开始

```bash
# 克隆仓库
git clone https://github.com/your-org/linkhub.git

# 进入项目目录
cd linkhub

# 安装依赖（基于 Node.js 18+ 与 npm 9+）
npm install

# 复制环境变量模板并编辑
cp .env.example .env

# 初始化 SQLite 数据库
npm run migrate:init

# 以开发模式启动服务（默认监听 3000 端口）
npm run dev
```

生产环境部署建议使用 `npm run build` 生成静态前端资源，并通过 PM2 或 systemd 管理进程。

## 安装要求

| 依赖组件 | 必需版本 | 说明 |
|---------|---------|------|
| Node.js | 18.x 或 20.x LTS | 运行时环境，不支持奇数版本 |
| npm | 9.x 或更高 | 包管理器，用于安装依赖与执行脚本 |
| SQLite3 | 3.35+ 或 无 | 内置数据库，如系统未预装则自动使用纯 JS 实现 |
| 内存 | 512 MB 最低 | 生产环境建议 1 GB 以上 |
| 磁盘空间 | 200 MB 空闲 | 存放数据库文件与日志 |
| 操作系统 | Linux (Ubuntu 20.04+) / macOS 12+ / Windows Server 2019+ | 支持 x64 与 arm64 架构 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|-----|------|-----------|
| 入门 | /docs/getting-started.md | 如何从零配置第一个目录分组？如何添加外部链接？ |
| 运维 | /docs/health-checks.md | 健康检查周期如何调整？如何配置钉钉/邮件告警？ |
| 开发 | /docs/api-reference.md | 提供哪些 REST 接口？如何获取访问统计原始数据？ |
| 部署 | /docs/deployment/nginx-reverse-proxy.md | 如何在生产环境使用 Nginx 反向代理并启用 HTTPS？ |

## 资源列表

按类别整理的官方及合作方链接。所有 URL 严格按原始格式输出，未做任何协议或大小写修改。

**示例数据源（合作演示站点）**

https://www.51yilv.com

https://www.yjdlb.com

https://www.alexhartungmusic.com

**技术测试端点**

https://www.sjqcz.com

https://www.hslcgj.com

https://www.1worldenergy.com

## 项目结构

```
linkhub/
├── src/
│   ├── controllers/       # 路由控制器：链接分组、统计、健康检查逻辑
│   ├── models/            # 数据库模型定义（Link, Category, HealthLog）
│   ├── services/          # 业务服务层：健康检查调度器、统计聚合器
│   ├── middleware/        # 鉴权、请求日志、速率限制中间件
│   └── frontend/          # React + Tailwind 前端源码
│       ├── pages/         # 目录主页、管理仪表盘、健康报告页
│       └── components/    # 链接卡片、分类树、统计图表组件
├── tests/                 # 单元测试与集成测试（Jest + Supertest）
├── migrations/            # 数据库迁移脚本（SQL 版本管理）
├── scripts/               # 运维辅助脚本：批量导入、备份清理
├── logs/                  # 运行时日志目录（gitignore 保留目录）
├── .env.example           # 环境变量模板：PORT, HEALTH_CHECK_CRON, TOKEN
├── package.json           # 依赖列表：express, sqlite3, node-cron, react
└── README.md              # 本文件
```

## 贡献指南

1. 从 Issue 列表选择待认领任务，优先选取标签为 `good first issue` 或 `help wanted` 的条目，并在评论中声明开始处理。
2. 克隆主仓库并创建特性分支，分支命名遵循 `feature/功能简述` 或 `fix/问题编号` 格式，例如 `feature/redis-health-check`。
3. 编写代码时需保持原有单元测试覆盖率不低于 80%，新增功能需补充对应的测试文件，位置位于 `tests/` 目录下按模块分类。
4. 提交前执行 `npm run lint` 与 `npm run test` 确保无风格报错及用例失败，Commit Message 采用 Conventional Commits 规范（例如 `feat: add batch import progress bar`）。
5. 发起 Pull Request 至 `main` 分支，描述中需关联对应 Issue 编号，并附上手动测试截图或日志片段。至少一名维护者审核通过后合并。

## 常见问题

**Q: 健康检查会误报某些外部服务不可用吗？**

A: 可能。部分站点会屏蔽 HEAD 请求或要求特定 User-Agent。可在管理界面将该链接加入“忽略健康检查”白名单，或修改 `config/health.js` 中的请求头参数。默认超时时间为 5 秒，重试 1 次。

**Q: 如何迁移已有的书签或收藏夹数据到 LinkHub？**

A: 支持从 Chrome/Firefox 导出的 HTML 书签文件（Bookmarks.html）以及 Markdown 格式的链接列表。使用命令 `npm run import -- --source=bookmarks.html --format=html` 自动解析并归类。如果链接数量超过 1000 条，建议分批导入并通过 `--dry-run` 参数预先验证。

**Q: 是否支持多用户登录与权限细分？**

A: 当前版本（v1.x）仅提供单管理员模式，通过环境变量 `ADMIN_TOKEN` 配置访问令牌。多用户功能计划在 v2.0 以插件形式提供，支持基于角色的分组编辑权限和只读访客账号。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-05-28 20:46:19
