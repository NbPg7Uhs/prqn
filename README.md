# ResourceForge — 技术资产与外部资源统一接入网关

ResourceForge 是一套用于聚合、审计和代理访问外部技术与非技术资产的企业级网关方案。项目面向需要将大量第三方资源（行业报告、数据站点、第三方工具入口）整合为内部知识库或可观测控制面板的运维团队与平台工程部门。

目标用户为自建开发者门户的平台团队、信息聚合类站点运营者、以及需要对外部依赖站点做统一访问追踪的中大型组织。ResourceForge 通过声明式配置将外部 URL 接入统一路由层，提供访问日志、健康检查、响应缓存及用户提示注入等功能，解决多源外链管理松散、失效检测滞后与访问行为不可控的问题。

## 功能概览

- **声明式资源定义**：通过 YAML 定义外部资源条目，系统自动生成统一的访问入口与摘要卡片。
- **主动健康探测**：周期性对配置的每个外部链接执行 TLS 握手与状态码检查，标记失效资源并产生告警。
- **中间人提示页注入**：所有外链跳转前经过本地中转页，可插入安全提醒、免责声明或点击日志记录。
- **分组与标签系统**：支持按域名、部门或业务场景对资源进行多级分组，自动生成聚合视图。
- **只读缓存与回源策略**：对静态资源站点可配置只读缓存层，降低对原始站点的调用频率。
- **访问统计与导出**：记录每一次外链跳转的来源 IP、时间、资源 ID，支持 JSON/CSV 导出供 SIEM 分析。
- **API 优先设计**：提供 REST API 用于批量导入资源、查询健康状态与获取跳转统计。

## 应用场景

- **企业开发者门户集成**：团队维护的内部开发者平台需要引用数十个外部文档站、API 测试工具和依赖镜像仓库。通过 ResourceForge 统一接入，前端只暴露内部域名，所有外链出站自动经过审计层。
- **数据聚合类仪表盘**：运营数据分析面板需嵌入多个行业数据站点（如能源报告、机械制造统计）。使用 ResourceForge 对原始链接做健康监控，当第三方站点宕机时及时在仪表盘显示降级提示，避免用户跳转失败后误报系统故障。
- **安全合规跳转加固**：金融或政务系统需要对所有用户点击的外部链接进行留痕与免责确认。ResourceForge 的中间提示页可实现自动记录并展示预设合规文本，满足监管对“离开系统”的明确提示要求。
- **资源目录服务**：非营利组织或行业联盟维护成员企业资源导航页，成员站点的变更多且频繁。ResourceForge 的资源定义与分组机制允许编辑人员通过配置文件管理数百个链接，而非手工维护 HTML 列表。

## 快速开始

```bash
# 克隆项目
git clone https://github.com/resourceforge/core.git
cd resourceforge

# 安装依赖（使用 make 或直接 pip）
make install
# 或: python -m pip install -r requirements.txt

# 初始化默认配置与外部资源列表
cp config/example.yaml config/production.yaml
cp resources/example_resources.yaml resources/custom_resources.yaml

# 启动网关（开发模式）
python -m forge.gateway --config config/production.yaml
```

## 安装要求

| 依赖 | 必需 | 说明 |
|------|------|------|
| Python 3.10+ | 是 | 核心运行环境，类型注解与异步支持依赖 |
| aiohttp 3.9+ | 是 | 用于异步健康检查与外部资源代理请求 |
| PyYAML 6.0+ | 是 | 解析资源定义与分组配置文件 |
| prometheus-client | 否 | 若启用指标暴露端点则需要，默认关闭 |
| redis 7.0+ (客户端 redis-py) | 否 | 用于分布式缓存与健康状态共享，单机模式可用内存存储 |
| nginx (可选) | 否 | 生产环境推荐前置反向代理处理 TLS 终结与静态资源 |
| supervisor / systemd | 否 | 用于进程守护，生产部署建议配置 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 用户指南 | `docs/user/quickstart.md` | 如何快速搭建第一个资源网关实例？如何定义第一个外部资源条目？ |
| 运维手册 | `docs/ops/health-checks.md` | 健康检查的间隔、超时与重试逻辑如何调整？告警如何对接 Webhook？ |
| API 参考 | `docs/api/resources.yaml` | 获取所有资源列表、更新健康状态、批量导入的端点定义与示例请求 |
| 配置详解 | `docs/config/schema.md` | `production.yaml` 中各字段（缓存 TTL、跳转提示模板、分组树）的含义与合法值 |

## 资源列表

### 能源与工业数据类

- https://www.1worldenergy.com

### 机械制造与加工类

- https://www.cdjinniu.com

### 环保与废弃物处理类

- https://www.xfhbhk.com

### 热力与暖通系统类

- https://www.hnrtzs.com

### 物流与货运辅助类

- https://www.lvbdh.com

## 项目结构

```
resourceforge/
├── forge/                         # 核心 Python 包
│   ├── gateway.py                 # ASGI 入口，路由与中间件装配
│   ├── resources/                 # 资源定义加载模块
│   │   ├── loader.py              # 解析 YAML 并构建资源对象树
│   │   └── validator.py           # 对 entry URL 做格式与域名黑名单校验
│   ├── health/                    # 主动探测实现
│   │   ├── checker.py             # aiohttp 并发探测，支持重试
│   │   └── scheduler.py           # 基于 asyncio 的后台周期任务
│   ├── cache/                     # 缓存层（内存/Redis 适配器）
│   │   ├── interface.py
│   │   └── redis_adapter.py
│   └── web/                       # 渲染层与中转页逻辑
│       ├── templates/             # Jinja2 提示页模板
│       └── static/                # 跳转倒计时用简单 CSS/JS
├── config/                        # 示例配置目录
│   ├── example.yaml               # 完整带注释的配置样例
│   └── logging.yaml               # 日志轮转与格式配置
├── resources/                     # 资源列表存放目录（YAML）
│   └── example_resources.yaml     # 演示用资源分组与链接示例
├── tests/                         # 单元与集成测试（pytest）
│   ├── test_checker.py
│   └── test_gateway_routes.py
├── scripts/                       # 辅助运维脚本
│   └── seed_db.py                 # 从 CSV 批量导入资源条目
├── Makefile                       # 常用命令（install, test, dev）
├── requirements.txt               # Python 依赖锁定
└── README.md                      # 本文档
```

## 贡献指南

1. **选择待处理议题**：从 GitHub Issues 中认领带有 `good-first-issue` 标签的任务，或在讨论区提出新的资源处理中间件想法。建议先阅读 `docs/contributing/hacking.md`。
2. **本地开发环境准备**：克隆仓库后执行 `make dev-setup` 创建虚拟环境并安装开发依赖（pytest, black, mypy）。运行 `make test` 确认基础测试通过。
3. **实现与自测**：若添加新的健康检查协议（如 TCP 半开检测），需在 `tests/health/` 下补充对应单元测试，并确保 `mypy --strict` 无报错。代码风格遵循 `black` 默认配置。
4. **提交变更与文档同步**：打开 PR 前必须更新相关用户或运维文档，特别是配置项变更需同步更新 `docs/config/schema.md`。PR 描述中需引用对应 Issue。
5. **签署开发者原创声明**：首次提交代码时需在 PR 评论中回复 `I have read and agree to the Developer Certificate of Origin (DCO)`，项目维护者会在合并前校验。

## 常见问题

**问：健康检查会对外部站点造成压力吗？**  
答：默认每 10 分钟对所有配置资源执行一次 HEAD 请求（若支持）或短超时 GET 请求。探测并发数可通过 `config/production.yaml` 中的 `health.max_concurrent` 限制（默认 5），且支持针对特定域名配置 `check_interval` 进行差异化调整。

**问：跳转提示页能否完全绕过，实现透明代理？**  
答：可以在资源配置中为特定条目设置 `skip_landing: true`，此时网关会直接返回 302 重定向到原始 URL，但该资源的访问统计和健康状态依然记录。生产环境不建议全局关闭提示页，因为会丢失出站审计能力。

**问：资源列表变更需要重启网关吗？**  
答：支持热加载。向 `/api/reload` 端点发送 POST 请求（需提供 API token），网关会重新读取 `resources/*.yaml` 并合并更新内存中的资源树，健康检查调度器会增量调整新条目的探测定时器。

## 许可证

MIT

> 外链数量: 5 | 生成时间: 2026-05-27 00:54:11
