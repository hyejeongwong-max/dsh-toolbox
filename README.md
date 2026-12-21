# DSH Toolbox

<p align="center">
  <img src="docs/assets/dsh-switchboard-gui.png" alt="DSH Switchboard：本地 Profile 健康检查、Bundle 变更计划、Bundle 清单与最近活动" width="920">
</p>

<p align="center">
  <b>DeepSeek Harness 的本地优先工具箱</b><br>
  产品调研 · 上下文切换 · 插件预检 · 兼容性雷达，外加一个可回滚的可视化控制台
</p>

<p align="center">
  <img src="https://img.shields.io/badge/DSH-0.1.1--rc.2-0b6ff4?style=flat-square" alt="DSH 0.1.1-rc.2">
  <img src="https://img.shields.io/badge/Node.js-22.19%2B-339933?style=flat-square&logo=node.js&logoColor=white" alt="Node.js 22.19+">
  <img src="https://img.shields.io/badge/local--first-SQLite-168f91?style=flat-square&logo=sqlite&logoColor=white" alt="Local-first SQLite">
  <img src="https://img.shields.io/badge/license-noncommercial-d63d4b?style=flat-square" alt="Noncommercial license">
</p>

<p align="center">
  <a href="https://dsh-toolbox.lisongyang0130.chatgpt.site"><strong>在线 Demo</strong></a>
  ·
  <a href="#五分钟安装"><strong>五分钟安装</strong></a>
  ·
  <a href="README.en.md"><strong>English README</strong></a>
</p>

> [!IMPORTANT]
> **实验性 MVP · 仅限非商业使用。** DeepSeek Harness 仍处于 Developer Preview，升级可能影响 Profile Bundle 的兼容性。本项目独立开发，与 DeepSeek 官方无隶属或背书关系。

> [!NOTE]
> 在线 Demo 是一个"安全沙盘"：健康检查、Bundle 开关、变更计划、活动记录、回滚全部只在当前浏览器内存里模拟，刷新即重置。它不会连到你电脑、不读你的 DSH Profile、API 凭据或 SQLite 数据。要连真实数据请装本地版。

## 这是什么

DSH Toolbox 是 DeepSeek Harness 的个人本地工作流伴侣，由 **4 个插件 + 1 个控制台** 组成：

- 4 个插件以原生 **DSH Profile Bundle** 的形式跑在 Harness 里，给 Agent 增加"产品调研、上下文路由、插件体检、兼容性比对"四类能力；
- **DSH Switchboard** 跑在 Harness 进程之外，负责看 Profile、跑健康检查、预览 Bundle 变更、做备份、以及把改动安全回滚。

整套设计的底线是一句话：**你的配置改动永远先出计划，经你确认才落盘，落盘后留可审计的事务记录，出问题能退回上一步。**

没有账号、没有托管后端、没有行为分析、没有遥测、没有后台版本检查、没有自动升级。真实运行数据只落在本地 SQLite 里。

## 适合谁用，不适合谁

| 你可能是 | 是否合适 |
|---|---|
| 在本机折腾 DSH 个人工作流，想让自己装的一堆插件别互相打架 | ✅ 正好对口 |
| 想给 DSH 装配插件但怕一改就启不来 | ✅ Switchboard 的计划 + 备份 + 回滚就是为这个写的 |
| 想把调研过程（来源、证据、评分、报告）沉淀成结构化数据 | ✅ 产品调研工作台 |
| 想拿它做付费产品、外包交付、或在公司内部当生产力工具 | ❌ 非商业许可不允许 |
| 想用它爬需要登录/验证码的页面 | ❌ 明确不支持，MVP 之外 |

## 五个组件

| 组件 | 日常用来做什么 | 工具数 |
| --- | --- | ---: |
| [`@dsh-toolbox/product-research-workbench`](packages/product-research-workbench) | 导入 URL 或粘贴文本作为证据，整理发现、评估机会点、备份项目、产出 Markdown / HTML 报告 | 12 |
| [`@dsh-toolbox/context-switchboard`](packages/context-switchboard) | 把任务路由进有边界的上下文，激活原生运行时上下文，并支持回滚 | 10 |
| [`@dsh-toolbox/plugin-preflight`](packages/plugin-preflight) | 安装前静态体检本地 Bundle：包语义、能力、策略、SBOM、指纹 | 2 |
| [`@dsh-toolbox/compatibility-radar`](packages/compatibility-radar) | 发现 Bundle、与目标运行时比对、保存与比较快照、生成升级报告 | 7 |
| [`@dsh-toolbox/dsh-switchboard`](packages/dsh-switchboard) | 统一控制面：发现 Profile、看 Bundle、出变更计划、校验、备份、报告、回滚 | CLI / 控制面 |

前四个可独立安装；第五个是本地控制面。调研工作台及相关报告支持 Markdown 与 HTML 双输出，运行时数据默认存 SQLite。

## 在线 Demo 与本地安装的区别

| 能力 | 在线 Demo | 本地安装 |
| --- | --- | --- |
| 浏览四个视图、固定活动侧栏 | 可用 | 可用 |
| 切换 Profile、筛选活动、查看 Bundle 计划 | 浏览器内存模拟 | 连真实本地数据 |
| 执行 `dsh --dump-config` 健康检查 | 模拟成功 | 真实执行命令 |
| 写 Profile、备份、回滚、生成报告 | 不写入，刷新重置 | 确认计划后真实执行 |
| 数据去向 | 当前浏览器内存 | 你电脑上的 SQLite 与私有目录 |

## 五分钟安装

### 0. 环境要求

- Node.js `^22.19.0 || >=24.0.0`（依赖内置的 `node:sqlite`，不需要额外编译）
- npm（用于打包本地 Bundle）
- `@deepseek-ai/dsh@0.1.1-rc.2`
- 一个**你有权修改**的本地 DSH profile

只读查看 Profile 不需要 `dsh` 在 `PATH` 里；但**应用或回滚变更必须要**，因为一次成功的 `dsh --profile <name> --dump-config` 才是运行时安全闸门。

已验证的组合：

| 组件 | 测试版本 |
| --- | --- |
| DeepSeek Harness | `0.1.1-rc.2` |
| DSH Tools | `0.1.1-rc.2` |
| Cordis | `4.0.1` |
| Node.js | `24.x` 及声明的 `22.19+` |

### 1. 装 CLI

```sh
npm install --global @deepseek-ai/dsh@0.1.1-rc.2
dsh --version
```

### 2. 克隆并打四个包

```sh
git clone https://github.com/hyejeongwong-max/dsh-toolbox.git
cd dsh-toolbox

mkdir -p dist
npm pack --workspace @dsh-toolbox/product-research-workbench --pack-destination dist
npm pack --workspace @dsh-toolbox/context-switchboard --pack-destination dist
npm pack --workspace @dsh-toolbox/plugin-preflight --pack-destination dist
npm pack --workspace @dsh-toolbox/compatibility-radar --pack-destination dist
```

打包不会执行插件代码，也不需要先装仓库依赖。

### 3. 装进一个 profile

```sh
dsh plugin --profile toolbox add ./dist/dsh-toolbox-product-research-workbench-0.2.1.tgz
dsh plugin --profile toolbox add ./dist/dsh-toolbox-context-switchboard-0.2.1.tgz
dsh plugin --profile toolbox add ./dist/dsh-toolbox-plugin-preflight-0.2.1.tgz
dsh plugin --profile toolbox add ./dist/dsh-toolbox-compatibility-radar-0.2.1.tgz
```

按需装其中几个也行。每个包都钉死了所需的最小 DSH 工具定义运行时，保证在仓库外部安装也稳定；没有 install 生命周期脚本。

### 4. 验证并启动

```sh
dsh --profile toolbox --dump-config   # 应能看到四层 bundle
dsh --profile toolbox
```

## 打开可视化控制台

Switchboard 是一个本地设置应用：列出已装的 Profile 和 Bundle、检查 Profile 能不能启动、预览每一次改动，并留一份备份以便回滚。中间面板有四个视图：

- **DSH Profiles** — 看 Profile、跑健康检查、审 Bundle、生成启用/禁用计划
- **Plugins** — Bundle 清单与兼容状态
- **Activity** — 本地计划、校验、已应用变更、回滚记录
- **Settings** — 探测到的 DSH 运行时与本地数据位置

启动：

```sh
pnpm install --frozen-lockfile
pnpm switchboard:gui
```

然后打开 `http://127.0.0.1:4173/`。服务只监听本机，从 `$DSH_HOME/profiles` 读配置，**从不显示 API 凭据的值**，写 Profile 前必须经过确认步骤。

手动备份对话框里有一个 **Back up now**；恢复某个手动快照时，Switchboard 会先把当前 Profile 存成一个新的恢复点，再还原所选快照并跑 DSH 配置校验——校验失败会自动尝试退回那个恢复点。

## 用命令行管理 Profile

Switchboard 目前是源码分发的技术预览版，不是任何 Profile 的 npm 依赖，在仓库目录里跑：

```sh
npm run switchboard -- detect
npm run switchboard -- profiles
npm run switchboard -- inspect toolbox
npm run switchboard -- health toolbox
npm run switchboard -- backup toolbox
```

变更类命令**默认只出计划，不加 `--apply` 不会动任何东西**：

```sh
npm run switchboard -- bundle disable toolbox @dsh-toolbox/context-switchboard
npm run switchboard -- bundle disable toolbox @dsh-toolbox/context-switchboard --apply
npm run switchboard -- history
```

它用 SHA-256 状态指纹、原子写备份、SQLite 收据来保证一致性：**过期的计划会被拒绝执行，如果之后你手改过配置，回滚也会被拒绝**，避免覆盖你后来做的编辑。

细节见 [Switchboard README](packages/dsh-switchboard) 与 [架构 RFC](docs/RFC-DSH-SWITCHBOARD.md)。

## 四个插件怎么用

这些包在 DSH 里注册**工具**，不是独立的 shell 命令。你要么直接点名工具，要么描述目标让 Agent 自己选。

### 产品调研工作台 Product Research Workbench

```text
research_create → research_add_source → research_extract
→ research_evidence_add（可选，人工补正）
→ research_analyze → research_report
```

示例请求：

```text
新建一个调研项目叫「本地 AI 调研工作流」，
把这段访谈文本导入并抽取证据，分析机会点，
然后同时生成 Markdown 和 HTML 报告。
```

URL 导入只接受公开、无需登录的 `http(s)` 页面，默认拦截 loopback、内网、link-local、云元数据等非公开地址。带登录的抓取、浏览器 cookie、绕验证码、社媒爬取都不在 MVP 范围内。

### 上下文切换 Context Switchboard

```text
context_profile_save → context_route → context_activate
→ context_current / context_history → context_rollback
```

示例请求：

```text
保存一个叫「DSH 插件开发」的上下文配置，关键词是
"dsh"、"cordis"、"plugin"，预算 1200 token。
把这个任务路由过去，激活最合适的那个，并给我激活回执。
```

激活走的是 DSH 原生 `systemPrompt.context()` 注册表，只注入一份有边界的运行时上下文快照，**不会替换**部署人设、沙箱策略或审批策略。

### 插件预检 Plugin Preflight

```text
对 packages/context-switchboard 跑 plugin_preflight_scan，
逐条解释发现项，然后生成 Markdown 与 HTML 审计报告。
```

纯静态只读：不执行脚本、不装依赖、不跟随符号链接、不联网查注册表。**扫描干净不等于安全保证。**

### 兼容性雷达 Compatibility Radar

```text
发现 packages 下的 DSH bundle，对照 DSH Tools 0.1.1-rc.2、
Cordis 4.0.1 和我当前的 Node 版本检查一遍，保存一份兼容性快照。
```

准备升级 DSH 或 Cordis 之前，先存第二份快照，再用 `compatibility_diff` / `compatibility_report` 找回归。它**从不自动升级**任何东西。

## 数据存在哪

| 组件 | 默认本地目录 |
| --- | --- |
| Product Research Workbench | `~/.local/share/dsh-toolbox/product-research-workbench` |
| Context Switchboard | `~/.local/share/dsh-toolbox/context-switchboard` |
| Plugin Preflight | `~/.local/share/dsh-toolbox/plugin-preflight` |
| Compatibility Radar | `~/.local/share/dsh-toolbox/compatibility-radar` |
| DSH Switchboard | `~/.local/share/dsh-toolbox/dsh-switchboard` |

插件与控制面用 SQLite，并按需生成 Markdown 和自包含 HTML 报告（报告不加载任何远程脚本）。数据库、报告、导出、会话、环境文件、cookie 都已在 `.gitignore` 里排除，但每次提交前仍建议看一眼暂存区。

调研报告和导出内容可能包含来源原文、引文、URL、本地路径、项目名、受版权保护的素材或个人信息，分享前请自行过一遍。完整边界见 [PRIVACY.md](PRIVACY.md) 与 [SECURITY.md](SECURITY.md)。

## 目录结构

```text
packages/
  product-research-workbench/   12 个调研工具
  context-switchboard/          10 个上下文路由工具
  plugin-preflight/             2 个静态体检工具
  compatibility-radar/          7 个兼容性工具
  dsh-switchboard/              控制面 CLI
  dsh-switchboard-gui/          本地浅色主题 GUI
docs/
  RFC-DSH-SWITCHBOARD.md        控制面架构设计
  ROADMAP.md                    路线图
  flows/                        导航与活动数据流图
  assets/                       截图
scripts/validate-workspace.js   工作区一致性校验
.github/workflows/ci.yml        CI
```

## 开发与测试

```sh
node --test packages/*/test/*.test.js     # 单元测试
npm run check                             # 校验工作区 + 测试 + GUI 构建
npm run pack:check                        # 四个包的打包预演
```

CI 在 Ubuntu 上用 Node 22.19 和 24.x 跑完整检查与打包矩阵，另有一个 `windows-latest` 任务专门验证 Switchboard 能否在不开启 shell 执行的前提下识别并调用 npm 安装出来的 `dsh.cmd`。

## 常见问题

**需要联网吗？** 运行时不需要。没有后台版本检查、没有遥测、没有自动更新。

**会不会把我 API key 读走/显示出来？** Switchboard 只从 `$DSH_HOME/profiles` 读配置，且界面不展示凭据值；所有写入都要先出计划再确认。

**改坏了怎么办？** 每次写入前有原子备份，`history` 能看事务记录，回滚会拒绝覆盖你后来的手动编辑。

**能只装一个插件吗？** 能，四个包互相独立，按需装。

**能商用吗？** 不能，见下节。

## 许可证与出处

`0.2.1` 及之后版本以源码可见形式发布，采用 [PolyForm Noncommercial License 1.0.0](LICENSE)。

允许：个人学习、研究、实验、业余项目、教育、慈善与非营利、公共研究、公共安全、环境保护及政府工作等许可定义内的用途。

**不允许商业使用。** 包括但不限于付费产品与服务、产生收入的操作、商业咨询交付物、内部商业获益；也不得用于修改版或衍生作品。若本摘要与许可原文冲突，以许可原文为准。

该限制针对 DSH Toolbox 自身代码；DeepSeek Harness、Cordis、DSH Tools 等依赖仍遵循各自许可，见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

> 历史说明：早期已按 MIT 分发出去的副本，仍适用当时随附的授权；`0.2.1` 的许可变更不追溯撤销已授予的权利。

**关于本仓库**：代码源自 [HiWhaleW/dsh-toolbox](https://github.com/HiWhaleW/dsh-toolbox)（`0.2.1`），本仓库保留原始 LICENSE、第三方声明与全部代码，仅新增中文 README（英文原版见 [README.en.md](README.en.md)）。中文文档整理：hyejeong。

## 贡献

参与前请读 [CONTRIBUTING.md](CONTRIBUTING.md) 与 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。提交贡献即表示同意其按仓库当前的非商业许可分发。
