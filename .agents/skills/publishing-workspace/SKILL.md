---
name: publishing-workspace
description: Guide and workflows for developing, debugging, and maintaining the Publishing Workspace tool, covering architecture, caching, data integrity, and testing standards.
---

# Publishing Workspace Development & Maintenance Skill

## 1. 架构核心与设计规范
- **架构模式**：严格解耦（Headless Backend + Data-Driven MVC）、事件驱动、Command 模式前端状态管理。
- **Catalog 资产模型**：基于 SQLite 单源记录资产指纹、属性、分类与标记。
- **Usage 引用与投稿追踪**：
  - 资产的 `usage` 来源于三个维度：
    1. `Catalog` 手动标记（如 `posted:YYYYMMDD`）
    2. `plans/*/plan.yaml` 月度计划中的集合引用
    3. `tasks/*/submission.yaml` 或任务选集（all/post/cover）中的收录
  - 任何包含于上述三处的资产都会在 Web 界面被标记为“已投稿/已使用”。

## 2. 测试与数据隔离军规（必须严格执行）
- **严禁用正式快照进行功能测试**：
  - 严禁点选或引用生产环境中的正式快照（如 `1_to_origin` 或正式播放列表素材）进行投稿任务创建、集合添加、全选提交等端到端测试。
  - **必须创建独立临时测试快照**：需要验证全流程时，先导入少量测试样例图片作为临时快照，或者在完全隔离的临时目录初始化测试 Workspace。
  - **测试结束必须立即彻底清理**：测试完成后必须连同临时快照数据与测试生成的 `tasks/submission-*` 目录一并删除，杜绝污染真实素材的 Usage 引用状态。
- **端口与环境隔离**：
  - 用户专属开发服务运行于 `61302`（由 `start_publishing_web.bat` 托管）。
  - 所有子代理或自动化 E2E 测试**严禁占用 61302 端口**，必须使用独立的临时端口（如 `61303`、`61304`）。
  - 测试完成后及时销毁测试守护进程。

## 3. 性能优化与缓存体系
- **Usage 索引两级缓存**：
  - `_TASK_USAGE_CACHE`：按 Task 目录及各选集目录 mtime 缓存单个 Task 的资产占用，避免重复扫磁盘与计算 SHA-256。
  - `_WORKSPACE_USAGE_CACHE`：按 Workspace 全局 mtime 签名缓存全量 usage 字典，保证单次检索在 1ms 内响应。
  - `AssetSearchService.preload()`：在 Web 服务启动时预热全局检索与 usage 索引。
- **前端流式加载与纯前端即时筛选**：
  - 快照采用按需流式分批（batchSize=100）加载并配合 `snapshotCache` 全局缓存，切换快照不重置已加载进度。
  - 关键词、角色、画风、动作、Classify 标签、收藏（localStorage 持久化）、已投稿等筛选均在客户端纯前端即时过滤，无需重新请求后端或刷新页面。

## 4. 调试与验证流程分级规范 (Verification Strategy)
- **极速核心验证（默认标准）**：
  - 以 `uv run pytest` 单元与集成测试为主（保障数据一致性、Pipeline 算法、接口契约与回滚机制，秒级快速反馈）。
  - 结合静态代码审查与关键路径语法检查。
- **浏览器自动化测试（按需执行，仅限高必要性场景）**：
  - **日常微调与常规功能迭代不强制执行慢速的真实浏览器 E2E 测试**，由 Agent 自主评估必要性。
  - **仅在以下特定场景才触发执行**（使用 Antigravity 的 `browser` subagent，或在 Claude Code / Codex 中使用 Playwright / Chrome DevTools MCP；详细隔离端口、7 项 E2E 清单与清理步骤见同目录下的 `delivery-verification-workflow` Skill）：
    1. 复杂重构、新页面搭建或大范围 UI 逻辑重写（存在高风险视觉/交互回归时）；
    2. 遇到疑难的前端运行时 Bug，需借由浏览器环境捕获具体 Console 堆栈或复现步骤时；
    3. 用户明确要求进行完整的浏览器端到端录屏或视觉验收时。

