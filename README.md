<p align="center">
  <img src="assets/readme-cover.webp?v=3.9.0" alt="小程序开发工程技能套件 封面" width="100%">
</p>

# 小程序开发工程技能套件

<p align="center">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT">
  <img src="https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/actions/workflows/ci.yml/badge.svg" alt="CI">
  <img src="https://img.shields.io/badge/platform-WeChat%20%7C%20Alipay%20%7C%20Douyin-07C160.svg" alt="Platform: WeChat | Alipay | Douyin">
  <img src="https://img.shields.io/badge/type-Agent%20Skill%20Suite-7B61FF.svg" alt="Type: Agent Skill Suite">
  <img src="https://img.shields.io/badge/category-Evidence--First%20Engineering-FF6B35.svg" alt="Category: Evidence-First Engineering">
  <img src="https://img.shields.io/badge/stack-Taro%20%7C%20uni--app%20%7C%20native-4CAF50.svg" alt="Stack: Taro / uni-app / native">
  <img src="https://img.shields.io/badge/runtime-Python%203.9%2B-3776AB.svg" alt="Runtime: Python 3.9+">
  <img src="https://img.shields.io/badge/lang-中文-EA580C.svg" alt="Language: 中文">
  <img src="https://img.shields.io/badge/status-Active%20Development-22C55E.svg" alt="Status: Active Development">
  <img src="https://img.shields.io/badge/version-3.9.0-0EA5E9.svg" alt="Version: 3.9.0">
</p>

<p align="center">
  <a href="./README.md">中文</a> ·
  <a href="./README.zh-Hant.md">繁體中文</a> ·
  <a href="./README.en.md">English</a> ·
  <a href="./README.ja.md">日本語</a> ·
  <a href="./README.th.md">ไทย</a> ·
  <a href="./README.id.md">Bahasa Indonesia</a>
</p>

**小程序开发工程技能套件** 是一套面向 Agent 的技能套件，专为小程序从 0 到 1 开发、已有项目接管和上线前治理设计。它把「先弄清楚要做什么、怎么做、做到哪一步、有没有证据」这条链路拆成可执行的工程流程，帮助不熟悉小程序开发的人在 Agent 辅助下少踩坑、少返工、不越权。

英文名：**Mini Program Engineering Skill Suite**。

3.6.0 重点补强三件事：数据不一致时分清更新时间差与真实异常；核对状态时同时确认身份、环境和完整范围；删除、清理等操作让预览、确认与实际执行保持一致。沿用已有产品流程，失败保留输入，未知结果先查证，减少用户重复操作和无变化复测。

3.7.0 补强两条既有工作流：[连续反馈](skills/mini-program-project-intake-skill/references/intake-workflow.md)按子项保留原确认与新增未知，并按约定范围收口；[表单纠错](skills/mini-program-ui-device-skill/references/ui-device-workflow.md)核对失败后能定位、改正并保留输入。实际界面与设备效果须在目标项目验证。

3.8.0 补强两条既有工作流：已有记录首次读回尚未完成时，保存按既有完整写入或安全局部更新合同保护未编辑字段；服务端调用外部服务失败时，使用安全错误映射，避免最终认证值进入客户端、日志和页面。仅在对应异步编辑或私密认证链路适用，正常流程不新增等待、确认或外部调用。

3.9.0 将获准的在线历史查询与离线副本保留期分开判断，验证在线宽查是否漏算、旧版写回后离线是否多算。批量清除允许跳过或回放时，验证首项跳过或命中旧收据后，相关内容变化仍能使旧确认失效。

---

## 核心亮点

- **三平台事实层**：微信 / 支付宝 / 抖音的平台规则单一事实源，capability doctor 自动识别项目技术栈与目标平台；检测能力如实分级——微信支持确定性指纹监测，支付宝 / 抖音依赖执行时查官方与用户上报，不假装能自动检测（见[平台规则保鲜](#平台规则保鲜)）。
- **平台规则保鲜流水线**：执行层即时对齐官方现行文档，内容层每周检测漂移；仅审核一致的 `facts.md` 更新自动提 PR，CI 通过后自动合并，其余结果留在 issue（见[平台规则保鲜](#平台规则保鲜)）。
- **真实 Agent CLI 与产物级验证**：tier1 是本地静态检查；tier2/3 和独立模型判定使用真实 Agent 会话，行为版本另需 tier4 匿名项目配对门禁。3.6.0 已完成基于 ZCode / GLM 的分层评测，成品对比和最终独立质量判断使用 GLM-5.3-Flash；具体模型、覆盖范围和证据说明见 [EVALUATIONS.md](EVALUATIONS.md)。
- **日常操作边界更完整**：引导 Agent 检查返回刷新、弹窗关闭重开、连续输入与自动保存、云端失败恢复，防止旧状态干扰新操作；实际效果须在目标项目验证。
- **质量优先、进度可见**：推进主链路并交付可查看成果，按新改动、真实失败或证据缺口补测，及时交接用户选定的人工操作，减少重复确认与配合负担。
- **证据优先工程纪律**：状态必须由匹配证据支撑，没有证据就如实标注 unknown；这套纪律沉淀为领域无关的基础技能层 `foundation/`，可被任何 Agent 工程套件复用（见[设计原则](#设计原则)）。
- **分层评测 + 独立签署**：tier1 结构 / tier2 路由 / tier3 行为 / tier4 匿名合成项目产物非退化，配合 with-skill 与 baseline 独立判定及冻结 held-out 批，门禁全 PASS 才发布（见 [EVALUATIONS.md](EVALUATIONS.md)）。
- **供应链级发布治理**：SHA256 + 双 manifest + fail-closed 出包 + 接收端复验 + 敏感信息扫描清零，六语言 README 结构一致性由脚本守护（见[包完整性](#包完整性)）。

---

## 32 秒看懂这套技能

如果你想先快速了解这套 Skill 解决什么问题、从哪里沉淀出来、适合怎么用，可以先看这个 [32 秒说明视频](https://raw.githubusercontent.com/NocodeMrLi/mini-program-engineering-skill-suite/main/assets/readme-promo.mp4)。

https://github.com/user-attachments/assets/d382951e-5175-48be-b0c0-44ba210706f1

<sub>视频仅用于说明这套 Skill 的定位、来源和使用边界。</sub>

---

## 项目状态

本仓库是这套套件的公开项目主页，已通过 **MIT License** 开源发布。任何人都可以查看、使用、修改和再分发，具体条款见 [LICENSE](LICENSE)。

---

## 它解决了什么问题

做小程序这件事，对没接触过的人来说远比看上去复杂。真正难的往往不是写某一段代码，而是从一开始就不知道该先确认什么、哪些决策会影响后面、什么时候该停下来验证，以及上线前哪些事不能凭感觉跳过。

工具链分散、平台规则琐碎、上线审核环环相扣。无论你是第一次做小程序的产品经理 / 创业者，还是临时接手老项目的开发者，往往会在这些地方反复踩坑：

- 环境装到一半报错、配置前后不一致；
- 上线之后才发现权限漏配，临时补隐私协议；
- UI 在不同机型上严重错位，真机表现和模拟器完全两个样子；
- 提审版本和发布版本混淆，误把没验收的代码送审；
- 误操作把没确认的改动推到了线上，要紧急回滚……

**小程序开发工程技能套件** 把这些容易踩坑的环节打包成 Agent 可以直接执行的工程能力：先梳理目标和边界，再形成产品规格和工程方案，然后小步实现、分层验证、收口发布风险。**它不替你做商业和产品决定，但能让一个不懂小程序开发的人在 Agent 的辅助下走完从 0 到 1 的关键路径，知道下一步该做什么、为什么做、做到什么程度才算有证据。**

---

## 真实项目来源：语宠精灵

这套 Skill 不是从抽象教程里写出来的，而是从真实微信小程序「语宠精灵」的长期开发协作中提炼出来的。它沉淀的是小程序从 0 到 1 的产品拆解、工程实施、验证验收、发布准备和证据管理方法。

<p align="center">
  <img src="assets/wordpet-origin-case.png" alt="语宠精灵真实项目来源案例：学习卡片、读一读、成长地图和小程序二维码" width="100%">
</p>

<sub>「语宠精灵」仅作为真实来源案例展示。本仓库只公开可复用的小程序开发工程方法，不包含该小程序源码、AppID、云资源、私有配置、业务数据、审核状态或内部开发记录。小程序二维码仅用于体验真实案例，扫码结果以微信平台当前状态为准。</sub>

---

## 它帮助 Agent 做到这些事

- **接手项目**：先摸清现有的项目状态再动手改，避免破坏已有功能；
- **澄清需求**：把模糊的产品想法转成可以验收的明确规格；
- **沉淀决策**：把已经定了的产品决策落到架构、数据、接口、权限和兜底逻辑上；
- **安全改代码**：在保留原有成果的前提下，做小颗粒、可回滚的改动；
- **逐级验证**：把 UI 预览、用户确认、集成验证、机型适配、最终验收当成互相不等价的环节；
- **用证据排错**：依据真实证据定位问题，而不是凭感觉猜；
- **如实汇报**：老老实实报告当前验证到了哪一步，不夸大也不省略；
- **平台规则保鲜**：执行发布、提审、隐私申报等平台触点步骤时，按官方现行规则执行，不被套件内置的旧规则带偏（见下文「平台规则保鲜」）。

---

## 平台规则保鲜

平台规则会持续变化，任何写死在技能里的规则都会过期。这套套件采用「**执行层即时保鲜，内容层受控进化**」：

- **执行前核对官方依据**：上传、提审、发布、隐私申报和配额等步骤，要求 Agent 核对事实的日期、来源与适用范围，过期或高风险事项再查官方现行文档。无法确认时保留 unknown 并停止依赖该事实的操作；这项流程不能保证旧版本始终正确，仍需及时更新本机套件。
- **套件内容受控升级**：维护方通过漂移检测工具（对官方文档做指纹比对）发现规则变化后，经多轮独立审计提交更新；你可以在 [Issues](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/issues) 用 **Platform rule drift** 模板上报你发现的规则变化（自愿，预填好格式）。
- **想用最新版教材**：从 [Releases](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases) 下载新包并 `install.sh --force` 重装即可；套件永远不会静默自动更新你的本地安装。

平台事实与规则地图位于仓库 `platforms/` 目录，当前覆盖微信、支付宝、抖音三个平台：微信支持确定性指纹监测（每周自动漂移检测）；支付宝与抖音的官方文档为客户端渲染，确定性指纹无法观测内容变化，如实标注为 manual-only——保鲜依赖执行时查官方与用户上报，不假装能自动检测。未收录的平台一律查官方并保持 unknown，不猜测。

规则摘要、核验日期与官方来源见[微信平台事实](platforms/wechat/facts.md)。执行平台操作前，仍须核对官方现行文档。

---

## 能力清单

| 模块 | 作用 |
| --- | --- |
| 项目摸排 | 只读地摸清现有项目，输出事实清单、风险清单和变更边界 |
| 产品规格 | MVP 范围、用户流程、状态矩阵、验收标准 |
| 架构设计 | 模块、数据、接口、权限、异常处理策略的统一决策 |
| 平台适配 | 微信小程序工具链、隐私、权限、平台方证据沉淀 |
| 落地实现 | 小颗粒改动 + 测试 + 已验收成果保护 |
| UI 与机型适配 | 设计稿还原、预览先行、响应式 / 多机型核验 |
| 调试排错 | 复现、并列假设、根因定位、防回归验证 |
| 验证 | 静态检查、单元、集成、模拟器、真机、云端、上线多层证据分级 |
| 上线就绪 | 版本、构建、安全、隐私、回滚、上传 / 审核 / 发布证据治理 |

---

## 设计原则

- **事实先于动作**：没摸清现状，别动项目。
- **证据对齐状态**：报什么状态，就得有什么状态被真实验证过。
- **环节边界明确**：预览、实现、构建、上传、审核、验收、上线、回滚 —— 这些环节互相不可替代。
- **外部动作独立授权**：上传、提交审核、发布、云端改动、仓库公开放开等外部写动作，分别独立授权。
- **私有信息隔离**：对外分发的包，必须先过脱敏和敏感信息检查。
- **真机才是真相**：本地检查、静态检查、模拟器都不能替代真机、体验版、生产环境的真实证据。
- **平台规则保鲜**：执行以官方现行规则为准，套件内置规则只作缓存不作权威。

---

## 适用场景

这套套件适合在以下场景里辅助 Agent 完成小程序工程任务 —— 尤其是当项目已经累积了产品决策、UI 约定、平台约束和发布风险之后。

典型的使用场景包括：

- 接手一个陌生的小程序仓库；
- 从零开始规划一个新小程序；
- 在不破坏已有验收成果的前提下实现一个新功能；
- 检查项目当前是否到了可以上传、提审或发布的状态；
- 把反复出现的工程判断沉淀成可复用的 Agent 行为。

---

## 使用方法

### 1. 安装到支持 Agent Skill 的应用

推荐优先从 [GitHub Releases](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases) 下载已经导出的公开包；如果你想查看源码、参与修改或让 Agent 自动处理，也可以克隆本仓库到支持 `SKILL.md` 或项目规则的 Agent 应用目录中。

如果你不想手动执行命令，可以先把下面这句话复制给自己正在使用的 Agent。只要它有联网、Git 和本地文件写入权限，它通常可以自动判断安装位置并完成安装：

```text
https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git 帮我安装这个技能
```

如果 Agent 无法访问本地文件系统，或你想自己控制安装位置，可以使用下面的安装器或命令行方式。

| 应用 / 运行器 | 推荐安装位置 | 调用方式 |
| --- | --- | --- |
| Codex App / Codex 本地 Skills | `~/.codex/skills/mini-program-engineering-suite` | `/mini-program-engineering-suite` |
| 通用 Agent Skills | `~/.agents/skills/mini-program-engineering-suite` | `/mini-program-engineering-suite` |
| Claude Code | `~/.claude/skills/mini-program-engineering-suite` | `/mini-program-engineering-suite` |
| GitHub Copilot Coding Agent | `.github/skills/mini-program-engineering-suite` | 在仓库任务中按 Skill 说明触发 |
| Cursor | `.cursor/rules/mini-program-engineering-suite` | 作为项目规则 / Skill 说明使用 |
| Windsurf / Cline / Roo Code / Gemini CLI / Kiro / Trae / Goose / OpenCode | 对应应用的 skills 或 rules 目录 | 按该应用的 Skill / Rules 机制触发 |

安装器示例：

```bash
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git
cd mini-program-engineering-skill-suite
bash install.sh --target auto
```

如果要安装到某个项目的 GitHub Copilot 或 Cursor 规则目录，请显式传入项目路径：

```bash
bash install.sh --target codex
bash install.sh --target agents
bash install.sh --target copilot --project /path/to/your-mini-program-project
bash install.sh --target cursor --project /path/to/your-mini-program-project
```

其中 `--target codex` 对应 `~/.codex/skills`，`--target agents` 对应 `~/.agents/skills`。

安装器默认不覆盖已有目录；需要替换时加 `--force`，旧目录会先移动为带时间戳的备份。

通用安装示例：

```bash
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git \
  ~/.agents/skills/mini-program-engineering-suite
```

Claude Code 示例：

```bash
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git \
  ~/.claude/skills/mini-program-engineering-suite
```

GitHub Copilot 项目级安装示例：

```bash
mkdir -p .github/skills
git clone https://github.com/NocodeMrLi/mini-program-engineering-skill-suite.git \
  .github/skills/mini-program-engineering-suite
```

### 2. 在新会话中调用

安装后重新打开一个 Agent 会话，直接描述任务即可。支持显式调用主 Skill：

```text
/mini-program-engineering-suite 我想从 0 到 1 做一个微信小程序，请先帮我梳理产品范围和开发步骤。
```

也可以直接描述阶段任务，让 Agent 路由到对应组件：

```text
帮我接手这个小程序项目，先只读看清现状，不要改代码。
```

```text
这个小程序准备提审了，帮我做发布前检查，但不要上传、不要提交审核。
```

### 3. 按阶段交付

推荐把任务拆成「产品规格 → 架构方案 → 实现 → UI / 真机适配 → 验证 → 发布准备」几个阶段推进。每一阶段都要求 Agent 说明：

- 当前结论是什么；
- 依据哪些文件、测试、截图、日志或平台证据；
- 哪些内容还没有验证；
- 下一步需要你确认什么。

已有项目一定先做只读项目摸排，再决定是否修改。上传、提交审核、发布、云端改动、仓库权限变更等外部动作，都需要单独授权。

### 更新已安装副本

仓库合并或发布 tag 不会自动替换本机技能文件。从 Releases 下载并验证公开包后，在解压目录执行：

```bash
cd mini-program-engineering-suite-v3.9.0
bash install.sh --target auto --force
```

安装器会先把旧目录移到原目录旁的时间戳备份；请按安装器输出的本次备份路径，将它移到技能发现目录之外。检查每个实际安装位置的 VERSION；若单独安装过子技能，也要同步其副本或入口，避免新旧混用。更新内容可在下一轮对话或新会话中读取。

---

## 它不会做什么

这套套件不会自动安装项目依赖、创建云端资源、上传包、提交审核、发布版本，或改动线上状态。它可以准备好证据和操作指引，但每个外部动作都仍需独立授权。

---

## 验证

当前套件版本在发布前会经过：结构校验、敏感信息扫描、对公包导出的确定性检查、清单核对、路由评估、行为评估和独立终审。

CI 还强制全仓脚本语句覆盖率不低于 85%，评估门禁、SemVer 建议器、敏感扫描和接收端复验四个关键模块的分支覆盖率不低于 90%。minor/major 行为版本还必须提供独立匿名合成项目 baseline/with-skill 同题配对的 Tier 4 产物非退化 PASS，并用仓库可信公钥验证签名的新鲜九阶段声明；声明绑定业务候选提交，后续 tag 封装提交只允许加入当前版本脱敏证据且行为/基架指纹必须不变。patch 版本复用历史评测时，同样必须签名绑定候选 tag、来源 tag/commit、九阶段 PASS 摘要及候选行为/评测基架指纹；任一绑定不一致即阻断发布。

评测分层、证据边界与各版本公开摘要见 [EVALUATIONS.md](EVALUATIONS.md)。评测引擎与模型可插拔（codex / claude / gemini / OpenAI 兼容 API 任一可用者均可充当被测与判定引擎），审计元数据如实记录当次使用的引擎与模型；跨引擎通过是更强证据，分数不跨引擎直接比较。

接收一个包时，通过它的 `package-manifest.json` 校验完整性；源码工作副本在分发前会先经过校验和敏感扫描。

如果你克隆了本仓库，可以在本地运行零依赖自检：

```bash
python3 -m unittest discover -s tests -q
python3 scripts/validate_suite.py .
python3 scripts/check_i18n_readme_structure.py .
python3 scripts/scan_sensitive_content.py . --format json
```

发布或分发前，再执行一次确定性导出与接收端复验：

```bash
export_dir="$(mktemp -d)"
python3 scripts/export_public_package.py . --output "$export_dir/package"
python3 "$export_dir/package/scripts/verify_public_package.py" "$export_dir/package"
```

这些命令也是 GitHub Actions CI 的核心检查项。

---

## 包完整性

请优先使用 [GitHub Releases](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases) 这样的 **可信来源** 中的版本化发布包，不要混用不同版本的文件；仓库中的 `VERSION` 是版本号的唯一权威。每个 Release 会附带公开包压缩文件、`package-manifest.json`、`gate-summary.json` 和覆盖三者的 `SHA256SUMS`，用于确认下载产物没有被传输损坏或混入其他版本文件。仓库已启用不可变 Release：全部附件在草稿阶段附齐，发布后 tag 与附件不可替换；`gate-summary.json` 可用于回读本次 SemVer 与签名评测门禁结论。

校验 Release 附件。Linux / GitHub Actions 可用：

```bash
sha256sum -c SHA256SUMS
```

macOS 可用：

```bash
shasum -a 256 -c SHA256SUMS
```

然后解压并复验包内清单：

```bash
tar -xzf mini-program-engineering-suite-v3.9.0.tar.gz
python3 mini-program-engineering-suite-v3.9.0/scripts/verify_public_package.py \
  mini-program-engineering-suite-v3.9.0
```

如果你拿到的是其他渠道提供的包，也可以通过包内 `package-manifest.json` 重新计算每个文件的大小和 SHA-256 摘要：

```bash
python3 <包目录>/scripts/verify_public_package.py <包目录>
```

这条命令只确认包本身的完整性，**不证明**发布者身份、平台审核结果或生产发布状态。请保留上一个已校验过的包及其清单摘要，以便后续版本回退。

---

## 当前版本

3.6.0 补强多时点外部核验、状态与身份分离，以及破坏性操作从预览到原子执行的范围绑定；沿用用户已有流程，减少无必要确认、重传和重复测试。GLM 测评范围与实际发布结果见 [EVALUATIONS.md](EVALUATIONS.md) 和 Release。

当前版本：**3.9.0**；[公开包与发布状态](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.9.0)。版本历史见 [CHANGELOG.md](CHANGELOG.md)，测评与证据边界见 [EVALUATIONS.md](EVALUATIONS.md)。

v3.6.0 发布验证：386/386 项确定性测试、最终签名提交 CI 9/9、12/12 个技术及协作场景通过；两个案例共 8 份最终报告的成品对比平均提升 2.7375，候选关键错误及关键维度退化均为 0。两次最终独立质量判断、可信 RSA 验签通过；四个发布附件的校验和及 129 个公开文件与 tag 导出逐字节一致。这些受控验证不替代目标项目的真机、云端或真实交易验收，也未量化证明工程提速。

---

## 许可证

本项目采用 **MIT License** 开源发布，详见 [LICENSE](LICENSE)。你可以自由使用、修改、分发和商用本项目，但需保留版权声明与许可说明。
