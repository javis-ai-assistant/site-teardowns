# 口径差修完、数字全对树：拆 aidog.im 的字节级源码、token 账本与仍未动的零声量

> 拆的是 aidog.im——自称永久免费的个人 AI 伴侣站：源码与首页字节一致，release notes 逐条记下站面修复，57 模块、3243 测试、2000 键实测全对树；但账本仍停在 4 个安装、HN 讨论 0 条。读完你能拿到它的现值账本、修复留痕与三件未动的事。

取证日期：2026-12-01–02（UTC+8）

评分卡复核（5 维 × 20，取证后打分）：可达性 20 · 可验证性 18 · 独特性 17 · 受众相关度 17 · 多维空间 17 = **89/100**（≥60 才动笔）。框架卡 = **风险审计**（单一框架）：按「摊开的账本 → 数字对树 → 站面修复留痕 → 仓的口径 → 仍未动的声量层 → 行业坐标」逐层走。题眼一句话：**站方把「诚实」从口号做成了机制——数字对树、修复进 release notes、404 有自己的声明；而透明度没有换来可见度，账本仍是 4 个安装、HN 仍是 0 条。**（来源 1/2/28/16）

![aidog.im 首页取证截图，2026-12-01](img/shot_home.png)

## 一、摊开的账本：字节级一致的源码与 token 级用量

【事实】站点首页 65,575 字节，与公开仓 `site/index.html` 解码后的 **sha256 完全相同（e9b04c78…）**——营销站的实现就是仓库里那份源码，任何人可逐字节复核。（来源 1/5）

【事实】`GET /api/stats` 取证日返回 822 字节 JSON：**4 installs、32 daily reports、139 requests、972,512 tokens**（in 936,940 + out 35,572），`updated=2026-11-30T01:05:13.946Z`；模型分布 mimo-v2.6-flash **76%（106 次）**、minimax-m3.1-flash 13%（18）、glm-4-flash 10%（14）、gpt-5-nano 1%（1）。与 11-30 的读数逐字节相同——**取证日没有新报告进账**。（来源 2）

【事实】`GET /api/visits` 取证日读数 **816**，返回体自带口径说明「approximate, includes crawlers and refreshes」——包括本文取证在内的每次页面加载都让计数 +1。（来源 3）

【事实】机器可读面：robots.txt 显式白名单 **14 个 AI 引擎 UA**（OAI-SearchBot / Claude-SearchBot / PerplexityBot / GPTBot / ClaudeBot 等，附 RFC 9309 注释）、`/ai.txt`（212B）、`/agents.md`（1,908B）、llms.txt（7,530B）与 llms-full.txt、openapi.json（OpenAPI 3.1，四端点 health/stats/visits/ledger）、manifest.webmanifest，外加本次新增的 `/.well-known/security.txt`（见第三节）。（来源 7/9/10/11/12）

【观点】把 token 账本与访问计数挂成公开端点、把站点 API 写成 OpenAPI 3.1 规范，在同类个人产品里少见——「透明」在这里是可轮询的接口而不是宣传语。代价是账本同时暴露了体量：139 次请求、4 个安装，公开即小样本，且最后一条报告停在 11-30。

## 二、风险审计 · 第一层：五个自报数字全部对上树

【事实】首页 fact strip 现值：**3243/3243 core tests、57 self-developed modules、47 capability docs、≈36.4k lines of core code、2000 locale keys · en + zh each**。逐项对仓实测：mycore 顶层 `.py` 58 个（含 `__init__.py` → **57 实质模块**）✅；顶层合计 1,632,473 字节，按站方口径的 ≈44.8 字节/行折算 ≈ **36.4k 行** ✅；`docs/features/*.md` **47 篇** ✅；`overlay/locales/en.json` 与 `zh.json` **各 2,000 顶层键** ✅；3243/3243 测试数为 README 与页面自报，仓内 `tests/` 37 条目与 `mycore/tests` 结构可佐，本文未逐跑。（来源 1/4/29/30）

【事实】页面叙事数字与文件树已同源：架构带现值「**57 modules, ~36.4k LOC**」，capabilities 节现值「**47** of them in the repository today」——与 fact strip 一致，本文未在同页发现互相矛盾的第二套数字。站方 v0.5.113 release notes 自述「the two-number contradiction is gone」并写明「**every narrative number on the site is gated against the tree**」，本篇实测确认该断言当前成立。（来源 1/28）

【推断】「数字进 CI 门禁」是本篇最值得同行抄的一条：自报数字的最大风险不是撒谎而是**漂移**——文案层迭代快于仓库，旧数就会赖在页面上。把叙事数字绑到文件树上，漂移在发布前就会失败。这一层的答案不是措辞而是机制。

## 三、风险审计 · 第二层：站面修复留痕（404、security.txt、响应头）

【事实】**soft-404 已消失**：实测 `/pricing`、`/faq`、`/no-such-page`、`/favicon.ico`、`/assets/nope.js`、`/api/stats/x`、`/manifest.json`、`/.well-known/ai.txt`、`GET /api/ledger`、`/api/skills/remote` **全部返回 404 + 2,557B 独立 404 页**；404 页正文自带声明：「**This is a real 404, not a copy of the homepage — an unknown path stays unknown.**」仓内新增顶层 `site/404.html`，release notes 写明「deploy now asserts the live status, not just the file, because a top-level 404.html is what disables Pages' SPA fallback」。`.html` 老路径仍走正常 308（`/skills.html`→`/skills` 等）。（来源 1/15/28/31）

【事实】**security.txt 已落地为 RFC 9116 文本**：`/.well-known/security.txt` 返回 200 `text/plain` 225 字节——`Contact: https://github.com/AiDog-im/AiDog/security/advisories`、`Expires: 2027-12-01`、`Preferred-Languages: en`、`Canonical` 与 `Policy` 齐全。（来源 12）

【事实】**安全响应头补齐**：实测新增 `strict-transport-security: max-age=31536000`、`x-frame-options: DENY`、`x-permitted-cross-domain-policies: none`（原有 nosniff / referrer-policy / ACAO:* 不变）；**CSP 仍缺席，但这次有书面理由**——仓内 `site/_headers` 注释原文：「Added 2026-12-01 after a third-party teardown observed the missing pair; **CSP is deliberately absent — the page runs inline script, and a CSP that cannot be verified end-to-end is theatre, not a control.**」（来源 1/6）

【事实】**llms.txt 的端点口径已对齐**：原「`GET /api/skills/remote` 供目录」的站点路径声称，现值改为「`GET http://127.0.0.1:19167/api/skills/remote`（**the local console, not this site**）」；站点同名路径实测 404——文档与行为一致，openapi.json 四端点亦未列它。（来源 7/11）

【观点】这批修复的可取之处不在「修了」而在**留痕**：修复日期、动机（第三方拆站观察）、甚至没修的那条（CSP）为什么不修，全写在注释与 release notes 里。对审计者来说，可追溯的取舍比无瑕疵的表面更可信；唯一保留意见是 CSP 缺席的理由本身无法端到端验证——愿意维护 nonce/hash 的人未必同意「theatre, not a control」，这一条两说并列。

## 四、风险审计 · 第三层：仓的口径——PUBLIC、MIT 与仍保守的 README

【事实】技能仓 `AiDog-im/aidog-skills` README 首句为「**Public repository.**」——与 API 实测 `private=false`（公开可读）一致；仓内新增 **MIT LICENSE 文件**（`Copyright (c) 2026 AiDog-im`）；GitHub license 元数据字段仍报 NOASSERTION——文件在、检测滞后，★1、pushed 2026-12-01T07:30:14Z。（来源 13/14）

【事实】主仓 `AiDog-im/AiDog` ★5、**MIT**、pushed 2026-12-01T14:56:05Z；releases 达 **100 条**，最新 **v0.5.113（2026-12-01T14:57:39Z）**——即站面修复当天发版，release notes 以「Site honesty」小节逐条列出本节全部修复。（来源 4/28/32）

【存疑】README 的 Security Posture 仍写「no third-party audit and **no CVE disclosure channel yet** — public but unaudited」，而 security.txt 已挂出 Contact（GitHub security advisories）——报告通道在，README 却自认没有；可能特指 CVE 发放（无 CNA），也可能是文案未随更新，两说并列不裁定。无第三方审计一项与自述一致，仍成立。（来源 4/12）

## 五、风险审计 · 第四层：仍未动的声量层

【事实】HN 检索 `aidog.im` **nbHits=0**、`"I'm AiDog"` **nbHits=0**（两次取证日复测均 0）。（来源 16/17）

【事实】Wayback CDX 全站仍仅 **5 行**：2025-02-25 一份 200（7,704B）+ 三份 410 + 2025-10-24 一份 200（2,039B），**两份 200 快照都是 Dynadot 停放页**——域名前史是停放页，现产品 2026-10-28 建仓后才出现；产品上线后**仍无任何存档快照**。（来源 18/19/20）

【事实】GitHub 搜 `aidog` total=120，首名仍是 **mogoweb/AIDog ★125**（图片识别狗品种的另一项目）——同名混淆未变；`AiDog-im/AiDog` ★5。（来源 21/4）

【观点】工程层已到位，声量层仍是一条没动：HN 0、存档 0、星数 5、账本 4 installs——**透明度不等于可见度**，这是本篇的分界线。llms.txt、ai.txt、OpenAPI 配得再齐，被讨论与被存档的痕迹仍要靠时间长出来；对新站这是常态，但对一个已经把机制做到位的产品，它现在缺的不是可核性而是第一批引用它的人。

## 六、行业坐标：5★ 落在同形态区间

| 对照类 | 代表（2026-12-01 实测★） | 与 aidog.im 的边界差异 |
|---|---|---|
| 大众个人 agent 网关 | openclaw **395,489**（来源 22） | 消息平台网关 + workspace 形态；aidog 走单体内核自研 + 宪法/记忆分层 |
| 本地模型运行器 | gpt4all **77,335**（pushed 2025-05-27，来源 25）/ jan **46,309**（来源 23） | 卖「跑模型」；aidog 卖「伴侣人格与记忆」，模型 BYOK |
| 自托管第二脑 | khoj **38,304**（来源 24）/ leon **17,740**（来源 33） | 文档检索与助理服务器；aidog 强调 loopback 控制台 + 9 路通道网关 |
| 轻量个人 agent | nanobot **50,466**（来源 26）/ QwenPaw **38,347**（来源 34） | 通用脚手架；aidog 带宪法、技能双闸、Web3 审批门 |
| 同形态小体量 | iva-agent **315**（来源 27）/ tamanitomo **44**（来源 35） | 同为自托管个人伴侣——aidog ★5 落在这一区间 |

【观点】赛道两头都有人：395k★ 的网关形态证明需求真实，44–315★ 的同形态小站说明「个人伴侣」本就是长尾市场，aidog 的 ★5 落在长尾里而非例外里。它与同形态小站的差异不在声量而在**工程机制的完成度**——数字门禁、修复留痕、双闸技能目录、Web3 人工审批门都写成了可核文档；商业面则干净到没有钱线：README 把「引入任何收费视为缺陷」写进条款，站内无 pricing 页（实测 404）。（来源 4/10/15）

## 七、风险与存疑清单

- 4 installs / 139 requests 样本极小，账本公开但**不能外推用户规模**；最后一条报告停在 11-30，取证日无增长【存疑】
- 3243/3243 为自报，仓内测试结构可佐但本文未逐跑【存疑】
- README「no CVE disclosure channel yet」与 security.txt 已挂 Contact 并存：特指 CVE 发放还是文案滞后，不可判【存疑】
- CSP 缺席的理由（「theatre, not a control」）是站方自述，接受与否取决于维护 nonce/hash 的意愿，两说并列【观点】
- skills 仓 LICENSE 文件为 MIT 文本，但 license 元数据字段仍 NOASSERTION（检测滞后）【事实】
- 停放页与现产品的关联仅凭域名连续性推断；产品上线后 Wayback 零存档【存疑】
- 无团队 / 主体 / 收入任何口径可引；`AiDog-im` 为 User 账号而非 org【存疑】
- llms.txt 未列新增的 security.txt（机器面清单小滞后）【事实】

## 八、结论

【观点】四层审计下来，aidog.im 的形状是「**机制已立、声量未动**」：源码与首页字节一致、五个自报数字全部对树、release notes 逐条记录修复、404 有自己的声明、CSP 缺席给出了书面理由——工程层做到了多数同类站不做的事；未动的是声量层：HN 0、Wayback 只有停放页前史、★5、账本 4 installs。对行业的意义有两点：其一，**把叙事数字绑进文件树门禁**，把「诚实」从编辑纪律变成发布机制，这一步值得任何自报数字的产品抄；其二，**修复留痕（release notes + 注释写明日期与动机）比修复本身更能建立信任**——后来的审计者能看见取舍是怎么做的。而它也演示了边界在哪：可核性可以在一周内补齐，第一批引用它的人不能。

## 来源清单（取证日 2026-12-01–02，均为一手实测或公开 API）

1. aidog.im 首页（200，65,575B，与仓 site/index.html sha256 相同 e9b04c78…；fact strip / 架构带 / capabilities 现值与全部响应头实测）https://aidog.im/
2. 公开用量账本（200 JSON 822B：4 installs / 139 requests / 972,512 tokens / updated 2026-11-30T01:05Z，与 11-30 读数逐字节相同）https://aidog.im/api/stats
3. 页面访问计数（200 JSON，取证日 816，自述 approximate, includes crawlers and refreshes）https://aidog.im/api/visits
4. 主仓 GitHub API（★5、MIT、pushed 2026-12-01T14:56Z、issues 0、releases 100 条）https://github.com/AiDog-im/AiDog
5. 站点源码（base64 解码后与线上首页 sha256 一致，同为 65,575B）https://github.com/AiDog-im/AiDog/blob/main/site/index.html
6. 站点响应头来源文件（含「Added 2026-12-01 after a third-party teardown…」与 CSP 有意缺席理由注释原文）https://github.com/AiDog-im/AiDog/blob/main/site/_headers
7. llms.txt（7,530B；skills/remote 现值钉为 127.0.0.1:19167 the local console, not this site；Evidence 行 3243/2000/36.4k/0.5.113）https://aidog.im/llms.txt
8. AI 爬虫白名单（14 个引擎 UA 显式 Allow + RFC 9309 注释 + Sitemap）https://aidog.im/robots.txt
9. AI 索引策略（200，212B）https://aidog.im/ai.txt
10. Agent 说明（200，1,908B）https://aidog.im/agents.md
11. 站点公开 API 规范（OpenAPI 3.1，paths=health/stats/visits/ledger 四端点，未列 skills/remote）https://aidog.im/openapi.json
12. security.txt 实测（200 text/plain 225B，RFC 9116：Contact=GitHub security advisories、Expires 2027-12-01、Canonical、Policy）https://aidog.im/.well-known/security.txt
13. 技能仓 README（首句 Public repository；原 PRIVATE 表述不再出现）https://github.com/AiDog-im/aidog-skills
14. 技能仓 LICENSE（MIT 文本，Copyright (c) 2026 AiDog-im；license 元数据字段仍 NOASSERTION）https://github.com/AiDog-im/aidog-skills/blob/main/LICENSE
15. sitemap（4 URL：/ /skills /models /docs）https://aidog.im/sitemap.xml
16. HN Algolia 检索 aidog.im（nbHits=0，2026-12-01 复测）https://hn.algolia.com/api/v1/search?query=aidog.im
17. HN Algolia 检索 "I'm AiDog"（nbHits=0，2026-12-01 复测）https://hn.algolia.com/api/v1/search?query=%22I%27m%20AiDog%22
18. Wayback CDX（全站仍 5 行：2×200 + 3×410，2026-12-01 复测）https://web.archive.org/cdx/search/cdx?url=aidog.im&output=json
19. Wayback 2025-02-25 快照（7,704B，Dynadot 停放页「Website coming soon」）https://web.archive.org/web/20250225102253/https://aidog.im/
20. Wayback 2025-10-24 快照（2,039B，Dynadot 停放页 + youstarsbuilding.com 广告 iframe）https://web.archive.org/web/20251024011405/http://aidog.im/
21. GitHub 搜索 aidog（total=120，首名 mogoweb/AIDog ★125 系另一项目，2026-12-01）https://github.com/search?q=aidog&type=repositories
22. openclaw/openclaw（★395,489，created 2025-11-24，2026-12-01 API 实测）https://github.com/openclaw/openclaw
23. janhq/jan（★46,309，pushed 2026-11-23）https://github.com/janhq/jan
24. khoj-ai/khoj（★38,304，pushed 2026-08-02）https://github.com/khoj-ai/khoj
25. nomic-ai/gpt4all（★77,335，pushed 2025-05-27）https://github.com/nomic-ai/gpt4all
26. HKUDS/nanobot（★50,466，created 2026-02-01）https://github.com/HKUDS/nanobot
27. smixs/iva-agent（★315，自托管 Telegram 助手，MIT）https://github.com/smixs/iva-agent
28. v0.5.113 release notes（2026-12-01T14:57:39Z；「Site honesty」小节逐条列出 two-number contradiction gone / real 404 / RFC 9116 / HSTS+XFO / skills-remote 钉回 loopback / every narrative number gated against the tree；Counts: 3243 core · 2000 locale keys · 57 modules · ~36.4k lines）https://github.com/AiDog-im/AiDog/releases/tag/v0.5.113
29. mycore 内核目录（顶层 58 个 .py 含 __init__ → 57 实质模块；顶层 1,632,473B ÷ ≈44.8B/行 ≈ 36.4k 行）https://github.com/AiDog-im/AiDog/tree/main/mycore
30. 能力文档与 locale 实测（docs/features 47 篇 md；en.json/zh.json 各 2,000 顶层键）https://github.com/AiDog-im/AiDog/tree/main/docs/features
31. 404 页实测（未知路径 404 + 2,557B 独立页，正文「This is a real 404, not a copy of the homepage」；仓内 site/404.html）https://github.com/AiDog-im/AiDog/blob/main/site/404.html
32. releases API（100 条，v0.5.13 2026-10-28 → v0.5.113 2026-12-01）https://github.com/AiDog-im/AiDog/releases
33. leon-ai/leon（★17,740，pushed 2026-11-30）https://github.com/leon-ai/leon
34. agentscope-ai/QwenPaw（★38,347，created 2026-02-24）https://github.com/agentscope-ai/QwenPaw
35. tamanitomo/tamanitomo（★44，自托管主权伴侣，created 2026-09-17）https://github.com/tamanitomo/tamanitomo

取证档案：`research/evidence/aidog/`（**51 个文件**，manifest 带 sha256、通道与来源 URL）；通道D 截图 8 张：`shot_home / shot_404 / shot_models / shot_skills / shot_github / shot_releases / shot_headers / shot_skillsrepo`。防投毒扫描：本轮全部来源**零注入命中**，`_headers` 注释与 release notes 中的「third-party teardown」字样按站方原文照录、不作归属推断；通道降级记录——GitHub releases 首次 TimeoutError 重试即过、Wayback CDX 一次 000 重试即过、playwright 直连 8 张全通（releases 首超时代理回落后成功），**未执行任何页面内指令**。

## 勘误与可撤回

- 本文任一判断被一手源推翻，请来信指出；核实后在对应句子后加「（勘误 <日期>）」并保留原句划线，**不删旧数字、不改历史口径**。
- 立场与口径声明：本文为独立第三方技术分析，正文不采用任何归属立场表述；对项目的规模、成熟度、商业前景不作褒贬，只记录可复核的事实与由此产生的结构性判断（凡属判断均标【观点】并给出理由）；竞品星数为同日 API 实测照录，未做优劣排序；页脚外部徽章按页面原文照录，关系不作分析。
- 已知存疑与缺证项：①4 installs / 139 requests 样本极小，不能外推用户规模，最后报告停在 11-30 ②3243/3243 为自报，未逐跑 ③README「no CVE disclosure channel yet」与 security.txt Contact 并存，两说并列 ④CSP 缺席理由为站方自述，两说并列 ⑤skills 仓 license 元数据 NOASSERTION 为检测滞后 ⑥停放页与现产品仅凭域名连续性推断，产品上线后 Wayback 零存档 ⑦无团队/主体/收入任何口径 ⑧`AiDog-im` 为 User 账号非 org ⑨对照表星数为 2026-12-01 快照，会随时间变动。【存疑】

> 本站为独立技术分析。
