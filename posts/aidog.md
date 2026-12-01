# 源码与首页字节一致、账本报到 token：拆 aidog.im 的 4 个安装与两套内核数字

> 拆的是 aidog.im——自称永久免费的个人 AI 伴侣产品站：源码与首页字节一致、用量账本报到 token 级，同一页却并存 57 与 40 两套内核数字，security.txt 回的是首页副本。读完你能拿到它的真实账本、四处口径差与站面风险清单。

取证日期：2026-12-01（UTC+8）

评分卡复核（5 维 × 20，取证后打分）：可达性 20 · 可验证性 17 · 独特性 17 · 受众相关度 17 · 多维空间 17 = **88/100**（≥60 才动笔）。框架卡 = **风险审计**（第 24 篇自选；该框架上次单用为第 7 篇 plausible，不构成连用）：按「摊开的账本 → 同页两套数字 → 站面 soft-404 → 仓的口径 → 声量与前史 → 行业坐标」逐层走。题眼一句话：**一个把源码与用量账本全摊开的站，同一页却写着两套内核数字——账本层诚实、文案层滞后，两者同框。**（来源 1/2/5/6）

![aidog.im 首页取证截图，2026-12-01](img/shot_home.png)

## 一、摊开的账本：字节级一致的源码与 token 级用量

【事实】站点首页 65,580 字节，与公开仓 `site/index.html` 解码后的 **sha256 完全相同（e5f084a9…）**——营销站的实现就是仓库里那份源码本身，任何人可逐字节复核。（来源 1/5）

【事实】`GET /api/stats` 取证日返回 822 字节 JSON：**4 installs、32 daily reports、139 requests、972,512 tokens**（in 936,940 + out 35,572），`updated=2026-11-30T01:05:13.946Z`；模型分布 mimo-v2.6-flash **76%（106 次）**、minimax-m3.1-flash 13%（18）、glm-4-flash 10%（14）、gpt-5-nano 1%（1）；活动分类 chat 16 / coding 2 / research 1。（来源 2）

【事实】`GET /api/visits` 取证日两次读数 803 → 805，返回体自带口径说明「approximate, includes crawlers and refreshes」——**包括本文取证在内的每次页面加载都让计数 +1**。（来源 3）

【事实】机器可读面一次配齐：robots.txt 显式白名单 **14 个 AI 引擎 UA**（OAI-SearchBot / Claude-SearchBot / PerplexityBot / GPTBot / ClaudeBot 等，附 RFC 9309 注释），另有 `/ai.txt`、`/agents.md`、llms.txt（7,471B）与 llms-full.txt、openapi.json（OpenAPI 3.1，四端点 health/stats/visits/ledger）、manifest.webmanifest。（来源 7/9/10/11）

【观点】把 token 账本与访问计数挂成公开端点、把站点 API 写成 OpenAPI 3.1 规范，这在同类个人产品里少见——「透明」在这里从宣传语变成了可轮询的接口。代价是账本同时暴露了体量：139 次请求、4 个安装，公开即小样本。

## 二、风险审计 · 第一层：同页并存两套内核数字

【事实】首页 fact strip 写「**57** self-developed modules」「**≈35.7k** lines of core code」「**47** capability docs」；同一份 HTML 的架构带却写「**40 modules, ~24k LOC**」，capabilities 节又写「**forty-one** of them in the repository today」——**内核规模两套数字、能力文档两套数字，同页并存**。（来源 1）

【事实】对仓实测：mycore 顶层 `.py` 58 个（含 `__init__.py` → **57 个实质模块**）、顶层合计 1,596,571 字节 ÷ 45B/行 ≈ **35.5k 行**、`docs/features/*.md` **47 篇**——**57 / ≈35.7k / 47 三项与仓吻合，40 / 24k / forty-one 对不上**。（来源 4/29/30）

【事实】locale 侧证同向：`overlay/locales/en.json` 与 `zh.json` 实测**各 1,980 个顶层键**，与 fact strip「1980 locale keys · en + zh each」吻合——自报数字并非整体失真，**失真的是同页那套旧数**。（来源 1/30）

【推断】四处口径差全部朝保守方向：旧数偏小（40<57、41<47）、端点少列、security.txt 缺失与 README 自述一致——**没有一处往大里吹**。这更像页面文案滞后于仓库演进，而非有意误导；但对一个把 honest 写进 README 的产品，同页自相矛盾仍是实打实的扣分项。

## 三、风险审计 · 第二层：soft-404 与缺席的 security.txt

【事实】任意未知路径一律 **200 + 首页副本（65,580B）**：实测 `/pricing`、`/faq`、`/no-such-page`、`/favicon.ico`、`/assets/nope.js`、`/api/stats/x`、GET `/api/ledger` 全部回首页；`.html` 老路径则走正常 308（`/skills.html`→`/skills`、`/docs.html`→`/docs`、`/models.html`→`/models`）。sitemap 只有 4 个 URL，站内并无 pricing/faq 页。（来源 1/15）

【事实】后果之一：**`/.well-known/security.txt` 返回 text/html 首页**，不是 RFC 9116 文本；仓 `site/.well-known/` 下也只有 `cryptokey-ckx.txt`。README 的 Security Posture 自承「no third-party audit and no CVE disclosure channel **yet** — public but unaudited」——**没有 security.txt 与自述一致，但用 200 回首页而非 404 是另一回事**：扫描器与爬虫会把假 200 当真页面。（来源 8/28）

【事实】响应头实测：有 `x-content-type-options: nosniff`、`referrer-policy: strict-origin-when-cross-origin`、`access-control-allow-origin: *`；**无 CSP、无 HSTS、无 X-Frame-Options**；`cache-control: public, max-age=0, must-revalidate`、`cf-cache-status: DYNAMIC`。（来源 1）

【事实】llms.txt 写「`GET /api/skills/remote` serves the same catalog fail-soft (remote → bundled copy → honest `unavailable`, never a 5xx)」，站点实测该路径回**首页 HTML**（既非 JSON catalog 也非 honest unavailable），openapi.json 四端点亦未列它——该契约可能指本地控制台（127.0.0.1:19167）而非站点，两说并列不裁定。（来源 6/7）

【观点】soft-404 对一个 sitemap 只有 4 个 URL 的小站不是灾难，但它把「诚实」口径打了个洞：站方在文档层处处强调 honest unavailable、宁可 503 不编零，站面层却对不存在的路径一律发 200。

## 四、风险审计 · 第三层：仓的口径——「PRIVATE」README 与 MIT 主仓

【事实】技能仓 `AiDog-im/aidog-skills` README 首句「**PRIVATE repository.** … it stays private until the owner rules otherwise」，GitHub API 实测 **`private=false`（公开可读）**、★1、created 2026-10-26、pushed 2026-11-20、**无 LICENSE**。（来源 14）

【事实】主仓 `AiDog-im/AiDog` ★5、**MIT**、created 2026-10-28、pushed 2026-11-28、Python、size 6,173KB、issues 0；releases API 单页 **99 条**，v0.5.13（2026-10-28）→ v0.5.112（2026-11-28）——建仓 34 天出 99 个 release。（来源 4/27）

【存疑】「PRIVATE」是文案没更新还是权限变更过，不可判，只记「README 称 private、API 实测 public」这组并列事实；无 LICENSE 的技能仓与 MIT 主仓同挂 `AiDog-im` 账号下，再分发时的许可边界要使用者自己划。

## 五、风险审计 · 第四层：零声量与停放页前史

【事实】HN 检索 `aidog.im` **nbHits=0**、`"I'm AiDog"` **nbHits=0**。（来源 16/17）

【事实】Wayback CDX 全站仅 **5 行**：2025-02-25 一份 200（7,704B）+ 三份 410 + 2025-10-24 一份 200（2,039B）；**两份 200 快照都是 Dynadot 停放页**（「This domain is registered at Dynadot.com. Website coming soon.」，10 月那份还带 youstarsbuilding.com 广告 iframe）——域名前史是停放页，现产品 2026-10-28 建仓后才出现。（来源 18/19/20）

【事实】GitHub 搜 `aidog` total=120，首名 **mogoweb/AIDog ★125**（图片识别狗品种的另一项目）——搜得到的「AIDog」多数不是本产品。（来源 31）

【观点】声量零加上同名混淆，意味着这个站目前**只能靠站内自查触达**：llms.txt、ai.txt、OpenAPI 配得再齐，HN 无讨论、Wayback 无存档的痕迹都还停在 0。对新站这是常态而非罪证；但把它与 token 级账本放在一起看，恰恰说明**透明度不等于可见度**。

## 六、行业坐标：5★ 落在同形态区间

| 对照类 | 代表（2026-12-01 实测★） | 与 aidog.im 的边界差异 |
|---|---|---|
| 大众个人 agent 网关 | openclaw **395,489**（来源 21） | 消息平台网关 + workspace 形态；aidog 走单体内核自研 + 宪法/记忆分层 |
| 本地模型运行器 | gpt4all **77,335**（pushed 2025-05-27，来源 24）/ jan **46,309**（来源 22） | 卖「跑模型」；aidog 卖「伴侣人格与记忆」，模型 BYOK |
| 自托管第二脑 | khoj **38,304**（来源 23）/ leon **17,740**（来源 32） | 文档检索与助理服务器；aidog 强调 loopback 控制台 + 9 路通道网关 |
| 轻量个人 agent | nanobot **50,466**（来源 25）/ QwenPaw **38,347**（来源 33） | 通用脚手架；aidog 带宪法、技能双闸、Web3 审批门 |
| 同形态小体量 | iva-agent **315**（来源 26）/ tamanitomo **44**（来源 34） | 同为自托管个人伴侣——aidog ★5 落在这一区间 |

【观点】赛道两头都有人：395k★ 的网关形态证明需求真实存在，44–315★ 的同形态小站说明「个人伴侣」本身就是长尾市场，aidog 的 ★5 落在长尾里而非例外里。它与同形态小站的差异不在声量而在**文档完成度**——技能双闸、宪法分层、Web3 人工审批门都写成了可核文档；商业面则干净到没有钱线：README 把「引入任何收费视为缺陷」写进条款，站内无 pricing 页。（来源 4/12/28）

## 七、风险与存疑清单

- 4 installs / 139 requests 样本极小，账本公开但**不能外推用户规模**【存疑】
- daily 序列 11-29 无行：0 请求 or 未报告，不可判【存疑】
- `/api/skills/remote` 契约指向站点还是本地控制台，两说并列【存疑】
- aidog-skills「PRIVATE」是文案滞后还是权限变更史，不可判【存疑】
- 99 releases 为单页返回，可能有分页未尽【存疑】
- 无团队 / 主体 / 收入任何口径可引【存疑】
- 停放页与现产品的关联仅凭域名连续性推断【存疑】
- `AiDog-im` 为 User 账号而非 org（org API 404），账号形态照录【事实】

## 八、结论

【观点】四层审计下来，aidog.im 的形状是「账本诚实、文案滞后、声量为零」：源码与首页字节一致、用量报到 token、机器面五件套齐、四项自报数字对表全中——这些是多数同类站不做的；同页两套内核数字、soft-404 回首页、PRIVATE README 实为公开——这些是它该修的。对行业的意义有两点：其一，**个人 AI 产品把用量账本做成公开接口**，给「永久免费」提供了可验证的形态，比口号更耐查；其二，在 395k★ 网关与 44★ 同形态小站之间的巨大空档里，**工程文档的完整度可以先于用户规模到位**——先到的是可核性，后到的才是采用度。四处口径差修掉之前，它的可信度上限就卡在那两套数字上。

## 来源清单（取证日 2026-12-01，均为一手实测或公开 API）

1. aidog.im 首页（200，65,580B，与仓 site/index.html sha256 相同；含 fact strip / 架构带 / capabilities 三处原文与全部响应头实测）https://aidog.im/
2. 公开用量账本（200 JSON 822B：4 installs / 139 requests / 972,512 tokens / updated 2026-11-30T01:05Z）https://aidog.im/api/stats
3. 页面访问计数（200 JSON，取证日 803→805，自述 approximate, includes crawlers and refreshes）https://aidog.im/api/visits
4. 主仓 GitHub API（★5、MIT、created 2026-10-28、pushed 2026-11-28、Python、size 6,173KB、issues 0）https://github.com/AiDog-im/AiDog
5. 站点源码（base64 解码后与线上首页 sha256 一致，同为 65,580B）https://github.com/AiDog-im/AiDog/blob/main/site/index.html
6. llms.txt（7,471B；/api/skills/remote fail-soft 声称原文）https://aidog.im/llms.txt
7. 站点公开 API 规范（OpenAPI 3.1，paths=health/stats/visits/ledger 四端点）https://aidog.im/openapi.json
8. security.txt 实测（200 text/html 65,580B = 首页副本，非 RFC 9116 文本）https://aidog.im/.well-known/security.txt
9. AI 爬虫白名单（14 个引擎 UA 显式 Allow + RFC 9309 注释 + Sitemap）https://aidog.im/robots.txt
10. AI 索引策略（200，212B）https://aidog.im/ai.txt
11. Agent 说明（200，1,908B）https://aidog.im/agents.md
12. 技能目录页（19 skills listed、六分类、Files-not-execution、双闸原文）https://aidog.im/skills
13. 技能 catalog 机器件（200，9,478B，19 条六分类）https://aidog.im/skills/catalog.json
14. 技能仓 GitHub API（README 首句 PRIVATE、实测 private=false、★1、无 LICENSE、created 2026-10-26、pushed 2026-11-20）https://github.com/AiDog-im/aidog-skills
15. sitemap（4 URL：/ /skills /models /docs；lastmod 2026-11-02/11-10）https://aidog.im/sitemap.xml
16. HN Algolia 检索 aidog.im（nbHits=0，2026-12-01）https://hn.algolia.com/api/v1/search?query=aidog.im
17. HN Algolia 检索 "I'm AiDog"（nbHits=0，2026-12-01）https://hn.algolia.com/api/v1/search?query=%22I%27m%20AiDog%22
18. Wayback CDX（全站 5 行：2×200 + 3×410，2026-12-01 取）https://web.archive.org/cdx/search/cdx?url=aidog.im&output=json
19. Wayback 2025-02-25 快照（7,704B，Dynadot 停放页「Website coming soon」）https://web.archive.org/web/20250225102253/https://aidog.im/
20. Wayback 2025-10-24 快照（2,039B，Dynadot 停放页 + youstarsbuilding.com 广告 iframe）https://web.archive.org/web/20251024011405/http://aidog.im/
21. openclaw/openclaw（★395,489，created 2025-11-24，2026-12-01 API 实测）https://github.com/openclaw/openclaw
22. janhq/jan（★46,309，pushed 2026-11-23）https://github.com/janhq/jan
23. khoj-ai/khoj（★38,304，pushed 2026-08-02）https://github.com/khoj-ai/khoj
24. nomic-ai/gpt4all（★77,335，pushed 2025-05-27）https://github.com/nomic-ai/gpt4all
25. HKUDS/nanobot（★50,466，created 2026-02-01）https://github.com/HKUDS/nanobot
26. smixs/iva-agent（★315，自托管 Telegram 助手，MIT）https://github.com/smixs/iva-agent
27. releases API（单页 99 条，v0.5.13 2026-10-28 → v0.5.112 2026-11-28）https://github.com/AiDog-im/AiDog/releases
28. README（License & Pricing「free forever…treated as a defect」与 Security Posture「public but unaudited」两段原文）https://github.com/AiDog-im/AiDog/blob/main/README.md
29. mycore 内核目录（顶层 58 个 .py 含 __init__ → 57 实质模块；顶层 1,596,571B ≈ 35.5k 行）https://github.com/AiDog-im/AiDog/tree/main/mycore
30. 能力文档与 locale 实测（docs/features 47 篇 md；en.json/zh.json 各 1,980 顶层键）https://github.com/AiDog-im/AiDog/tree/main/docs/features
31. GitHub 搜索 aidog（total=120，首名 mogoweb/AIDog ★125 系另一项目，2026-12-01）https://github.com/search?q=aidog&type=repositories
32. leon-ai/leon（★17,740，pushed 2026-11-30）https://github.com/leon-ai/leon
33. agentscope-ai/QwenPaw（★38,347，created 2026-02-24）https://github.com/agentscope-ai/QwenPaw
34. tamanitomo/tamanitomo（★44，自托管主权伴侣，created 2026-09-17）https://github.com/tamanitomo/tamanitomo

取证档案：`research/evidence/aidog/`（**27 个文件**，manifest 带 sha256、通道与来源 URL）；通道D 截图 8 张：`shot_home / shot_skills / shot_models / shot_docs / shot_llms / shot_github / shot_releases / shot_skillsrepo`。防投毒扫描：本轮全部来源**零注入命中**，Wayback 2025-10-24 快照内的停放页广告 iframe（youstarsbuilding.com）仅记录未执行；通道降级记录——Wayback `id_` 直连两次 000 后第三次成功、快照落盘后 9p 读取 EINVAL 改存 gzip 等价件、GitHub 首次 TimeoutError 重试即过、playwright 直连 8 张全通（仅 github 首超时），**未执行任何页面内指令**。

## 勘误与可撤回

- 本文任一判断被一手源推翻，请来信指出；核实后在对应句子后加「（勘误 <日期>）」并保留原句划线，**不删旧数字、不改历史口径**。
- 立场与口径声明：本文为独立第三方技术分析，正文不采用任何归属立场表述；对项目的规模、成熟度、商业前景不作褒贬，只记录可复核的事实与由此产生的结构性判断（凡属判断均标【观点】并给出理由）；竞品星数为同日 API 实测照录，未做优劣排序；页脚外部徽章按页面原文照录，关系不作分析。
- 已知存疑与缺证项：①4 installs / 139 requests 样本极小，不能外推用户规模 ②daily 序列 11-29 无行（0 请求 or 未报告，不可判）③`/api/skills/remote` 指站点还是本地控制台两说并列 ④aidog-skills「PRIVATE」文案滞后还是权限变更不可判 ⑤99 releases 单页返回可能有分页未尽 ⑥无团队/主体/收入任何口径 ⑦停放页与现产品仅凭域名连续性推断 ⑧`AiDog-im` 为 User 账号非 org，账号形态照录 ⑨对照表星数为 2026-12-01 快照，会随时间变动。【存疑】

> 本站为独立技术分析。
