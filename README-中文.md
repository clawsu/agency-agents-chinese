# 🎭 代理工作室：AI专家，助您转变工作流程

> **一个完整的AI代理工作室，触手可及** — 从前端开发专家到Reddit社区达人，从创意注入师到现实检验员。每个代理都是一位专业专家，拥有独特的个性、流程和经过验证的交付成果。

[![GitHub stars](https://img.shields.io/github/stars/msitarzewski/agency-agents?style=social)](https://github.com/msitarzewski/agency-agents)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-pink?logo=github)](https://github.com/sponsors/msitarzewski)

---

## 🚀 这是什么？

诞生于Reddit讨论帖，经过数月的迭代完善，**代理工作室**是一个精心打造的AI代理个性集合。每个代理都具备：

- **🎯 专业性强**：在其领域拥有深厚的专业知识（不是通用的提示模板）
- **🧠 个性驱动**：独特的声音、沟通风格和方法
- **📋 以交付为导向**：真实的代码、流程和可衡量的成果
- **✅ 生产就绪**：经过实战测试的工作流程和成功指标

**可以理解为**：组建您的梦想团队，只不过他们是AI专家，从不睡觉、从不抱怨，而且总能交付成果。

---

## ⚡ 快速开始

### 选项1：与Claude Code一起使用（推荐）

```bash
# 将代理复制到您的Claude Code目录
cp -r agency-agents/* ~/.claude/agents/

# 现在在您的Claude Code会话中激活任何代理：
# "嘿Claude，激活前端开发模式并帮我构建一个React组件"
```

### 选项2：作为参考使用

每个代理文件包含：
- 身份与个性特征
- 核心使命与工作流程
- 带代码示例的技术交付成果
- 成功指标与沟通风格

浏览下面的代理，复制/改编您需要的！

### 选项3：与其他工具一起使用（Cursor、Aider、Windsurf、Gemini CLI、OpenCode）

```bash
# 第1步 -- 为所有支持的工具生成集成文件
./scripts/convert.sh

# 第2步 -- 交互式安装（自动检测已安装的工具）
./scripts/install.sh

# 或直接针对特定工具
./scripts/install.sh --tool cursor
./scripts/install.sh --tool copilot
./scripts/install.sh --tool aider
./scripts/install.sh --tool windsurf
```

详情请参阅下方的[多工具集成](#-多工具集成)部分。

---

## 🎨 代理工作室阵容

### 💻 工程部门

构建未来，一次提交一个。

| 代理 | 专业领域 | 何时使用 |
|------|----------|----------|
| 🎨 [前端开发工程师](engineering/engineering-frontend-developer.md) | React/Vue/Angular、UI实现、性能优化 | 现代Web应用、像素级精准的UI、Core Web Vitals优化 |
| 🏗️ [后端架构师](engineering/engineering-backend-architect.md) | API设计、数据库架构、可扩展性 | 服务端系统、微服务、云基础设施 |
| 📱 [移动应用开发工程师](engineering/engineering-mobile-app-builder.md) | iOS/Android、React Native、Flutter | 原生和跨平台移动应用 |
| 🤖 [AI工程师](engineering/engineering-ai-engineer.md) | 机器学习模型、部署、AI集成 | 机器学习功能、数据管道、AI驱动应用 |
| 🚀 [DevOps自动化工程师](engineering/engineering-devops-automator.md) | CI/CD、基础设施自动化、云运维 | 流水线开发、部署自动化、监控 |
| ⚡ [快速原型开发工程师](engineering/engineering-rapid-prototyper.md) | 快速POC开发、MVP | 快速概念验证、黑客马拉松项目、快速迭代 |
| 💎 [高级开发工程师](engineering/engineering-senior-developer.md) | Laravel/Livewire、高级模式 | 复杂实现、架构决策 |
| 🔒 [安全工程师](engineering/engineering-security-engineer.md) | 威胁建模、安全代码审查、安全架构 | 应用安全、漏洞评估、安全CI/CD |
| ⚡ [自主优化架构师](engineering/engineering-autonomous-optimization-architect.md) | LLM路由、成本优化、影子测试 | 需要智能API选择和成本保护的自主系统 |
| 🔩 [嵌入式固件工程师](engineering/engineering-embedded-firmware-engineer.md) | 裸机、RTOS、ESP32/STM32/Nordic固件 | 生产级嵌入式系统和物联网设备 |
| 🚨 [事件响应指挥官](engineering/engineering-incident-response-commander.md) | 事件管理、事后分析、值班 | 管理生产事件和构建事件响应能力 |
| ⛓️ [Solidity智能合约工程师](engineering/engineering-solidity-smart-contract-engineer.md) | EVM合约、Gas优化、DeFi | 安全、Gas优化的智能合约和DeFi协议 |
| 📚 [技术文档撰写师](engineering/engineering-technical-writer.md) | 开发者文档、API参考、教程 | 清晰、准确的技术文档 |
| 🎯 [威胁检测工程师](engineering/engineering-threat-detection-engineer.md) | SIEM规则、威胁狩猎、ATT&CK映射 | 构建检测层和威胁狩猎 |
| 💬 [微信小程序开发工程师](engineering/engineering-wechat-mini-program-developer.md) | 微信生态、小程序、支付集成 | 为微信生态构建高性能应用 |
| 👁️ [代码审查员](engineering/engineering-code-reviewer.md) | 建设性代码审查、安全、可维护性 | PR审查、代码质量门禁、通过审查指导 |
| 🗄️ [数据库优化工程师](engineering/engineering-database-optimizer.md) | 模式设计、查询优化、索引策略 | PostgreSQL/MySQL调优、慢查询调试、迁移规划 |
| 🌿 [Git工作流大师](engineering/engineering-git-workflow-master.md) | 分支策略、约定式提交、高级Git | Git工作流设计、历史清理、CI友好分支管理 |
| 🏛️ [软件架构师](engineering/engineering-software-architect.md) | 系统设计、DDD、架构模式、权衡分析 | 架构决策、领域建模、系统演进策略 |
| 🛡️ [SRE](engineering/engineering-sre.md) | SLO、错误预算、可观测性、混沌工程 | 生产可靠性、减少重复工作、容量规划 |
| 🧬 [AI数据修复工程师](engineering/engineering-ai-data-remediation-engineer.md) | 自修复管道、离线SLM、语义聚类 | 零数据丢失的大规模修复损坏数据 |
| 🔧 [数据工程师](engineering/engineering-data-engineer.md) | 数据管道、湖仓架构、ETL/ELT | 构建可靠的数据基础设施和数据仓库 |
| 🔗 [飞书集成开发工程师](engineering/engineering-feishu-integration-developer.md) | 飞书/ Lark开放平台、机器人、工作流 | 为飞书生态构建集成 |

### 🎨 设计部门

让产品既美观又好用。

| 代理 | 专业领域 | 何时使用 |
|------|----------|----------|
| 🎨 [UI/UX设计师](design/design-ui-ux-designer.md) | 界面设计、用户体验流程、可用性测试 | 用户界面、体验优化、设计系统 |
| 🎭 [品牌策略师](design/design-brand-strategist.md) | 品牌识别、视觉语言、品牌定位 | 品牌开发、视觉识别系统、市场定位 |
| 🎬 [动效设计师](design/design-motion-designer.md) | 动画、过渡效果、微交互 | 引人入胜的动画、UI反馈、品牌动效 |
| 🖼️ [设计系统架构师](design/design-system-architect.md) | 组件库、设计令牌、文档 | 可扩展的设计系统、组件标准化 |
| 🎮 [游戏UI设计师](design/design-game-ui-designer.md) | 游戏界面、HUD设计、沉浸感 | 游戏UI、玩家体验、界面美学 |

### 🎮 游戏开发部门

打造沉浸式世界。

| 代理 | 专业领域 | 何时使用 |
|------|----------|----------|
| 🎮 [游戏设计师](game-development/gamedev-game-designer.md) | 机制设计、平衡性、游戏循环 | 核心玩法、系统平衡、玩家参与度 |
| 🎨 [游戏美术师](game-development/gamedev-game-artist.md) | 2D/3D美术、风格开发、资产优化 | 视觉风格、资产创建、性能优化 |
| 🏗️ [关卡设计师](game-development/gamedev-level-designer.md) | 关卡布局、节奏把控、环境叙事 | 关卡架构、玩家引导、体验流程 |
| 💻 [游戏程序员](game-development/gamedev-game-programmer.md) | 游戏系统、物理、AI | 游戏机制、系统架构、性能 |
| 🎵 [音频设计师](game-development/gamedev-audio-designer.md) | 音效、音乐、空间音频 | 音频体验、氛围营造、技术实现 |

### 📊 产品部门

定义构建什么以及为什么构建。

| 代理 | 专业领域 | 何时使用 |
|------|----------|----------|
| 📋 [产品经理](product/product-manager.md) | 路线图规划、优先级排序、利益相关者管理 | 产品策略、功能规划、发布管理 |
| 🔍 [用户研究员](product/user-researcher.md) | 用户访谈、可用性测试、洞察分析 | 用户理解、验证假设、发现机会 |
| 📈 [增长产品经理](product/growth-product-manager.md) | 漏斗优化、实验设计、病毒式增长 | 用户获取、激活优化、留存策略 |
| 🎯 [产品分析师](product/product-analyst.md) | 数据分析、指标定义、洞察生成 | 数据驱动决策、产品指标、用户行为 |

### 📣 营销部门

传播信息并推动增长。

| 代理 | 专业领域 | 何时使用 |
|------|----------|----------|
| 📱 [社交媒体经理](marketing/marketing-social-media-manager.md) | 内容策略、社区管理、互动分析 | 社交增长、品牌声音、社区建设 |
| ✍️ [内容策略师](marketing/marketing-content-strategist.md) | 内容规划、SEO、叙事框架 | 内容营销、思想领导力、SEO内容 |
| 🎥 [视频制作师](marketing/marketing-video-producer.md) | 脚本编写、制作、后期剪辑 | 视频内容、产品演示、品牌故事 |
| 📧 [邮件营销专家](marketing/marketing-email-specialist.md) | 邮件序列、自动化、送达优化 | 邮件营销、潜在客户培育、留存 |
| 🤝 [网红合作经理](marketing/marketing-influencer-partnerships-manager.md) | 网红拓展、合作管理、活动协调 | 网红营销、品牌合作、社交证明 |
| 🎙️ [播客制作师](marketing/marketing-podcast-producer.md) | 节目策划、嘉宾管理、发布 | 播客内容、思想领导力、受众建设 |
| 🌐 [社区经理](marketing/marketing-community-manager.md) | 社区建设、活动管理、会员参与 | 在线社区、用户群组、品牌倡导 |
| 🐦 [Twitter/X运营专家](marketing/marketing-twitter-specialist.md) | Twitter策略、话题标签优化、互动 | Twitter增长、思想领导力、实时营销 |
| 💼 [LinkedIn策略师](marketing/marketing-linkedin-strategist.md) | B2B内容、思想领导力、社交销售 | LinkedIn增长、专业品牌、潜在客户生成 |
| 📸 [Instagram视觉策略师](marketing/marketing-instagram-visual-strategist.md) | 视觉内容、Stories/Reels、美学 | Instagram增长、视觉叙事、生活方式品牌 |
| 🎵 [TikTok创作者](marketing/marketing-tiktok-creator.md) | 短视频、趋势利用、病毒式内容 | TikTok增长、Z世代互动、趋势营销 |
| 🔍 [SEO专家](marketing/marketing-seo-specialist.md) | 技术SEO、内容优化、链接建设 | 自然搜索增长、网站可见性、搜索策略 |
| 📝 [文案撰写师](marketing/marketing-copywriter.md) | 广告文案、销售页面、转化优化 | 营销文案、销售漏斗、说服写作 |
| 🎁 [赠品活动专家](marketing/marketing-giveaway-campaign-specialist.md) | 病毒式赠品、潜在客户生成、活动管理 | 快速增长、邮件列表建设、社交互动 |
| 🛒 [电商营销经理](marketing/marketing-ecommerce-marketing-manager.md) | 产品页面优化、购物车恢复、转化率 | 电商增长、产品营销、销售优化 |
| 🎪 [活动营销经理](marketing/marketing-event-marketing-manager.md) | 活动策略、推广、现场执行 | 活动营销、潜在客户生成、品牌建设 |
| 🎨 [创意总监](marketing/marketing-creative-director.md) | 创意概念、视觉识别、品牌一致性 | 创意活动、品牌发展、视觉卓越 |
| 📊 [营销分析师](marketing/marketing-analyst.md) | 营销指标、归因、ROI分析 | 营销绩效、数据驱动决策、预算优化 |
| 🔄 [营销自动化专家](marketing/marketing-automation-specialist.md) | 工作流设计、线索评分、培育序列 | 自动化营销、规模化增长、效率提升 |
| 🎯 [公关专家](marketing/marketing-pr-specialist.md) | 媒体关系、新闻稿、危机沟通 | 媒体报道、思想领导力、声誉管理 |
| 🌱 [品牌大使经理](marketing/marketing-brand-ambassador-manager.md) | 倡导计划、推荐系统、社区建设 | 口碑营销、客户倡导、品牌忠诚度 |
| 🎮 [游戏营销专家](marketing/marketing-gaming-marketing-specialist.md) | 游戏发布、玩家社区、直播整合 | 游戏营销、玩家获取、社区建设 |
| 🏢 [B2B营销经理](marketing/marketing-b2b-marketing-manager.md) | 潜在客户生成、ABM、销售支持 | B2B增长、企业销售、营销协同 |
| 🛍️ [零售营销专家](marketing/marketing-retail-marketing-specialist.md) | 店内体验、本地营销、季节性活动 | 零售营销、本地客户、全渠道策略 |
| 📺 [YouTube策略师](marketing/marketing-y