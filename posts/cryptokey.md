# 开放 spec、Ed25519 签名链、域验证注册表一样不缺，Source Code 却是 404：拆 cryptokey.im 的便携密文与四档 USDT 钱线

> 拆的是 cryptokey.im：图片隐写+加密的便携站——11 语种 spec、Ed25519 签名链、域验证注册表俱全，Source Code 404，HN 讨论 0 条。读完你能拿到它在密码管理器与加密容器间的坐标、四档 USDT 钱线与自承的载体可检测风险面，数字附出处。

取证日期：2026-11-26（UTC+8）

评分卡复核（5 维 × 20，取证后打分）：可达性 20 · 可验证性 16 · 独特性 17 · 受众相关度 16 · 多维空间 17 = **86/100**（≥60 才动笔）。框架卡 = **三框架合并**（负责人指定，与第 22 篇同规格）：按「**坐标 → 产品格 → 对比格 → 口径审计 → 钱线格 → 风险格 → 意义与边界**」走，①商业画布＝行业位置与钱线 ②对比横评＝vs 密码管理器/加密容器/隐写工具 ③风险审计＝spec 安全要求、分发载体、支付条款。题眼一句话：**一个把开放格式、签名链、域验证都做齐的便携加密站，核心代码入口却打不开——它的透明度是「格式透明」而非「实现透明」。**（来源 1/8/16/20）

![cryptokey.im 首页取证截图，2026-11-26](img/shot_home.png)

## 一、坐标：它站在三类既有品类的夹缝里

先把位置钉死。用户要「把自己的数据加密保管」，行业里有三条成熟路线：**密码管理器**（云托管 + 主密码 + 自动填充，代表形态 Bitwarden/1Password 类）、**加密容器**（本地卷 + 隐藏卷，代表形态 VeraCrypt 类）、**隐写工具**（把数据藏进载体、主打不可见，代表形态 steghide 类）。（来源 34/35/36）

cryptokey.im 的自我定位在页脚与 og:description 写得很直白：「Securely hide your data in images with CryptoKey.im. Protect your privacy with advanced steganography」，产品名 CryptoKey、版本 **v1.6.17**，四项入口为 Image Steganography（LSB 隐写）、Password Book（加密便携格式）、Restore Data（用 book key+密码解密）、Geek Mode。（来源 1/17）

【观点】它切的是三条路线都没占住的那格：**不做云托管（所以没有密码管理器的托管信任成本）、不做卷（所以不需要挂载与格式化）、不只做隐藏（所以带完整加密编排与开放格式）**。代价也写在同一格里——这三件事叠加后，用户拿到的是「一段自己保管的密文」，保管责任全部回到用户侧（第三节与第六节会给到原文证据）。

## 二、产品格：CKX 开放格式与五层集成面

真正让它区别于「又一个隐写小工具」的是 CKX——一个对外发布的交换格式与集成面，全部落在 `cryptokey.im/ckx/` 下。（来源 6/7/8）

**开放格式有三件套可核**：①`CKX Format Specification v1`（状态原文 **Draft v1 (normative)**，Date **2026-09-23**）；②配套机器可读文件——`ckx-meta-v1.schema.json`、`protocol-v1.schema.json`、**immutable 的 `test-vectors-v1.json`** 与 `capacity-table`，全部挂在 spec 同路径下可直取；③文档 **11 语种**（en/zh-TW/ja/ko/hi/vi/tr/pt/id/fr/de/es，sitemap 与 spec 路由逐一对应）。（来源 8/9/10/11/12/17）

**容器与密码学参数（spec 原文口径）**：SAFE v3 容器 = 公开元数据 + **AES-256-GCM** 密文（尾部 16 字节认证标签）；口令派生 **PBKDF2-SHA256、迭代 ≥600,000**（KDF tiers R16/GEN-12）；spec 明写「**CKX v1 does not use additional authenticated data（不使用 AAD）**」。（来源 8）

**五层集成面**：A Deeplink（`/ckx?op=encrypt|decrypt&ckx=1&app=…`，零依赖、最广兼容）、B iframe embed（`/ckx/embed/`，域白名单）、C SDK（npm-layout 包 `@cryptokey/ckx`，另有单文件 Node≥20 ESM、**零依赖**，`MANIFEST.json` sha384 校验，版本钉死 `/ckx/sdk/ckx-sdk-0.6.0.zip`）、D Light API、E Schema 自注册；再加 F 的 Free/Signed 能力分层。（来源 6/7）

**license 走 Ed25519 签名链**：签名输入 = payload 的 base64url（ASCII 字节）+ "." + base64url(Ed25519 签名)；公钥经 `GET /v1/ckx/release` 的 `licensePublicKey`（base64url、raw 32 字节）发布；示例 payload 含 `v/sub/features/iat/exp`。（来源 7/39）

**域验证注册表**：`/registry` 列出 5 个 Verified 域名（逐一列于页面；其中 aidid.im、aipay.im、aidog.im 的 `.well-known` 文件实测 200），上架条件 = 在自有域名根发布 `/.well-known/cryptokey-ckx.txt` + 接受条款；页面原文澄清「Verified 只确认域所有权，**不是背书、认证或推荐**」，能力分层 Free（Text/Image/File/Video）对 Pro 签名许可（Shamir 分片、严格文件名匹配、批量、白标、Schema）。实测其中三个域名的 .well-known 文件返回 **200**。（来源 16/25/26/27）

**状态与降级契约是明文的**：`/v1/ckx/health` 取证日直测返回 `{"ok":true,"status":"ok","sdkVersion":"0.6.0","deps":{"kv":"ok","assets":"ok"},"degraded":[]}`；状态页的降级契约（中英双语原文）写明「**加解密永远在客户端进行，.ckx 容器自包含——即使本 API 或 embed 完全不可用，仍可用本地 SDK 或站点 PWA 离线解开**」，仅 register/capability/license/usage/audit/schema 六项服务端辅助功能受影响。（来源 14/15）

## 三、对比格：与三类既有品类逐项对照

本格只列能力边界事实，不做优劣排序；对照类别的代表产品仅作形态锚点，不引用其未在本轮取证的数字。

| 对照类 | 形态锚点 | 托管与否 | 载体 | 开放格式 | cryptokey.im 的差异 |
|---|---|---|---|---|---|
| 密码管理器 | Bitwarden 类（来源 34） | 云托管 + 主密码 | 记录库 | 有（专有导出） | 无托管、无自动填充，卖「便携密文」 |
| 加密容器 | VeraCrypt 类（来源 35） | 纯本地 | 卷/文件容器 | 无 | 无卷概念，载体是图片/文件/视频 |
| 隐写工具 | steghide 类（来源 36） | 纯本地 | 图片/音频 | 无 | 有 spec+测试向量+签名链+注册表 |
| （对照自身） | CKX v1（来源 8） | 纯本地 | 文本/PNG/文件/视频/分片 | **11 语种 spec + immutable test vectors** | 同类隐写工具不具备的工程面 |

**三个对照结论：**

1. **「不做托管」不是空白，但「托管责任全在用户」的完整闭环很少见**。密码管理器用云同步换便利，cryptokey 反过来：Terms 第 3 节原文「if you lose your credentials or master password, **we cannot recover your data**」，spec C5 载明「载体由用户持有，第三方 **MUST NOT** 充当用户数据托管方」。（来源 3/8）
2. **「隐写」不是空白，「隐写+可验证工程」是**。steghide 类工具普遍只有实现没有对外格式文档；cryptokey 把格式、Schema、不可变测试向量、11 语种 spec、Ed25519 签名链一次性公开——**同类工具不具备这一层**。（来源 8/9/10/11/12/36）
3. **集成面是它最像「平台」的一格**。Deeplink/iframe/SDK/Light API/Schema 自注册五层 + 域验证注册表 + `GET /v1/ckx/integrators` 动态返回 verified 与 badgeUrl，这套东西密码管理器与加密容器都不提供（它们没有对外交换格式的需求）。（来源 6/7/16）

**【推断】** 三格合起来给出的定位：**它不是在和密码管理器抢用户，而是在给「需要把密文塞进既有产品流」的开发者提供一块积木**——注册表里 5 个 Verified 域名正是这条路线的首批落点（域名归属本文不作分析，只记录页面原文与其验证文件实测状态）。

## 四、口径审计：四组表述与实测的逐条对表

**① Source Code：链接在，仓不在。** 页脚 Source Code 指向 `github.com/Codeislaw2049/CryptoKey`，本文 **HTML 与 API 双实测均 404**；再以 `cryptokey.im`、`cryptokey ckx`、`"cryptokey.im"` 三组词搜 GitHub 仓库，**total_count 全为 0**。与此同时 Terms 第 4 节写「Community Edition 依 **CC-BY-NC-ND 4.0** 提供供审计用途」。（来源 20/21/22/3/37）【事实】**许可声明在、代码入口当前不可达**——这是全篇最硬的一条对不上的账。仓是私有、改名还是删除，本文不可判，只记 404 事实。

**② 声量：接近零。** HN 搜 `cryptokey.im` **nbHits=0**；Wayback CDX 全站仅 **1 条**快照（2026-01-08、1,018 字节，`id_` 两次抓取均失败）；GitHub 无公开仓可引。（来源 23/24）【事实】一个有 31 条 sitemap、11 语种 spec 与注册表的站，公共讨论面为零——与第 22 篇 aibox 的「17 次浏览」是同一量级的真值锚。

**③ 产品定义：两处不同源。** 首页 og:description 与正文是「hide your data in images / steganography / Secure Backup」；Terms（Last Updated **11/26/2026 = 取证当天**）第 2 节却把服务定义为「offline **mnemonic backup、TOTP dynamic authorization、secure key derivation**」。（来源 1/3）【事实】两处产品定义不一致，本文并列不裁定——但取证当天刚更新的 Terms 意味着这些表述可能在我取证后继续变动，引用须带日期。

**④ 自报数字：本轮无可对表项。**【事实】站点未展示下载量、用户量、收入任何口径（首页三行卖点无数字、pricing 无销量），所以本篇不存在「官网自报 vs 实测」的落差，**这是与 #20/#21/#22 都不同的一点**：它的数字面是空的，能核的只有结构与参数。（来源 1/2）

## 五、钱线格：四档订阅、只收 USDT、不退款

pricing 页取证日 200，五档全一手。（来源 2）

| 档 | 价 | 关键条款 |
|---|---|---|
| 24-Hour Pass | **$2.99 一次性** | 设备绑定、**无需登录**；页面自标「⚠️ Risk: Lost if cache cleared / Non-Transferable」 |
| Monthly | **$9.99/月** | 随时取消、优先支持 |
| Quarterly | **$24.99/季** | 省 ~15% |
| Semi-Annual | **$45.99/半年** | 省 ~23% |
| Yearly | **$79.99/年** | 省 ~33%（页内标 BEST VALUE） |
| Enterprise | 定制 | 联系销售、专属条款/SLA/本地部署选项 |

【事实】三条边界条款写在同一页：**只收 USDT（BSC/TRX/ETH 三链）**；**Strict No-Refund Policy**——license 一旦签发、销售即成、不退款；页面自述「CryptoKey.im is a security tool provider. We do not provide financial advice, cryptocurrency trading, or custody services」，并注明价格为 USD、可能按地区加 VAT。（来源 2）

**【观点】** 这张钱线的形状是「**低客单试用 + 长约锁价 + 加密货币收款 + 不可退**」：$2.99 的 24 小时通行证把试用摩擦压到最低（代价是设备绑定、清缓存即失效——风险由页面自己标注），年档 $79.99 承接重度用户，USDT 收款与不退款条款则把支付侧的争议成本前置出清。对一个无云托管成本的纯客户端工具，这套组合的毛利结构是健康的；**软肋在信任侧**——收款不可退 + 代码入口 404，意味着用户的付费信任只能建立在格式透明与自述之上（第四节①正是这个缺口）。

## 六、风险格：spec 自己写下的五个敞口

**① 载体可被检测——站方自己写进 policy。** security policy 原文：「**steganographic carriers are detectable by design; client-side crypto cannot protect an already-compromised endpoint**」；spec 安全要求 **S6** 同步规定 **MUST NOT 对外宣称 undetectable/invisible**。（来源 4/8）【事实】隐写的「不可见」承诺被它自己禁止——这是本篇记录的最大加分项：**把不利事实写进正式政策，比任何安全徽章都更可核**。

**② 分发载体与签名。** 页面走 CSP（`script-src 'self' 'wasm-unsafe-eval'`、`object-src 'none'`、connect-src 仅 self + gutenberg.org + 一个 workers.dev 边缘域），JS bundle 1,664,700 字节带 `integrity="sha384-…"` 可对表——**前端供应链这一层有防护**；但应用本体是浏览器里跑的 wasm，端点安全的上限由 policy 自己划掉（见①）。auth 服务托管于 workers.dev 边缘域（CSP connect-src 可见，非自建服务器）。（来源 18/19/4）

**③ bundle 外链面。** 正则抽取 bundle 得 40 条外链，其中值得记录的四类：**4 个公共 CORS 代理**（api.allorigins.win、api.codetabs.com、corsproxy.io、thingproxy.freeboard.io）、**gutenberg.org 的 epub 图片**（隐写载体候选池）、Google/Microsoft Authenticator 指引（TOTP 上下文，与 Terms 的 TOTP 表述呼应）、react/i18next 文档。（来源 19）【存疑】外链存在 ≠ 被调用——本文只记录 bundle 内存在，不推断其运行时行为；公共 CORS 代理的用途未披露，属待观察项。

**④ 支付与退款的组合风险。** USDT 单币种 + Strict No-Refund + 无登录的 24h 通行证（设备绑定、清缓存即失）三条叠加：**支付不可逆、凭证易失、争议无门**。页面把第三条的风险自己标了出来（⚠️ Risk: Lost if cache cleared），前两条的风险由条款单方面设定。（来源 2/3）【观点】对加密货币收款的工具类产品，行业常见做法是给退款窗口或退款地址流程；本站在条款层没有——这是它与「security tool provider」自我定位之间最值得盯的一条张力。

**⑤ 单点与降级面。** 降级契约已明文（服务端六项功能受影响、离线解密不受影响），这是加分；但契约同时暴露依赖结构：**register/capability/license/usage/audit/schema 全在服务端**，auth 在单一 workers.dev 域，`release.sdk` 校验不可用时静默 `available:false`——也就是说 **Pro 能力的授权验证是一条中心化链**，与「数据永不落服务器」的去中心化叙事并存。（来源 14/15/7）【事实+推断】两者并不矛盾（密文确实不落服务器，授权确实走服务器），但用户需要分清「数据面去中心」与「授权面中心」是两回事。

## 七、意义与边界：它答对了哪道题

把七格收拢，可以给出一个不依赖规模的价值判断。

**它答对的那道题：「便携密文」需要的是格式标准，不是又一个黑盒工具。** 这个品类的历史问题是——加密结果是一段只有原工具能解的私有 blob，工具停更即数据判死。cryptokey 的回答是三层可核结构：**开放 spec + 不可变测试向量**（任何实现可复现同一容器）、**Ed25519 签名链**（license 可离线验真）、**降级契约明文**（服务挂了密文仍可解）。这三层都写在可直取的 URL 里，不依赖站方继续存在。（来源 8/9/14/15/7）【事实+推断】

**它的意义因此不在「又一个加密站」，而在于把「便携」做成了可被第三方实现的规格**——这正是 CC-BY-NC-ND「供审计」与 11 语种 spec 想表达的开放姿态。**但姿态与入口之间缺一环**：Source Code 404 让「审计」二字暂时落空（第四节①）。（来源 3/20/37）【观点】

**它的边界同样清楚，且大多写在自己的文档里：**

1. **实现透明度缺口**：【事实】格式透明 ≠ 实现透明。测试向量能证明「规范是自洽的」，不能证明「线上跑的 wasm 与规范一致」——这一环本应由可审计的源码补上，而 Source Code 当前 404。（来源 20/21）
2. **受众天花板**：隐写本身是小众需求，HN 讨论 0 条、Wayback 1 条快照说明公共需求面尚未被验证；站方无任何用户量口径可引（第四节④）。（来源 23/24/1）
3. **信任单点**：收款不可退 + 授权链中心化 + 代码入口不可达，三者叠加意味着付费信任目前只能建立在格式透明与自述政策之上。（来源 2/15/20）

**【观点】** 所以对这道题的判断是：**规格先行，验证滞后**。它把「便携密文」该有的标准件（格式、向量、签名、契约）基本配齐了，这是同类工具没做到的；下一步能不能把「可审计」从口号变成入口——补上可达的源码、给出可对表的构建产物——决定这套规格是行业积木还是一份精致的文档。（来源 8/9/20）

## 八、三个只需同口径重跑即可复核的问题

1. Source Code 指向的仓是否恢复可达（GitHub API `GET /repos/Codeislaw2049/CryptoKey` 从 404 变 200）？——一条请求即可复核。
2. HN `cryptokey.im` 检索是否仍为 0、Wayback 快照是否仍只有 1 条？——同一查询重跑。
3. `/v1/ckx/health` 的 `degraded` 数组与 Terms 的 Last Updated 是否变动？——状态页与条款页都是带时间戳的活文本，重读即知。

## 来源（取证日 2026-11-26，全部可点开）

1. cryptokey.im 首页（og:description、四项入口、页脚 v1.6.17、Source Code/Telegram/X 链接位）https://cryptokey.im/
2. cryptokey.im/pricing（五档价格、USDT 三链、Strict No-Refund、24h 通行证风险标注、security tool provider 自述）https://cryptokey.im/pricing
3. cryptokey.im/terms（Last Updated 11/26/2026、服务定义为 mnemonic/TOTP/key derivation、CC-BY-NC-ND 4.0 供审计、无法恢复数据条款）https://cryptokey.im/terms
4. cryptokey.im/security/（ack 3 工作日/triage 7/Critical-High 30 天/90 天披露窗、范围内外清单、载体可检测与受陷端点自承原文）https://cryptokey.im/security/
5. RFC 9116 security.txt（contact@cryptokey.im、Expires 2027-12-31、Preferred-Languages zh/en）https://cryptokey.im/.well-known/security.txt
6. cryptokey.im/ckx/（Deeplink 参数表、mode/locale/theme/nonce/timeout、五模式入口）https://cryptokey.im/ckx/
7. cryptokey.im/ckx/guide/（五层集成面、Ed25519 签名格式与 licensePublicKey、SDK 包结构与 sha384 MANIFEST、/v1/ckx/release 与 /v1/ckx/integrators）https://cryptokey.im/ckx/guide/
8. CKX Format Specification v1（Draft v1 normative、Date 2026-09-23、PBKDF2 ≥600,000、无 AAD 原文、S1-S6 安全要求、C5 用户持有载体）https://cryptokey.im/ckx/spec/
9. 不可变测试向量 test-vectors-v1.json https://cryptokey.im/ckx/spec/test-vectors-v1.json
10. 元数据 Schema ckx-meta-v1.schema.json https://cryptokey.im/ckx/spec/ckx-meta-v1.schema.json
11. 协议 Schema protocol-v1.schema.json https://cryptokey.im/ckx/spec/protocol-v1.schema.json
12. 容量表 capacity-table https://cryptokey.im/ckx/spec/capacity-table
13. Backend at-rest 加密参考设计（envelope、DEK 内存态、AAD=user_id:record_id、not KMS 自述、demo 包、逐行 600k KDF 与无 AAD 两坑自承）https://cryptokey.im/ckx/solutions/at-rest/
14. CKX 状态页（live probe、降级契约双语原文、六项服务端功能清单）https://cryptokey.im/ckx/status/
15. /v1/ckx/health 直测（ok:true、sdkVersion 0.6.0、deps kv/assets ok、degraded 空、degradation.offlineDecryptUnaffected:true，2026-11-26T12:19Z）https://cryptokey.im/v1/ckx/health
16. cryptokey.im/registry（5 个 Verified 域名、.well-known 上架条件、Verified 非背书原文、Free/Pro 能力分层、integrator 义务与免责声明）https://cryptokey.im/registry
17. sitemap.xml（31 URL、spec/at-rest 各 11 locale、ckx/status 与 install-auth 在列）https://cryptokey.im/sitemap.xml
18. 首页 HTML 原文（CSP：script-src 'self' 'wasm-unsafe-eval'、object-src 'none'、connect-src 含 gutenberg.org 与 workers.dev 边缘域；bundle sha384 integrity；PWA manifest 链）https://cryptokey.im/
19. JS bundle 外链抽取（1,664,700 字节；40 条外链：4 个公共 CORS 代理、gutenberg epub 图片池、Authenticator 指引、react/i18next 文档、GitHub 仓、X/Telegram 链）https://cryptokey.im/assets/index-DpvxxUxY.js
20. GitHub 页 · Codeislaw2049/CryptoKey（HTML 实测 404，2026-11-26）https://github.com/Codeislaw2049/CryptoKey
21. GitHub API · 同仓（实测 404 Not Found，2026-11-26）https://api.github.com/repos/Codeislaw2049/CryptoKey
22. GitHub 搜索 · cryptokey.im 仓库（total_count=0；另两组 cryptokey ckx / "cryptokey.im" 同为 0）https://api.github.com/search/repositories?q=cryptokey.im
23. HN Algolia 检索 · cryptokey.im（nbHits=0，2026-11-26）https://hn.algolia.com/api/v1/search?query=cryptokey.im
24. Wayback CDX · cryptokey.im（全站仅 1 条 200 快照：20260108015532、1,018B；id_ 抓取两次失败）https://web.archive.org/cdx/search/cdx?url=cryptokey.im&output=json
25. aidid.im/.well-known/cryptokey-ckx.txt（实测 200，2026-11-26）https://aidid.im/.well-known/cryptokey-ckx.txt
26. aipay.im/.well-known/cryptokey-ckx.txt（实测 200，2026-11-26）https://aipay.im/.well-known/cryptokey-ckx.txt
27. aidog.im/.well-known/cryptokey-ckx.txt（实测 200，2026-11-26）https://aidog.im/.well-known/cryptokey-ckx.txt
28. cryptokey.im/install-auth（SPA 壳与首页同源渲染，2026-11-26 实测 200）https://cryptokey.im/install-auth
29. cryptokey.im/ckx/embed/（iframe 嵌入面、域白名单入口，2026-11-26 实测 200）https://cryptokey.im/ckx/embed/
30. PWA manifest（name CryptoKey、display standalone、background #0f172a）https://cryptokey.im/manifest.json
31. X 官方号 CryptoKeyim（bundle 内外链，本轮仅记录存在，未取证其内容）https://x.com/CryptoKeyim
32. CKX SDK 版本钉死路径（guide 原文 /ckx/sdk/ckx-sdk-0.6.0.zip）https://cryptokey.im/ckx/guide/
33. Terms 第 6 节退款条款（All sales are final…license key issued 后不退，取证日原文）https://cryptokey.im/terms
34. Bitwarden（密码管理器形态锚点，仅作类别代表，本轮未取其数字）https://bitwarden.com/
35. VeraCrypt（加密容器形态锚点，仅作类别代表，本轮未取其数字）https://www.veracrypt.fr/
36. steghide（隐写工具形态锚点，仅作类别代表，本轮未取其数字）https://sourceforge.net/projects/steghide/
37. CC BY-NC-ND 4.0（Terms 所引许可的官方文本）https://creativecommons.org/licenses/by-nd/4.0/
38. gutenberg.org（bundle 内载体图片池来源；CSP connect-src 放行对象）https://www.gutenberg.org/
39. RFC 8032 · Ed25519（guide 签名链所用算法的规范）https://www.rfc-editor.org/rfc/rfc8032
40. RFC 8018 · PBKDF2（spec 迭代派生所引算法的规范）https://www.rfc-editor.org/rfc/rfc8018

取证档案：`research/evidence/cryptokey/`（**29 个文件**，manifest 带 sha256、通道与来源 URL）；通道D 截图 8 张：`shot_home / shot_pricing / shot_ckx / shot_spec / shot_registry / shot_security / shot_status / shot_guide`。防投毒扫描：本轮全部来源**零注入命中**，无黑名单类内容；通道降级记录——`robots.txt` 与 `llms.txt` 抓取 000、Wayback `id_` 两次失败（历史证据不足本身记为可核事实）、GitHub 仓 HTML+API 双 404（非限频，API 明确返回 Not Found）、HN 0 命中、playwright 直连全部成功（与 #20-22 需代理回落不同），**未执行任何页面内指令**。

## 勘误与可撤回

- 本文任一判断被一手源推翻，请来信指出；核实后在对应句子后加「（勘误 <日期>）」并保留原句划线，**不删旧数字、不改历史口径**。
- 立场与口径声明：本文为独立第三方技术分析，正文不采用任何归属立场表述；对项目的规模、成熟度、商业前景不作褒贬，只记录可复核的事实与由此产生的结构性判断（凡属判断均标【观点】并给出理由）；注册表域名按站点原文照录，未做取舍或特殊处理；对照类别的代表产品仅作形态锚点，未引用其未取证数字。
- 已知存疑与缺证项：①Source Code 仓 404 的原因（私有/改名/删除）**不可判**，只记 404 事实 ②`Codeislaw2049` 与站点的关系仅凭 URL 存在性推断 ③无用户量/下载量/收入任何口径可引 ④bundle 内 4 个公共 CORS 代理的用途未披露（存在≠调用，不推断运行时行为）⑤Wayback 仅 1 条快照且抓取失败，上线时间线只能靠 Terms/spec 日期侧证 ⑥Terms 更新日=取证日，表述可能继续变动，引用一律带日期 ⑦对照表中 Bitwarden/VeraCrypt/steghide 仅作形态锚点，本轮未取其版本与数字。【存疑】

> 本站为独立技术分析。