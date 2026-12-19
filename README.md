<div align="center">

# 你好，我是 QWQcool 👋

**AI 全栈与基础设施工程师**  
*多上游 LLM 网关路由 · 分布式 Agent 集群控制面 · 嵌入式向量/图记忆引擎*

[![Commits 90d](https://img.shields.io/badge/Commits_90d-1012-2f6fb2)](https://github.com/QWQcool?tab=overview&from=2026-09-20&to=2026-12-19)
[![VLDB 2027](https://img.shields.io/badge/VLDB_2027-CCF--A_已录用-1c3557)](https://arxiv.org/html/2605.02171)
[![dsh-trivium npm](https://img.shields.io/npm/dt/dsh-trivium?label=dsh-trivium%20npm&color=2f6fb2)](https://www.npmjs.com/package/dsh-trivium)
[![Tencent Cloud](https://img.shields.io/badge/腾讯云社区-2024_年度作者-2f6fb2)](https://cloud.tencent.com/developer/user/10787455)

</div>

---

### ⚙️ 核心生产与工程实践

- **高可用多上游 LLM API 网关与路由计费平台** *（线上商业化在运 · 核心开发）*  
  基于开源 `sub2api` 深度二次开发，主导网关与路由架构研发（`Go Gin/Ent` · `Vue 3` · `Python FastAPI/ASGI` · `PostgreSQL` · `Docker`）：构建基于乐观锁（`revision`）的可视化路由工作台，实现全局配比、日配额与故障接替链的事务原子发布及安全回滚；设计 ASGI 边缘网关，覆盖分层等待预算、流式抗截断续写、50ms 计费前拒答校验免扣、P95 首字延迟全链路追踪、蓝绿离线测试门禁及自动化 FinOps 毛利对账（支撑 `800+` 注册用户、日均 `3,700–4,800` 次调用稳定运行）。
- **ArtexFleet · 分布式多节点 AI Agent 集群控制面** *（独立研发）*  
  全栈分布式集群管控平台（`Node.js 24 node:sqlite` · `TypeScript` · `React 19` · `SSH2` · `Docker`）：支持多节点环境预检、双架构容器滚动升级与全量备份；`AES-256-GCM` 本地凭据密库配合随机端口 SSH 隧道与子路径反代实现管控面零公网暴露；落地跨节点人工审批（HITL）收件箱、独立 `~30MB` 零依赖纯内存验活微服务（`SSRF` 防护 / `2s` 热重启），并通过重构 `SQLite` 复合索引消除 `12 秒` 全表扫描瓶颈，配套 `39+` 服务端测试模块与 3 节点本地模拟集群校验门禁。

---

### 📦 代表开源与科研成果

| 项目 / 论文 | 角色与技术栈 | 核心亮点 |
|---|---|---|
| **[Astrmira/TriviumDB](https://github.com/Astrmira/TriviumDB)** | 核心贡献者 · `Rust` `TypeScript` | 195★ 嵌入式向量+图谱+文档一体数据库（QuIVer 工业落地），合入 **7 个核心 PR**：主导内置 V4/V4.1 统一图谱探索与节点文档分屏 Diff 控制台（AI Copilot + 视觉回归测试体系），审计修复并发锁释放、`topK` 越界、整数溢出 DoS 与幂等删除缺陷，同步 `napi` 类型绑定。 |
| **[QWQcool/dsh-trivium](https://github.com/QWQcool/dsh-trivium)** | 作者 · `TypeScript` `TriviumDB` | DeepSeek Harness 进程内图记忆内核：单 `.tdb` 文件零额外服务进程，支持有界实时查询与引用审计快照，**npm 累计下载 1.2 万+**。 |
| **[QuIVer（VLDB 2027 · PVLDB Vol. 20）](https://arxiv.org/html/2605.02171)** | 第三作者 · `CCF-A` `C++` `ANN` | 免训练二值量化 ANN 图索引（12 个百万级数据集召回 `≥88%`、吞吐较 DiskANN/HNSW 高 `2.5–5.5×`、热内存 `<0.9GB`），参与初版 C++ 量化编码内核、并发建图架构设计与 WebUI 可视化界面。 |
| **[QWQcool/AstrmiraVideo](https://github.com/QWQcool/AstrmiraVideo)** | 作者 · `Node 22` `Fastify 5` `React 19` `ComfyUI` | 双轨 AIGC 视频与图像生产工作台：支持多机异构 ComfyUI 算力调度与火山方舟 BYOK 云端轨、DAG 节点编排与乐观锁画布、WebCodecs 浏览器端多轨剪辑、Zod 契约门禁（`CONTRACT V2.111`）。 |
| **[QWQcool/VDACC](https://github.com/QWQcool/VDACC)** | 作者 · `TypeScript` `Bun` `MCP` `SQLite FTS5` | 多平台媒体采集与调度内核：提供 CLI、本地 Web、`stdio MCP` 与 Android 独立端，支持 `artifacts` 可核验交付清单与 FTS5 本地素材检索。 |
| **[QWQcool/GameHall](https://github.com/QWQcool/GameHall)** | 作者 · `C++` `Select EventLoop` `ImGui` | 轻量级 C++ 联网游戏大厅：双事件循环（主循环 + 独立 DB 循环）、Select 非阻塞 IO、顶号二次确认与 15×15 服务端权威对战。 |

---

### 🛠️ 技术栈

<div align="center">

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Lua](https://img.shields.io/badge/-Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)

![React](https://img.shields.io/badge/-React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vue 3](https://img.shields.io/badge/-Vue_3-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![UE5](https://img.shields.io/badge/-UE5-0E1128?style=for-the-badge&logo=unrealengine&logoColor=white)

</div>

---

### 📮 联系方式

**邮箱**：`1330494624@qq.com`　|　**技术专栏**：[腾讯云开发者社区（2024 年度作者）](https://cloud.tencent.com/developer/user/10787455)　|　**GitHub**：[github.com/QWQcool](https://github.com/QWQcool)
