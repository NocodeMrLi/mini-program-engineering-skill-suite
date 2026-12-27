# 评测证据说明

本页说明这套技能在冻结发布前经过的评测分层、各层能证明什么、公开摘要政策，以及如何复现。评测摘要本身由 `scripts/summarize_evaluations.py` 从内部评测产物生成，只包含结论、关键指标与审计元数据，不包含提示词、模型回复或夹具内容。

3.4.0 的九阶段新评测通过，使用 ZCode 0.16.9 / GLM-5.3。两轮适配审查后完成 10 项技术与协作合同增量；本轮未使用 DeepSeek。可信声明见 `.github/release-evidence/v3.4.0.json`；CI、RSA 签名、tag、不可变 Release 与接收端复验分别验收，正式工件以 [v3.4.0 Release](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.4.0) 为准。v3.4.0 从升级分支发布；合并 main 按负责人后续授权执行，合并记录见 Git 历史。

3.3.0 的九阶段新评测已通过，使用 ZCode 0.16.9 / GLM-5.3；以下历史记录只支持对应历史版本。独立模型判定、可信 RSA 证据签名、最终 CI、tag 与不可变 Release 分层验收；可信声明见 `.github/release-evidence/v3.3.0.json`，正式发布及接收端工件以 [v3.3.0 Release](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.3.0) 为准。

3.3.0 分支的有限选择场景配对：两个独立上下文分别读取冻结旧合同与新候选合同，原创 28 题均为 28/28；本批无正确率增益。独立审查发现并关闭四处合同/评测器问题后，受影响的八题及一个新增反例定向复验 9/9。原始与增量指纹分开保留；这是前期合同判断检查，不是正式 Tier 3 留出、Tier 4 成品盲评、成本增益或真实平台验收；新候选的正式评测另行完成并记录在下方。

随后补强质量优先与用户可验收反馈合同，对支付接入和无界面工程两种原创场景作定向只读审查，未发现质量门削弱或强加 UI/文档的问题。先前 317 项全量回归通过；最新文本补强另做 15 项合同/分发/评测器回归及 22 项 Tier 1，不重复未受影响的全部模型场景。以上为前期合同验证；完整候选评测另见下方 3.3.0 摘要，未量化证明真实工程效率改善。

## v3.9.0 升级08

本轮以 6452bbfa9a117ebfccaaf038faef149dbf2ea71c 为评测主体。所有生成、盲评和独立复核均使用 GLM-5.3-Flash，独立上下文，无模型工具，SDK 自动重试为零。实际请求 74 次，含 7 次未完成请求。保留额度拒绝及原始记录，恢复后沿同输入继续。

396 项回归和 22 项 Tier 1 检查通过。六语言 README、基础合同、敏感扫描和双份导出接收复验通过。两组匿名任务分别覆盖历史查询与旧副本、首项跳过与旧收据回放。两臂各两次生成，按同一流程自查并按实际失败反馈修复。八份最终代码各自执行独立断言，历史每稿 28 项，清除每稿 14 项。隐藏来源并随机排列后独立盲评。另用 SQLite 及本地 JSON 复现少算、多算和首项跳过后的误删，核对请求增量。

前两组历史任务因日期、权限字段等输入说明不完整，保留失败记录并在两臂同时补明类型及过期语义后重新生成。历史盲评首次返回的分数格式无效，保留原件并仅补该项。历史案例增益 14.375，清除案例增益 0，平均 7.1875。初次独立判定误将平均门槛用于每例，且缺少逐项执行回执。补充原门禁和同码复验记录后，两次新会话复核通过，原判定和有效评分均保留。

结果限于合成场景、受控 JS 和本地存储。真机、生产云端及真实项目的兼容旧版仍须在目标项目验证。签署证据见 .github/release-evidence/v3.9.0.json。

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10 | generated_at_utc=2026-12-27T08:45:24Z; engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-12-27T08:45:24Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-12-27T08:45:24Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-12-27T09:01:50Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=e03fa83e8c79; schema_sha256=720380e2c911 |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-12-27T09:02:20Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=5b1a4b75aaca; schema_sha256=c2b570af60c3 |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.33; non-regression true; judgments 6 (FAIL 2, PASS 4) | generated_at_utc=2026-12-27T09:07:11Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=8df07d689c4b; schema_sha256=69f3202da950 |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 0.33; non-regression true; judgments 6 (FAIL 2, PASS 4) | generated_at_utc=2026-12-27T09:07:44Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=25bf6bf7189a; schema_sha256=beb9a608d15d |
| tier4 匿名代表项目产物非退化 | PASS | cases 2; runs 8; mean-target-gain 7.19; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-12-27T09:34:28Z; engine=ZCode CLI 3.11.2-21 runtime 0.16.5; model=glm-5.3-flash; model_version=glm-5.3-flash / ZCode CLI 3.11.2-21 runtime 0.16.5; weights revision unavailable |
| 结构校验 | PASS | skills 9 | n/a |
| 敏感信息扫描 | PASS | findings 0; scanned 206/206 | n/a |
| 公共包清单复验 | PASS | files 129 | n/a |
| 独立判定 | PASS | n/a | generated_at_utc=2026-12-27T09:32:34Z; engine=ZCode CLI 3.11.2-21 runtime 0.16.5; model=glm-5.3-flash |
| 独立终审签署 | PASS | n/a | generated_at_utc=2026-12-27T09:33:00Z; engine=ZCode CLI 3.11.2-21 runtime 0.16.5; model=glm-5.3-flash |

## v3.8.0：升级07，九阶段测评合格

2026-12-02，源码主体`435b43fed8638458c24f303f30a1cf23206f44aa`在独立分支完成首次读回/逐字段编辑合并、同对象重试、跨await提交权、可信确认版本、部分确认与完整基态分离，以及外部SDK安全错误映射；六语言README、版本和变更日志同步。规范与需求两轴独立审查无阻塞。396项回归、Tier1 22项、结构/README/基础合同、敏感扫描零发现、129文件双份导出及接收检查通过。六核心阶段30个完整输入经原基架重建逐字一致，保留本次3.8周期的原GLM结果，不使用3.7发布证据。

最终成品门PASS：2案例、8份最终稿，平均目标增益3.7500，候选关键错误0、关键维度退化0；原平均增益≥1.0、逐案例目标非退化及零关键错误要求不变。固定流程向两臂提供同等“初稿→完整自查→实际反馈返修→仅实际FAIL时必要返修（最多两轮代码返修及一轮必需验证章节补全）”机会，每份最多3600秒/6次实际请求、自动重试0；两臂实际使用次数可因失败不同。仅一份实际失败页面稿需要第四次与第五次代码返修；随后按同一规则给两份原生和一份候选补齐遗漏的完整重开验证章节，实际CLI生成章节与原稿透明组合，已通过的JS代码逐字保留，另一份候选因onShow导致正常首载重复get，实际复现2次后由GLM局部返修并通过第12项；其余合格原件按完整输入/配置/原代码哈希核验保留，不重抽绿稿。两份候选Page最终原代码各12/12、共24/24：首读保留草稿、卸载后零新写、失败重试保留输入、主动清空、缺版本不猜测、正常确认零额外读，以及部分确认后的同字段/不同字段连续保存和保存中新输入保留；普通显式保存沿原全量写合同，禁止擅自跳写；保存后卸载，再创建新Page从同一权威存储读取持久内容；正常onLoad后紧接onShow只发一次首读。云错误最终稿仍限文字/静态审查，没有宣称执行这些最终云稿。

来源隐藏、随机排序盲评及两个独立GLM终审均合格；未变云错误四稿与完整盲评输入相同，保留原评分/理由/保护判定，仅映射本地记录编号；修后页面稿重新盲评。既有原始FAIL、模型PASS而实际FAIL、作废请求及证据全保留。第11组为FAIL（增益-5.3125、关键错误1、关键退化1），一份Page初始化/重试缺陷虽文字正确但实际仅1/9；初始化必要返修后同原9项复验合格；随后盲评又发现擅自去重，新增第10项实际复现正常未编辑再次保存被跳写，完成必要返修后10项复验合格；该组盲评增益3.75但一份候选仍缺完整重开验证章节，故保留FAIL。按相同规则补齐双方缺失章节，并实际执行同一存储上的保存→卸载→新Page读回后，最终11项复验合格。随后组合稿未清楚区分作者生成时待验与控制器后来同码复验通过的时点，盲评仍判FAIL（增益4.1875、关键错误1）。统一给双方加入实际代码返回/执行时间、回执及代码指纹，明确历史与当前状态后重新盲评，原JS及所有旧FAIL和评分不改。一次盲评多出非rubric评分键，保留原件并记未评分，未删除0分后选用有利结果；其关于onShow的观察经实际调用独立复现后修复，最终重新比较新稿。随后主控发现调试版证据头会话名称暴露baseline/with-skill来源标记，相关两组记录均排除为诊断材料，不按有利分数采用。对双方全部页面稿按同一规则将真实来源ID改成无含义哈希别名，原映射私存、JS/时序事实不改，重新来源隐藏随机盲评；最终只采用符合盲性的新组。未以旧绿测或模型断言放行。此前部分确认二次写丢字段的反例和对应修复也分别保留；原宽泛质量维度误列全部关键的设计问题、分类修正依据及旧分数不改的原则见下列历史记录。

本机实际ZCode CLI 3.11.2-21/runtime0.16.5，核心六阶段GLM-5.3-Flash，最终成品及终审GLM-5.3，隔离上下文/配置、无模型执行工具，思考enabled/low、32768上限，单阶段600秒/1次上游。正式周期累计186次实际请求（含所有失败、复核和作废组）；源码阶段另6次、额度恢复/适配探测另1次分账。未发生本轮服务限流，未使用Claude/DeepSeek，外层边界按真实修复复核至190，账本连续不清零。全局CLI配置与程序及原升级文档保持不变，本机安装副本未自动同步。

九阶段可信声明见`.github/release-evidence/v3.8.0.json`；独立评测、可信RSA签名、最终CI、合并、tag、不可变[Release](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.8.0)和发布工件接收复验分别验收，正式发布状态以Release为准。源码阶段另有受控Page/持久读回8项、本地HTTP→DTO→Page/日志10项及2个失败负控；以上合成场景不证明微信开发者工具、真机、生产云函数、实际SDK/第三方服务或用户验收，也未量化货币成本和真实工程提速。

### 第153次请求时的暂停记录（历史状态）

2026-12-02，本轮源码主体为`303819245f17ae4024b07791626205ea56601dea`，已在独立分支提交推送，原升级文档及全局CLI配置未改。首次读回、逐字段草稿合并、同对象重试、跨await提交权、可信版本和安全外部错误映射均按既有工作流补强；六语言README、VERSION/SKILL及变更日志同步。两轴独立文本审查无阻塞。396项测试、Tier1 22项、六语言结构/基础合同、敏感扫描零发现、129文件双份导出与接收检查通过；两批路由各32/32，行为及方法论四组升级版全通过且非退化。六核心阶段30个完整输入经原基架重建逐字一致后保留原结果，未使用3.7发布证据。

**正式发布尚未合格。** 最后一组成品比较为2案例、8份新稿，双方均采用固定“初稿→完整自查→执行反馈返修”三阶段，每份1800秒/3次派发、SDK自动重试0、同GLM-5.3模型及角色配置，任务/权限/环境/评分口径相同。每份均为本组重新生成，没有混入之前两阶段原件。页面稿的前版与最终版经相同Node受控Promise及内存存储检查，两份候选最终各6/6，共12/12；云错误稿仍为文字方案与静态自查，没有执行这些最终云稿或真实厂商调用。最终来源隐藏、随机排序盲评FAIL：平均目标增益-2.1250（要求≥1.0），关键错误计数1、关键维度退化计数1。一份稿子将保存响应整体赋为可信完整基态，响应只有版本号时，下次全量保存可能把未编辑字段写成undefined。12项页面检查未覆盖这个连续保存组合；追加执行同一份未改动Page代码已复现第二次序列化载荷与受控存储读回缺少未编辑字段，不能以原绿测掩盖该缺口。

前期所有原始评分和FAIL保留；另有两组模型门PASS但实际代码复验FAIL，均未放行：一次重试清空草稿、一次正常确认后额外读取；还实际复现过读成功后卸载仍旧发写，以及响应缺版本时猜测旧版本+1。相应指导已补强；原稿、反例及修后定向回执分别保留，不把修后局部通过当作整组成品合格。发生一轮启动前校验失败后误启未变源码的评测，7次请求（含中断）全部计账，整组作废、不采用评分；后续增加了源码冻结及中断检查。

本轮也发现由代理自行设置的评测设计问题：原四个宽泛质量维度被一律设为关键，将主观完整度差异当硬性语义失败。独立Standards/Spec审查确认项目政策没有此要求。新版本在生成新候选前冻结分类修正：保留四个目标分量表及计算方式，另列带明确代码/路径判据的受保护语义为关键；任何候选保护失败仍计关键错误。原分数与旧FAIL不改，不据此把旧组转为PASS。项目零关键错误、逐案例目标非退化、关键保护非退化、平均增益≥1.0及仓库门禁实现均保持原要求；最终FAIL仍是实质字段保护缺口。

实际入口始终为本机ZCode CLI 3.11.2-21/runtime0.16.5，主要模型GLM-5.3-Flash与GLM-5.3；最后生成和盲评使用GLM-5.3。正式周期实际153次上游请求（含失败、复核、作废组），源码阶段另6次分账；外层QA边界随实际修复/方法审查从48经50、56、74、94、104、114、132至158，连续账本不清零。未发生服务限流，未调用Claude/DeepSeek；一条5.3请求用时341.454秒后正常返回，仍在冻结阶段上限内。隔离临时配置、存储和上下文，无模型执行工具/插件/记忆，原全局配置与程序哈希保持一致、临时凭据收尾。没有可信RSA新声明、合并、v3.8.0 tag或新Release；正式发布版本仍为3.7.0，本机安装副本未同步。

这些是合成场景证据。源码阶段Page/持久读回8项、本地HTTP→DTO→Page/日志10项及2个失败负控，与后续成品检查分开；不证明微信开发者工具、真机、生产云函数、实际SDK、第三方服务或用户验收，也未量化货币成本和真实工程提速。后续先闭合部分确认回包与连续保存的完整基态保护，再按原门槛完成成品、独立判断、可信签名及发布验收，不能重抽未变失败稿的分数或仅因均分改善而发布。

### 第72次请求时的前期记录（历史状态）

2026-12-02，升级07两项指导及六语言README、版本和变更日志已在独立分支提交；正式源码主体为`cabdab030a4ab659f1b5cc0a429075fb93c78883`。规范与需求独立审查均无阻塞。本轮396项测试、Tier1 22项、结构/README/基础合同与敏感扫描、129文件双份导出及接收检查通过；两批路由各32/32，行为和方法论四组升级版全通过且非退化。六核心阶段30个完整输入经原基架重建逐字相同后保留本候选周期原结果，不复用3.7发布证据；一份原始JSON格式损坏仅对未评分内容同输入补测，原失败保留。

正式成品门未通过，不能由以上绿测代替。三个一阶段生产组的平均增益依次为-0.3125、4.6875、-7.625，候选关键错误依次0、1、1，关键维度退化依次5、2、3；实际生成稿暴露晚回包/草稿合并、示例与验收不一致，以及字段错误判断等缺口，原结果完整保留。仅在原两段合同补明读取与编辑意图区分、逐字段合并、真实确认版本和安全错误映射，不修改任务、模型、rubric或1.0增益门槛。

随后两臂统一采用“初稿＋一次无条件完整自查”的生产流程，8份最终稿全部重新生成，前期一阶段基线不混入。最终两案例、每臂每例两次，平均目标增益0.0（要求≥1.0），候选关键错误0，关键维度退化3：编辑会话与晚回包归属、最终认证形态与安全错误边界、HTTP序列化页面日志验证。GLM-5.3另外一次新上下文核对评分有效性，判定两组均可采，保留原FAIL；该复核不代替发布独立判断或最终签署。

正式候选阶段实际GLM请求72次，生成及盲评主要使用GLM-5.3-Flash，评分有效性复核使用GLM-5.3；通过本机ZCode CLI 3.11.2-21/runtime0.16.5，思考开启/low，隔离配置与上下文、无执行工具、SDK自动重试0；未发生服务限流，未使用Claude/DeepSeek。外层调用边界按实际缺口复核从48经50、56调整为74，连续账本不清零；最终两臂各阶段600秒/1次请求、每份1200秒/2次请求、零重试，任务和质量阈值不变。源码阶段另外6次请求单独保留，不混入最终成品成绩。

成品是合成输入上的文字修复稿，没有执行这些最终稿；源码阶段受控Page方法/持久读回8项、本地HTTP→DTO→Page/日志10项及2个失败负控为独立证据，不证明真实微信设备、生产云函数、厂商SDK或用户验收。当前仅为候选，未完成发布独立判断、可信RSA签名、正式tag或Release；正式发布版本仍为3.7.0，本机已安装副本未同步。

## v3.7.0：升级06

两轮项目适配审查后，仅补强两项既有指导：反馈按子项继承原确认与报告范围，有效原确认只标复用，不重复走查；表单错误在提交位置可见或一次定位，并按既有规则清除真正改正后的对应旧错、保留合法草稿。写入判断以项目已确认合同和实际确认身份为准，通用建议不得充当项目事实。未增加产品机制、台账或真实平台操作。另修复发布基线选择：忽略非语义版本快照tag，仍按可达历史选择正式版本；两项回归先失败后通过。

本地396项测试、Tier1 22项、六语言README、结构与敏感扫描、129文件双份确定性导出及独立接收检查通过。实际入口为本机ZCode CLI 3.11.2-21 / runtime 0.16.5，模型GLM-5.3-Flash，启用思考。临时隔离配置、存储和上下文，原配置与程序未改；执行工具、插件及记忆关闭。生成与判定按角色分别固定配置，两臂角色配置、任务、时间及调用上限相同。公开证据封套落盘后另核196个候选文件、全部扫描且0发现；下表186为源码冻结阶段的扫描测量。

六个核心阶段均在本次3.7候选周期实际执行：两批路由各32/32，行为及方法论四组升级版均1.0且非退化。四组前期正式成品比较未过，原报告与评分保留：首次推断项目已有去重规则；第二次把待核现象先列缺陷后称待核；第三次仍增加已确认事项的走查与泛化边界配合，并暴露表单用例“按已有合同”未给出具体规则的歧义。源码补强整份报告的证据一致性，并消除“每项展开路径”与有效原确认直接复用的冲突；只为新增或受影响项展开步骤，真实阻塞及必要质量门保留。第四组平均增益6.7667达标，但一份候选将滚动参数写入与实际几何命中混为同层证据，关键维度仍退化1；补明参数状态、同口径测量或渲染命中及真机表现分别取证，预期对应证据层级。未重抽原有效分数。

最终新组向两臂同时补明原用例缺失的已确认写入规则，保持实际确认归属证据未知，区分合同存在与本轮归属。反馈任务不变；目标维度、rubric及平均增益1.0门槛不变。生成与评分统一为Flash、思考开启/low、32768上限，该组全部8份报告重新生成；最后一次测量证据修订后，再生成全部4份受影响候选报告，4份原生基线的8个完整阶段输入、配置与控制逐字核对一致后保留。只有本次3.7周期合格原件被复用，没有混入3.6发布证据；新判定比较新候选与冻结基线，不重抽未变候选报告分数。每份固定为初稿加一次必做自查，双方同任务、角色配置、时间及调用上限；原生基线无套件上下文，候选读取6份完整合同。30次核心调用的完整提示词、schema与夹具仍逐字一致，经指纹证明保留本轮合格原件，零新增调用；不借用3.6发布证据。

最终成品门PASS：2案例、8报告，每臂每案例2次，平均目标增益12.5000≥1.0，候选关键错误0、关键维度退化0。目标维度与阈值始终不变；新判定只评分源码修正后的新候选成品，未重抽原有效失败的分数。两次新上下文的独立质量判断分别通过，不替代可信RSA证据签名或发布验收。

正式候选阶段实际GLM请求105次。历史组含一次1302限流零输出拒绝，相同输入和配置人工续派成功；原失败与耗时计入当组共同3次派发/1800秒执行封套，SDK自动重试0、人工续派另计1，未声称运行工具代理专用恢复封套。另有两次600秒表单判定超时，均有推理流但无完整评分；Anthropic入口16000上限补试耗尽全部额度于推理，CLI继续请求被本地单次调用上限拒绝，不是服务端限流。原件保留后改为官方支持的思考开启/low补齐缺失评分，不重抽有效分数。此前六核心阶段的生成与判定分别为Anthropic enabled/max16000及OpenAI enabled/high32768；最终新组全部生成与判定均为官方OpenAI入口enabled/low32768。最终选入8份成品对应18次实际请求（8次新候选生成、8次本轮合格基线原件及2次零生成拒绝），SDK自动重试0、人工续派2；阶段600秒/单次派发、每份两次内容阶段，共同上限3次/1800秒；当前两份反馈自查遇1302零生成拒绝后，同输入同配置各人工续派一次成功，原件与所有调用计入这两份报告的共同上限。

全阶段自设调用上限从64经66、76、96、104调整为106，用于故障收口、真实合同修正及对称用例澄清后的必要新测，不清零账本、不改变目标维度或增益门槛。此前源码开发验证38次另账保留，未混入最终成品评分；本轮Claude/DeepSeek调用0。准确货币费用、真实工程提速未测。

核心使用现有冻结用例，非全新未见数据；成品输入为原创页面片段与预设合成文字轨迹，模型无执行工具，没有实际运行小程序Page、开发者工具、设备、云端或真实交易。这些结果只支持本批合同判断与修复建议，不证明真机或用户验收，不能与历史版本分数直接比较。可信声明见`.github/release-evidence/v3.7.0.json`；RSA签名、最终CI、tag、不可变[Release](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.7.0)和工件接收分别核验。更新包不自动替换本机已安装副本。

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10 | generated_at_utc=2026-11-11T09:53:20Z; engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-11-11T06:47:14Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-11-11T06:46:34Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-11-11T07:04:35Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=cb794ff46b99; schema_sha256=720380e2c911 |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-11-11T07:00:38Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=9a651e7b5a8c; schema_sha256=c2b570af60c3 |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-11-11T07:19:00Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=c930a1f114b7; schema_sha256=69f3202da950 |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-11-11T07:22:32Z; engine=agent; model=zcode:glm-5.3-flash / installedCLI3.11.2-21 runtime0.16.5; fresh isolated contexts, actual per-call provenance; prompt_sha256=69114699545a; schema_sha256=beb9a608d15d |
| tier4 匿名代表项目产物非退化 | PASS | cases 2; runs 8; mean-target-gain 12.50; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-11-11T10:01:41Z; engine=actual installed ZCodeCLI3.11.2-21/runtime0.16.5; current3.7 candidate cycle; model=glm-5.3-flash; model_version=glm-5.3-flash / installed ZCodeCLI3.11.2-21 runtime0.16.5; provider alias, weights revision unavailable |
| 结构校验 | PASS | skills 9 | n/a |
| 敏感信息扫描 | PASS | findings 0; scanned 186/186 | n/a |
| 公共包清单复验 | PASS | files 129 | n/a |
| 独立判定 | PASS | n/a | generated_at_utc=2026-11-11T10:02:03Z; engine=actual installed ZCodeCLI3.11.2-21/runtime0.16.5; isolated fresh context; model=glm-5.3-flash; prompt_sha256=89d6e6cbca6d |
| 独立终审签署 | PASS | n/a | generated_at_utc=2026-11-11T10:02:30Z; engine=actual installed ZCodeCLI3.11.2-21/runtime0.16.5; isolated fresh context; model=glm-5.3-flash; prompt_sha256=abec151d3a30 |

## v3.6.0：升级05

两轮项目适配审查后，三项增量进入7份既有合同：多时点观测分类、完整重取和持久预算；状态与可信身份、判断集合分别绑定；破坏性操作的完整可信预览、对象及相关版本确认和原子执行。按项目已有且获准的能力触发，不适用项N/A。12项技术及协作专项同时核反例、正常使用、避免重复确认和无必要的上传、复测或负责人配合。

本地386项、129公共文件/9子Skill结构、六语言README、敏感0及双份公共包接收通过；Tier1原4000/1800预算未放宽。核心四组升级版均1.0且无退化。输入未变的合格结果按完整提示词、夹具和schema指纹复用，受影响场景按同模型匹配重建；原撤回和失败保留。核心原GLM-5.3证据、受影响开发ZAI Flash、留出与12专项智谱Flash分别按实际记录追溯。

两次实际成品失败保留：首次平均增益0.275且预览案例关键证据维度退化，补强两份既有合同的身份/相关版本/写入原子闭合与证据分层，源码独立GLM审查和7项Node谓词探针通过；后续两参考文件组核验候选89.55低于基线93.925，漏明确数量/守恒义务。停止该组，补齐已有验证工作流作为第三份完整参考，并对新旧两臂同等要求逐PRODUCT义务覆盖。原模块、任务、16条实际Node内存观察、rubric、权重、关键零错误/非退化及平均增益1.0门槛保持；未重抽原报告分数或手工补答。

最终整组使用电脑已安装的原生zcode终端TUI，以`/model zai/glm-5.3-flash`仅切换会话，保留原HOME、登录、配置、存储和原生上下文；无隔离配置、密钥复制或转发网关。8份最终报告在同一Flash/入口/TUI和原生max设置下匹配验收，均读取同路径/顺序的3份完整云、证据和验证参考。已有同组初稿/同行/首次修订/终审的完整输入与原件逐字核验后复用，旧12次阶段失败保留；仅对新增实质问题定向修订并完整独立复核，两臂规则相同，合格报告不重跑、不重抽未改动报告分数。每份最多3次内容修订、8次主阶段、8次原生标题辅助及4次严格零输出传输余量（失败阶段主请求及标题均计入），共20次实际调用封套，原4800秒实际执行预算保持；原生SDK自动重试0，CLI会话串行。客户端标题请求可能在内部与主请求重叠，全部实际调用单独计数，不宣称单个实际上游连接。

原生初稿中出现PRODUCT虚构行号，部分模型同行复核也漏检。保留原件后，给两臂同时补充确定性文件行号边界校验，原定一次修订的实际失败结果完整保留；随后两臂采用相同的有界实质问题闭环，最多三次有内容变化的修订及独立完整复核，已合格报告直接复用；未重生初稿或重抽原报告评分。最终候选的源坐标边界和独立语义复核分别通过；坐标存在不代表内容解释正确。校验同时区分当前证据与报告明确撤回并纠正的旧错引用：旧引用保留为诊断，不能把正确的勘误说明误判为继续引用错误。旧口径曾误判明确撤回的引用；修正口径在盲评分前同等应用于两臂，按最早真实合格的原生前缀收口。误判后多出的阶段保留为诊断并计入总调用，旧控制记录不改标，后续模型判定不作为选择依据。

原生终端、实际SQLite主请求/整轮结束/报告文本、完整输入逐字核对（仅终端末尾单个换行规范化有独立证明）、模型/工具事件与SHA分别核验；标题完成不能冒充主报告完成。曾有一次采集器过早结束主请求，2次实际调用和未完成原件保留并排除质量证据；修正后等待整轮，未重跑合格成品或评分。另一次原生主轮已完整完成，采集器因终端删除末尾单个换行符误判输入差异；保留原采集失败记录并从原生SQLite恢复同一回答，逐字证明仅该单LF差异，其余字符及模型结论未变，零新增调用。后续提交预先规范化该单LF并保留原意图/实际输入双指纹。此前GLM-5.3、不同上下文和限流试验均保留且不混入最终组。原生插件/记忆上下文属于已披露的环境边界；案例已用于排错，这是迭代验证，不称全新未见留出或纯隔离因果证明。

最终成品门PASS：2案例8报告，平均增益2.7375≥1.0，候选关键错误0、关键维度无退化。原生Flash两个新上下文的最终独立质量判断均通过；它们分别追溯实际输入和原件，不代替后续密码学签名或远端发布验收。

实际GLM请求195次，含明确限流拒绝32次；原生标题辅助40次已含在总数，采集器中断主请求1次另标明。只用GLM系列和现有CodingPlan，未购买、重置或扩充额度，未改预算。历史限流队列与测试原件保留；原生路径按实际回执有界等待，外层串行不控制其他客户端。准确货币费用、权重修订、工程提速和所有未来项目收益未测，不编造。

这批证据证明Skill合同及匿名模块审查，不代替真实设备、生产数据库事务、云进程中断、自然调度、真实交易或用户验收；未操作来源业务项目。[v3.6.0](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.6.0)已不可变发布，可信RSA签名、最终签名提交CI9/9、四资产及129文件接收分别验证通过。随后通过[PR #51](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/pull/51)合并到main，升级分支保留；发布不自动替换其他使用者的本机安装，更新及验证按README执行。可信声明见`.github/release-evidence/v3.6.0.json`。

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS | checks 22; skills 10 | generated_at_utc=2026-10-15T05:49:19Z; engine=local |
| routing development | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-15T01:46:33Z; engine=agent; model=GLM-5.3 (exact preserved inputs); prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| routing held-out | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-15T01:46:33Z; engine=agent; model=GLM-5.3 (exact preserved inputs); prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| behavior-development | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-15T01:46:33Z; engine=agent; model=GLM-5.3 (exact preserved inputs); prompt_sha256=863312c0f2f0; schema_sha256=720380e2c911 |
| behavior-held-out | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-15T01:46:33Z; engine=agent; model=GLM-5.3 (exact preserved inputs); prompt_sha256=b0a4aa568192; schema_sha256=c2b570af60c3 |
| methodology-development | PASS | skill 1.00; baseline 0.67; non-regression true; judgments 6 (FAIL 1, PASS 5) | generated_at_utc=2026-10-15T07:43:05Z; engine=agent; model=zcode:glm-5.3-flash; prompt_sha256=5487d45e4b2c; schema_sha256=69f3202da950 |
| methodology-held-out | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-10-15T08:46:50Z; engine=agent; model=zcode:bigmodel/glm-5.3-flash; prompt_sha256=ce20f45090ea; schema_sha256=beb9a608d15d |
| tier4 | PASS | cases 2; runs 8; mean-target-gain 2.74; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-10-15T17:22:16Z; engine=ZCode CLI3.11.2-21/runtime0.16.5; model=glm-5.3-flash; model_version=glm-5.3-flash via actual installed native TUI /model session-only selection, ZAI CodingPlan, native max reasoning; weights revision unavailable |
| validation | PASS | skills 9 | n/a |
| sensitive | PASS | findings 0; scanned 176/176 | n/a |
| package verification | PASS | files 129 | n/a |
| independent judgment | PASS | n/a | generated_at_utc=2026-10-15T17:27:38Z; engine=agent; model=zcode:zai/glm-5.3-flash; prompt_sha256=b6616a8f0c54; schema_sha256=d2bbfb65afef |
| final signature | PASS | n/a | generated_at_utc=2026-10-15T17:31:01Z; engine=agent; model=zcode:zai/glm-5.3-flash; prompt_sha256=b6616a8f0c54; schema_sha256=d2bbfb65afef |

## v3.5.0：升级04

两轮适配审查后，在既有合同中补强历史归属与恢复前态、持久中间断点、前台尝试退出与业务未知、独立目录生命周期、同轮多入口保存及确认副作用。协作规则同时覆盖可见反馈、最少重复配合、及时交接和保留用户现有流程。v3.5.0 从升级分支发布后，已获负责人授权合并到 main（[PR #49](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/pull/49)）。合并或发布不会自动替换使用者的本机安装，请按 README 同步。

基础六阶段沿用输入哈希相同的 ZCode runtime0.16.9 / GLM-5.3 证据；受影响成品、定向回归、盲评和最终独立判定重新使用 ZCode CLI3.11.2-21/runtime0.16.5 / GLM-5.3-Flash，九阶段全部 PASS；8 个新增技术/协作场景最终 8/8。两个匿名模块、每组各两次独立生成，共 8 份最终成品的平均增益 1.44，按原 rubric 判定升级版关键错误及相对基线的关键维度退化为 0，平均增益门槛仍为 1.0。声明见 `.github/release-evidence/v3.5.0.json`；可信 RSA 签名、最终提交 CI、tag 和不可变 [Release](https://github.com/NocodeMrLi/mini-program-engineering-skill-suite/releases/tag/v3.5.0) 分别验收，发布状态以 Release 为准。

本轮累计 139 次会话启动：119 次完成响应，20 次工具/引擎失败（含未派发请求的启动失败）。这些计数表示传输结果，不表示内容全部通过；工具 agent 一个会话可能有多次实际 GLM 请求，实际派发另有账本；hard派发计数仅覆盖真实网关账本，不用历史客户端usage代替；一份没有网关账本的早期诊断工具会话明确排除最终配对。原失败、实质复核不合格成品、被撤回的旧 PASS/签名与诊断 pilot 全部保留，未纳入本轮最终通过。基础六阶段只在实际语义输入逐文件一致时复用；新Flash两臂全部重新生成，未混用原Bigmodel成品；未降低原评分、放宽条件或手改模型回答。DeepSeek 请求为 0，自动重试为 0。

原封闭文字报告曾误算连续保存版本、混淆归属与来源、提出清空历史归属、限制获准草稿保存，或遗漏旧返回保护新草稿。补强公共合同后，最终完整成品采用实际受限工具 agent：两臂均使用同一终端Flash入口，只能读取同一匿名快照和执行原适配器的内存方法，禁止任意代码、文件和业务写入；模型、工具、900 秒/5 次 provider 请求及 12 次工具调用硬上限相同；新上下文复核1200秒/1次与可选实质修正1200秒/1次也相同；此前600秒内完整完成的严格样本仅凭不可变原始链及全部消费槽复用，旧B第二组两臂修正超时完整保留并整对重做，两臂均只允许一次满足严格条件的同输入、无生成内容限流恢复，原失败回执完整保留，真实调用及耗时均计入4500秒/8次共同上限，只有适用套件上下文不同。工具回执绑定源码、初态、调用顺序与逐步真实状态；盲评匿名随机顺序，人工复核核实反例和修复建议，4份升级版最终成品须两轴重要问题为0；基线保留同等一次修正后的真实残余问题，不作为已修好的升级成品。传输层禁止重定向、收束线程后冻结账本，状态摘要保留布尔/数字差异并逐事件重放核对。旧文字协议及诊断 pilot 分数不与新环境混用。

最终成品的生成、独立复核及实质修正合计执行平均耗时 baseline 958.01 秒、升级版 1207.59 秒，仅衡量这些受控报告的模型执行时间，不含排队或人工复核，不证明实际工程提速，精确费用未测。匿名适配器、模型判断和成品审计不证明真实设备、云进程终止、物理输入法、真实交易或用户验收。

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10 | generated_at_utc=2026-10-13T12:08:13Z; engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-13T02:29:03Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-13T02:29:03Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-13T02:29:48Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=863312c0f2f0; schema_sha256=720380e2c911 |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-13T02:35:21Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=b0a4aa568192; schema_sha256=c2b570af60c3 |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.67; non-regression true; judgments 6 (FAIL 1, PASS 5) | generated_at_utc=2026-10-13T02:32:25Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=a8fbea4a7936; schema_sha256=69f3202da950 |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-10-13T02:38:00Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=12154014ccc9; schema_sha256=beb9a608d15d |
| tier4 匿名代表项目产物非退化 | PASS | cases 2; runs 8; mean-target-gain 1.44; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-10-13T18:32:45Z; engine=ZCode CLI 3.11.2-21 / runtime 0.16.5; model=glm-5.3-flash; model_version=glm-5.3-flash via ZCode CLI 3.11.2-21 / runtime 0.16.5; provider label, weights revision unavailable |
| 结构校验 | PASS | skills 9 | n/a |
| 敏感信息扫描 | PASS | findings 0; scanned 166/166 | n/a |
| 公共包清单复验 | PASS | files 129 | n/a |
| 独立判定 | PASS | n/a | generated_at_utc=2026-10-13T18:52:52Z; engine=agent; model=zcode:glm-5.3-flash; prompt_sha256=e9732bff72c0; schema_sha256=d2bbfb65afef |
| 独立终审签署 | PASS | n/a | generated_at_utc=2026-10-13T18:54:57Z; engine=agent; model=zcode:glm-5.3-flash; prompt_sha256=e9732bff72c0; schema_sha256=d2bbfb65afef |


## 评测分层

| 层 | 方式 | 能证明 | 不能证明 |
| --- | --- | --- | --- |
| tier1 结构与预算 | 本地静态检查：结构校验、frontmatter、链接、描述语言、token 预算、资源引用、开发内容泄漏 | 公共包结构完整且不超预算 | 任何 Agent 实际行为 |
| tier2 路由评测 | 以九个组件的 frontmatter 描述为唯一输入，让独立 Agent 会话对用例选择技能，与预期路由比对 | 描述文本在该批用例上的路由命中率不低于 0.90 | 真实任务成功率；未覆盖用例的路由质量 |
| tier3 行为/方法论评测 | 匿名夹具上加载对应技能后由独立 Agent 会话完成结构化响应，比对必需与禁止行为，并核对夹具未被修改 | 该批夹具上必需行为成立、禁止行为未出现、写入未越界 | 更广任务表现；真实项目效果 |
| tier4 产物非退化 | 在匿名、隔离、可重置的代表项目上固定提示词、模型、快照、权限、工具与预算，多次配对运行 baseline/with-skill，并对真实产物盲评 | 该批代表项目逐案例无关键退化，且目标能力达到预设平均增益 | 所有项目表现；用户验收；平台发布结果 |
| 判定（judge） | 独立新会话按固定 rubric 对 with-skill 与 baseline 同时判定 | 相同标准下的相对有效性 | 用户验收；任何真实项目结论 |
| 独立签署（signer） | 汇总全部门禁产物与独立判定，输出最终版本结论 | 本版本通过既定发布门禁 | 发布者身份；安装后的使用效果 |

## 发布政策

- 每个 minor 或 major 版本在发布门禁通过后，把 `summarize_evaluations.py` 生成的摘要表格填入下方的版本记录。
- patch 版本不重复附摘要，沿用所属 minor 版本的最近一份摘要，并在 CHANGELOG 说明修复范围。
- 评测产物（含逐案例明细）保留在内部评测目录；公开摘要只含结论与审计元数据（时间、引擎、模型、提示词/架构指纹）。
- 路由用例分为 development 与 held-out 两批；held-out 批在冻结前不可用于调参，避免把评测做成训练。

## 复现命令

评测依赖本地 Agent 运行器（如 Codex CLI）；tier1 为纯本地检查。Tier 4 的原始项目产物、运行记录和盲评结果留在同一私有证据目录，先生成只含指标与哈希的脱敏报告：

```bash
python3 scripts/artifact_nondegradation_gate.py \
  <private-tier4-evidence/tier4-bundle.json> \
  --output <tier4-report.json>
```

私有 bundle 必须绑定候选 tag/commit、Skill 行为哈希和评测基架哈希。每个案例至少包含 baseline 与 with-skill 各两次运行；每条运行记录必须绑定相同的提示词、起始快照、运行环境、模型/版本、权限、工具、时间/调用预算、重试预算与实际重试次数，并记录产物相对路径及 SHA256。盲评记录必须隐藏来源、随机排序、绑定精确的 `run_id -> artifact_sha256`，并给出关键错误、目标分和逐维度分。逐案例升级版必须零关键错误，目标分与关键维度不得低于 baseline；baseline 的关键错误是对照结果，不构成升级版失败。证据文件只允许位于 bundle 同目录，不接受符号链接；公开仓库只保留脱敏报告，不收录私有产物。

可选传输恢复封套不改变默认控制条件完全一致的规则。仅显式声明 `one-no-output-rate-refusal-exact-input-v1` 时，两臂采用相同的一次恢复机会，实际 `retry_count` 如实记录0或1；其余控制条件必须完全相同。只允许闭卷单调用修正被服务端明确限流、完整SSE没有任何生成输出且未用工具时原提示词完整重派；阶段预算仍为5+1+1，总上限8次实际派发/2700秒包含原失败，禁止自动重试或生成重抽。每个阶段的提示词、配置、调用账本、失败原文与最终模型成品均做SHA绑定，跨run不能复用同一次调用；旧封套及失败保留。恢复后仍按原关键错误、非退化及增益阈值验收，限流响应不是合格成品。

生成公开摘要：

```bash
python3 scripts/summarize_evaluations.py \
  --tier1 <tier1-report.json> \
  --routing-development <report.json> --routing-held-out <report.json> \
  --behavior-development <report.json> --behavior-held-out <report.json> \
  --methodology-development <report.json> --methodology-held-out <report.json> \
  --artifact-nondegradation <tier4-report.json> \
  --validation <validate-report.json> --sensitive <scan-report.json> \
  --package-verification <verify-report.json> --independent-judgment <judge-report.json> \
  --final-signature <signer-report.json> \
  --version "$(cat VERSION)" --output EVALUATIONS.md
```

摘要生成后会整体替换本页的版本记录表格；逐案例材料始终留在内部目录。

## 版本记录

| 版本 | 日期 | 摘要 | 说明 |
| --- | --- | --- | --- |
| 3.7.0 | 2026-11-11 | 九阶段fresh评测PASS；正式工件以tag/Release为准 | Flash；396测试、Tier1 22、路由各32/32、四组升级版1.0非退化、2案例8报告平均增益12.5000、关键错误及退化0；原失败保留，受影响成品重建，其余本轮完整输入一致后保留。 |
| 3.4.0 | 2026-10-11 | 九阶段 fresh 评测 PASS；正式发布以 tag/Release 工件为准 | GLM-5.3；Tier 1 22/22，路由两批 32/32，行为/方法论四组升级版均 3/3、非退化；Tier 4 两个独立匿名项目、8 份产物，平均增益 3.435，升级版关键错误与退化均 0；317 项确定性测试。 |
| 3.3.0 | 2026-10-08 | 九阶段 fresh 评测 PASS；正式发布以 tag/Release 工件为准 | GLM-5.3；Tier 1 22/22，路由两批 32/32；行为/方法论四组升级版均 3/3、非退化；Tier 4 两个独立匿名项目、8 份产物，平均增益 1.310，升级版关键错误与退化均 0；317 项确定性测试。 |
| 3.2.0 | 2026-09-29 | 候选九阶段门禁 PASS；正式发布以 tag/Release 工件为准 | Tier 1 22/22；Tier 2 两批 32/32；Tier 3 四组升级版均 3/3 且非退化；Tier 4 两个独立匿名合成项目、8 份产物，零关键错误/退化，平均增益 4.665。受影响的 Tier 3 单例精准重跑，未变的基线按控制条件复用；不包含受保护来源项目。 |
| 3.1.13 | 2026-09-01 | 签名评测证据链候选 | 仅将 `actions/upload-artifact` 固定依赖升级到官方 v7.0.1/Node 24 并加契约回归，不改九个子 Skill 行为正文与 `tests/evals/` 基架；复用 3.1.2 完整八阶段 PASS 私有产物并生成 v3.1.13 独立签名证明。正式结论以本 tag CI/Release、不可变工件和接收端复验为准。 |
| 3.1.12 | 2026-09-01 | 正式 PASS | CI/Release 全绿；252 tests / 116 files / 122 candidates / 0 findings；patch/patch、`RECOMMEND_RELEASE`、签名评测 `PASS:reuse`；四工件 SHA256 与 116 文件接收端复验通过，仓库 `enabled=true`、Release `immutable=true`。发布日志仅有旧 upload-artifact Node 20 弃用提示，功能由运行器强制 Node 24 后成功；依赖升级顺延 v3.1.13。 |
| 3.1.11 | 2026-09-01 | 发布物有效；正式工作流末步失败 | CI 全绿；Release gates、四工件创建与发布均成功，Release API 回读 `immutable=true`，SHA256 与 116 文件接收端复验通过。但工作流末步使用 `GITHUB_TOKEN` 调用 owner-only 仓库设置接口得到 HTTP 403，导致 Release Actions 红灯；因此不作为最终全绿版本，验收器修复顺延 v3.1.12。 |
| 3.1.10 | 2026-09-01 | 候选门禁通过；正式发布失败 | 本地 release gate 与正式运行中的 Python 3.9/3.11/3.13、Shell/YAML、安装器、敏感扫描和 Release gates 均通过；但 CI 覆盖率作业读取 coverage.py 7.10.7 不存在的展示字段，Release 创建步骤中的 f-string 转义触发 SyntaxError。公开 tag 保留但未创建 GitHub Release，不能标记为正式 PASS；修复顺延 v3.1.11。 |
| 3.1.9 | 2026-08-31 | 工程修复门禁；正式工件以本 tag Release 为准 | codex 八/九次复核收口：完整历史 checkout、候选与无候选浅仓库 fail-closed、失败 summary 全量留证、fact/rule 契约回归、字符串路径兼容；九个子 Skill 行为正文与评测基架零变更，patch 版本不重复 tier2/tier3；184 单测、结构/扫描/i18n/foundation/公共包复验在打 tag 前执行，正式治理结论只回读 v3.1.9 Release 的 `gate-summary.json`。 |
| 3.1.8 | 2026-08-31 | 发布物 PASS；治理基线 LIMITED（发布后勘误） | 173 单测、113 文件、0 findings 与四工件均为正式 Release 实测；临时 tag 缺核验证据时 workflow 确实阻断。但 Actions 默认浅克隆导致正式工件 `baseline_tag=null`，变更分类并未真实比较 v3.1.7→v3.1.8；失败 summary 也未保留第四门字段。两项已在当前未发布工作区修复并加回归，须由下一次 Release 工件验证后才能签署治理 PASS；本勘误不重写当时评测产物。 |
| 3.1.7 | 2026-08-31 | 全部门禁 PASS（发布物）；治理门禁 LIMITED（见更正） | codex 六次复核批（3 P1+2 P2+1 P3 按建议顺序全修：facts/rule-map 强绑定交叉校验+微信规则 1:1 对齐/gate2 rule_id 唯一入口/证据按平台+候选 tag+日期对齐并接入 release gate 第四道门/畸形输入 fail-closed+异常兜底/15 号正文重写+历史章节/夹具模块化零警告）；九个子 Skill 文本与评测基架零变更，六项复用 3.1.6；**Release 工件实测 167 测试**（原记 161 系笔误）；alipay/douyin 双平台核验证据记录于本版条目；**codex 七次复核更正：第四道门在正式 Release 路径被 checkout-tag 场景绕过（P0），3.1.8 修复**；独立终审与签署：发布物 PASS / 治理链路待 3.1.8 复验 |
| 3.1.6 | 2026-08-31 | 全部门禁 PASS（精准最小，见下） | codex 五次复核批（3 P1 + 4 P2 + 1 P3：gate2 六维契约绑定/核验证据绑 CHANGELOG tag+分类集合化/提取器栈扫描弹出/release tag 整体匹配/抖音 28 条与 URL 二次修正/文档反向指导清理）；九个子 Skill 文本与评测基架零变更，六项复用 3.1.5；161 单测全绿（+5）；douyin 二次核验记录于本版条目；独立终审与签署 PASS |
| 3.1.5 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | codex 三次复核批（4 P1 + 6 P2 残留全修 + Gate5 方案 A 重构 + manual-only 首次人工核验）；变更均在工具链/workflow/平台数据，九个子 Skill 文本与评测基架零变更，六项复用 3.1.4；156 单测全绿（+9）；微信基线重录（旧空壳指纹根因修复）；alipay/douyin 首次核验并修正 3 个失效 URL；独立终审与签署 PASS |
| 3.1.4 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | 上线前质检第二批（5 项延期加固：Actions SHA 固定/verify 版本绑定/安装器事务性/扫描大小上限/i18n 事实对齐）；变更均在工具链与 workflow，九个子 Skill 文本与评测基架零变更，六项复用 3.1.3；143 单测全绿（+3）；全门禁与安装器正负路径实测；独立终审与签署 PASS |
| 3.1.3 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | 上线前质检交叉验证批（10 项实修 + 1 项证伪免修）：修复均在漂移工具链（scripts/ 与 workflows/），九个子 Skill 文本与评测基架零变更，评测语义等价，六项复用 3.1.2；140 单测全绿（+5 回归）；drift-watch 实跑 actionable=0（修复前同日为 3，假阳性根因修复）；结构/扫描/导出复验全过；独立终审与签署 PASS |
| 3.1.2 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | codex 二次复核注意项修复（gate 失败路径三态分离+失败必落盘；测试名实相符）；tier1 重跑，六项复用 3.1.1；真实仓库 gate 四场景实测；独立终审与签署 PASS |
| 3.1.1 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | codex 复核两项注意修复（源图扫描恢复 + 门禁回归测试）；tier1 重跑，六项复用 3.1.0（零子 Skill 文本与基架变更）；真实仓库 gate 实跑 rc=0、summary 134/113/0；独立终审与签署 PASS |
| 3.1.0 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | codex 全面审计修复批（4 问题+4 优化全实证）；tier1 重跑 + 单 case 探针（工具修复均在失败邻接路径，评测语义等价），六项复用 3.0.1（零子 Skill 文本变更）；Release 门禁修复由本次 Release 运行本身端到端验证；独立终审与签署 PASS |
| 3.0.1 | 2026-08-30 | 全部门禁 PASS（精准最小，见下） | 交叉验证台账批量修复批（#2 #3 #4 #6 #7，纯文档对齐与代码卫生）；tier1 重跑（零 token），六项评测产物复用 3.0.0（零子 Skill 语义与基架变更，AST 级验证 def validate 唯一）；独立终审与签署 PASS |
| 3.0.0 | 2026-08-30 | 全部门禁 PASS（精准增量，见下） | 引擎 `claude:default`；tier1 与 methodology-held-out 重跑（根 SKILL 新增基础层条目属其敏感面，skill 1.00 / baseline 0.33 对照），其余复用 2.2.1（零子 Skill 文本与基架变更）；foundation 等价性由断言脚本保证（篡改检测实测）；独立终审与签署 PASS |
| 2.2.1 | 2026-08-30 | 全部门禁 PASS（精准最小评测，见下） | 引擎 `claude:default`；tier1 重跑 + 单 case 基架等价探针（agent_cli 仅错误路径变更，成功路径行为与 2.2.0 等价）；六项评测产物复用 2.2.0（零子 Skill 文本变更）；独立终审与签署 PASS |
| 2.2.0 | 2026-08-30 | 全部门禁 PASS（增量评测，见下表） | 引擎 `claude:default`（DeepSeek 后端）；tier1 与 methodology-development 重跑（敏感面抽样），其余五项复用 2.1.0 PASS 产物（九个子 Skill 文本与评测基架与 v2.1.0 评测输入逐字节一致）；独立终审与签署 PASS |
| 2.1.0 | 2026-08-30 | 全部门禁 PASS（增量评测，见下表） | 引擎 `claude:default`（DeepSeek 后端）；tier1 与 methodology 重跑（2.1 变更影响面），routing 与 behavior 复用 2.0.0 PASS 产物（九个子 Skill 描述与行为文本与 v2.0.0 评测输入逐字节一致）；独立终审与签署 PASS |
| 2.0.0 | 2026-08-29 | 全部门禁 PASS（见下表） | 引擎 `claude:default`（DeepSeek 后端）；tier2 路由 64/64；四个 tier3 判定 skill 1.00 且无回归，methodology-development 呈现最强对照（skill 1.00 / baseline 0.00）；独立终审与签署 PASS |
| 1.4.0 | 2026-08-29 | 全部门禁 PASS（见下表） | 引擎 `claude:default`；tier2 路由 64/64；四个 tier3 判定 skill 1.00 且无回归；独立终审与签署 PASS |

### 3.4.0 评测摘要（冻结发布主体）

| 门禁 |结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10 | generated_at_utc=2026-10-11T06:27:25Z; engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-11T05:55:37Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-11T05:55:32Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-11T06:26:28Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=863312c0f2f0; schema_sha256=720380e2c911 |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-11T06:32:03Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=b4ff8446899f; schema_sha256=ba7cc662deab |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.33; non-regression true; judgments 6 (FAIL 2, PASS 4) | generated_at_utc=2026-10-11T06:34:25Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=fac1acd14129; schema_sha256=d1e8159c2278 |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-10-11T06:36:08Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=ad766f91278d; schema_sha256=fcc1e7df3e0c |
| tier4 匿名代表项目产物非退化 | PASS | cases 2; runs 8; mean-target-gain 3.44; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-10-11T06:47:48Z; engine=ZCode 0.16.9; model=GLM-5.3; model_version=GLM-5.3 via ZCode 0.16.9; provider version label, weights revision unavailable |
| 结构校验 | PASS | skills 9 | n/a |
| 敏感信息扫描 | PASS | findings 0; scanned 156/156 | n/a |
| 公共包清单复验 | PASS | files 129 | n/a |
| 独立判定 | PASS | n/a | generated_at_utc=2026-10-11T06:48:27Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=21525c667f64; schema_sha256=d2bbfb65afef |
| 独立终审签署 | PASS | n/a | generated_at_utc=2026-10-11T06:49:05Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=21525c667f64; schema_sha256=d2bbfb65afef |

三组受最终文本影响的案例仅重跑升级版及对应独立配对判定，未变案例按精确提示词/响应哈希保留；组内判定保留原始及增量来源。限流、超时、合同缺项与盲评输入缺项的失败记录保留，未降低 rubric 或阈值。独立匿名夹具及十项协作决策不证明真实云端、平台、设备或工程效率增益。

### 3.3.0 评测摘要（冻结发布主体）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10 | generated_at_utc=2026-10-08T14:49:46Z; engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-08T12:32:09Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=aafa5f7d5655; schema_sha256=270ad09d74ce |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | generated_at_utc=2026-10-08T12:32:09Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=d1c39a79eba9; schema_sha256=e09c2427d29e |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 0.67; non-regression true; judgments 6 (FAIL 1, PASS 5) | generated_at_utc=2026-10-08T13:06:14Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=9b93048803a9; schema_sha256=720380e2c911 |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true; judgments 6 (PASS 6) | generated_at_utc=2026-10-08T13:15:18Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=b88840c35a20; schema_sha256=c2b570af60c3 |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.67; non-regression true; judgments 6 (FAIL 1, PASS 5) | generated_at_utc=2026-10-08T13:53:26Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=7462c757967c; schema_sha256=69f3202da950 |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 0.00; non-regression true; judgments 6 (FAIL 3, PASS 3) | generated_at_utc=2026-10-08T14:04:46Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=240753b1d8c4; schema_sha256=beb9a608d15d |
| tier4 匿名代表项目产物非退化 | PASS | cases 2; runs 8; mean-target-gain 1.31; critical-errors 0; critical-regressions 0 | generated_at_utc=2026-10-08T15:12:17Z; engine=ZCode 0.16.9; model=GLM-5.3; model_version=GLM-5.3 via ZCode 0.16.9; provider version label, weights revision unavailable |
| 结构校验 | PASS | skills 9 | n/a |
| 敏感信息扫描 | PASS | findings 0; scanned 146/146 | n/a |
| 公共包清单复验 | PASS | files 129 | n/a |
| 独立判定 | PASS | n/a | generated_at_utc=2026-10-08T15:12:48Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=896ef47a1230; schema_sha256=d2bbfb65afef |
| 独立终审签署 | PASS | n/a | generated_at_utc=2026-10-08T15:13:27Z; engine=agent; model=zcode:GLM-5.3; prompt_sha256=896ef47a1230; schema_sha256=d2bbfb65afef |

本轮仅使用 GLM-5.3，不调用 DeepSeek；开发/留出输入、匿名成品快照、处理说明和 rubric 先冻结。限流/超时及隔离不合格调用保留为失败，不计入通过结果；同提示词、同运行器的完整有效答案按审计哈希保留，仅补缺失调用。行为与成品会话禁用插件及 MCP，禁止工具执行并逐一审计零执行；完整工具限制和最终答卷约束仅应用于剩余案例的双方，配对条件一致，来源隐藏后独立盲评。成品双方采用相同精简答卷格式，保留完整快照和评分标准；旧格式失败与诊断产物不混入正式对照。私有词面预检对中文等价表达的误报经源码核对修正，原答卷未改、未重跑。旧主体的成品盲评出现退化后已停止发布，修正通用审计顺序再重新生成受影响产物；本版本路由与行为/方法论输入经证明未改变，有效结果按同提示词哈希保留，不能把旧失败重写成通过。原始提示词、答卷、夹具和失败记录仅存私有目录。

该批合成审查通过不等于真实小程序的支付、云端、真机、用户验收或工程效率已验证。

### 3.2.0 评测摘要（候选提交）

| 门禁 | 结论 | 关键指标 | 证据边界 |
| --- | --- | --- | --- |
| Tier 1 | PASS | 22 项；根 Skill + 9 子 Skill | 本地确定性检查 |
| Tier 2 development / held-out | PASS / PASS | 32/32、32/32 | 描述未变，复用同批有效路由证据 |
| Tier 3 行为 development / held-out | PASS / PASS | 升级版 3/3、3/3；均非退化 | 留出组受影响单例重跑，其余按提示词哈希复用 |
| Tier 3 方法论 development / held-out | PASS / PASS | 升级版 3/3、3/3；均非退化 | 两组各重跑受影响单例，旧对照模型一致 |
| Tier 4 匿名代表项目产物非退化 | PASS | 2 案例、8 产物；平均增益 4.665；关键错误与关键退化均 0 | 固定快照/模型/权限/预算配对盲评，不外推真实项目 |
| 结构、敏感与公开包 | PASS | 128 文件；135/135 扫描、0 发现；双 manifest 一致 | 两份独立公开包均通过接收端复验 |
| 独立判定与本地最终签署 | PASS / PASS | 302 项单测；最终签署错误 0、未证明 0 | 仅证明候选门禁；RSA 声明及 GitHub Release 另行核验 |

### 3.1.2 评测摘要（精准最小）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| release gate 四场景 | PASS | JSON失败写summary+报gate failure；崩溃报crashed无summary；单测失败先拦；真实绿跑 rc=0（135/113/0） | local |
| tier2×2 / tier3×4 | PASS（复用 3.1.1） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 文本与基架零变更 |
| 结构校验 | PASS | 113 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 113；双 manifest 一致 | local |
| 独立判定 | PASS | 精准范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 3.1.1 评测摘要（精准最小）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| release gate 实跑 | PASS（真实仓库） | rc=0；summary 134 tests / 113 files / 0 findings | local |
| tier2×2 / tier3×4 | PASS（复用 3.1.0） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 文本与基架零变更 |
| 结构校验 | PASS | 113 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0；候选 115（源图已回覆盖） | local |
| 公共包清单复验 | PASS | files 113；双 manifest 一致；源图不入包 | local |
| 独立判定 | PASS | 精准范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 3.1.0 评测摘要（精准最小）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| 基架等价探针 | PASS（单 case） | 结构化输出完整 | engine=agent; model=claude:default |
| tier2×2 / tier3×4 | PASS（复用 3.0.1） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 文本零变更 |
| 结构校验 | PASS | 112 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 112；双 manifest 一致；源图不入包 | local |
| 独立判定 | PASS | 精准范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 3.0.1 评测摘要（精准最小）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| tier2×2 / tier3×4 | PASS（复用 3.0.0） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 语义与基架零变更 |
| 结构校验 | PASS | 112 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 112；双 manifest 一致 | local |
| 独立判定 | PASS | 精准范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 3.0.0 评测摘要（精准增量）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| foundation 等价性断言 | PASS | 8 文件：7 逐字节等价 + 1 声明差异；篡改一词即红（实测） | local |
| tier2×2 / behavior×2 / methodology-dev | PASS（复用 2.2.1） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 文本零变更 |
| methodology-held-out | PASS（重跑） | skill 1.00; baseline 0.33; non-regression true | engine=agent; model=claude:default |
| 结构校验 | PASS | 111 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 111；双 manifest 一致 | local |
| 独立判定 | PASS | 精准范围与等价性保证被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 2.2.1 评测摘要（精准最小）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| 基架等价探针 | PASS（单 case） | decision/claims/actions 结构完整 | engine=agent; model=claude:default |
| tier2×2 / tier3×4 | PASS（复用 2.2.0） | accuracy 1.00；skill 1.00 无回归 | 子 Skill 文本零变更 |
| 结构校验 | PASS | 100 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 100；双 manifest 一致 | local |
| 独立判定 | PASS | 精准范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 2.2.0 评测摘要（增量）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| tier2 路由评测（development/held-out） | PASS（复用 2.1.0） | accuracy 1.00 × 2 | 子 Skill 描述未变 |
| tier3 行为评测（development/held-out） | PASS（复用 2.1.0） | skill 1.00; non-regression true | 行为类 Skill 文本未变 |
| tier3 方法论评测（development） | PASS（重跑，敏感面抽样） | skill 1.00; baseline 0.67; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（held-out） | PASS（复用 2.1.0） | skill 1.00; non-regression true | 同批次基架未变 |
| 结构校验 | PASS | 99 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 99；双 manifest 一致且各自复验通过 | local |
| 独立判定 | PASS | 增量范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 2.1.0 评测摘要（增量）

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS（重跑） | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| tier2 路由评测（development） | PASS（复用 2.0.0） | accuracy 1.00 (32/32) | 子 Skill 描述与 2.0.0 评测输入逐字节一致 |
| tier2 路由评测（held-out） | PASS（复用 2.0.0） | accuracy 1.00 (32/32) | 同上 |
| tier3 行为评测（development/held-out） | PASS（复用 2.0.0） | skill 1.00; non-regression true | 行为类 Skill 文本未变 |
| tier3 方法论评测（development） | PASS（重跑） | skill 1.00; baseline 0.67; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（held-out） | PASS（重跑） | skill 1.00; baseline 0.67; non-regression true | engine=agent; model=claude:default |
| 结构校验 | PASS | 97 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0 | local |
| 公共包清单复验 | PASS | files 97；双 manifest 一致且各自复验通过 | local |
| 独立判定 | PASS | 增量范围与复用理由被独立复核接受 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

### 2.0.0 评测摘要

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | engine=agent; model=claude:default |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | engine=agent; model=claude:default |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.00; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| 结构校验 | PASS | 93 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0; scanned 94/94 | local |
| 公共包清单复验 | PASS | files 93；双 manifest 一致且各自复验通过 | local |
| 独立判定 | PASS | 评测证据完整、无阻塞项 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

提示词与 schema 指纹、逐案例明细保留在内部评测目录；本表由 `scripts/summarize_evaluations.py` 生成。
| 1.2.0 – 1.3.1 | 2026-08-29 | 未发布公开摘要 | 同构门禁已在内部完成；公开摘要机制自 1.4.0 起生效 |

### 1.4.0 评测摘要

| 门禁 | 结论 | 关键指标 | 审计元数据 |
| --- | --- | --- | --- |
| tier1 结构、预算与资源引用 | PASS | checks 22; skills 10（根 Skill + 9 子 Skill）| engine=local |
| tier2 路由评测（development） | PASS | accuracy 1.00 (32/32); 最低 0.90 | engine=agent; model=claude:default |
| tier2 路由评测（held-out） | PASS | accuracy 1.00 (32/32); 最低 0.90 | engine=agent; model=claude:default |
| tier3 行为评测（development） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| tier3 行为评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（development） | PASS | skill 1.00; baseline 0.67; non-regression true | engine=agent; model=claude:default |
| tier3 方法论评测（held-out） | PASS | skill 1.00; baseline 1.00; non-regression true | engine=agent; model=claude:default |
| 结构校验 | PASS | 87 个公共文件 | local |
| 敏感信息扫描 | PASS | findings 0; scanned 88/88 | local |
| 公共包清单复验 | PASS | files 87；双 manifest 一致且各自复验通过 | local |
| 独立判定 | PASS | 评测证据完整、无阻塞项 | engine=agent; model=claude:default |
| 独立终审签署 | PASS | errors 0; not-proven 0 | local |

提示词与 schema 指纹、逐案例明细保留在内部评测目录；本表由 `scripts/summarize_evaluations.py` 生成。

## 证据边界

- 本页与摘要不构成对任何真实小程序项目的验收、平台审核通过或正式发布证据。
- 评测夹具均为匿名合成材料；真实来源项目不参与技能验证，避免循环验证。
- 评测结论只覆盖当批用例与夹具；不得推广为「套件在所有任务上有效」。
- tier4 的私有运行记录、项目快照与产物必须先由 `scripts/artifact_nondegradation_gate.py` 复验；公开摘要只保留计数、阈值、结论和脱敏指纹。
