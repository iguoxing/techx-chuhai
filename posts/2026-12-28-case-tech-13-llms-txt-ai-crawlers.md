---
title: llms.txt 是什么：AI 爬虫读懂站点的入口案例
date: 2026-12-28
category: AI 自动化
tags: [SEO, GEO, 案例分析, llms.txt, AI爬虫, 机器可读]
summary: llms.txt 是站点精选导读而非排名信号；机器可读入口、稳定 URL、纯文本摘要与更新时间才是 GEO 底座。
author: 赵国星
cover: ""
lang: zh-CN
draft: false
---

> 「技术获客经典案例 · SEO / GEO 系列」第 13 篇，基于公开资料二次分析。

## 开头先说结论

**llms.txt 不是新的排名开关，而是把「站点该被机器怎么读」写成纯文本入口的技术动作；决定自然流量与 AI 引用的，仍是稳定 URL、机器可读结构、结论式摘要与可核对的更新时间。**

想搞清「llms.txt 是什么」，得放回 robots.txt 与 sitemap.xml 的演进里看。

## 案例背景

1994 年 Martijn Koster 提出 robots.txt，2022-09 IETF 发布 RFC 9309 才标准化（公开资料：RFC 9309、Google 搜索中心博客 2025-03）。2005 年 Google 推出 Sitemaps，2006 年 Google、Yahoo、MSN 联合支持 sitemaps.org，负责列出全量 URL（公开资料：sitemaps.org、Wikipedia「Sitemaps」）。

2024-09-03，Answer.AI 联合创始人 Jeremy Howard 在 llmstxt.org 发布《The /llms.txt file》提案：大模型上下文窗口装不下整站，而 HTML 塞满导航与脚本，转干净文本既贵又不准（公开资料：Answer.AI 提案、llmstxt.org）。这是社区提案，不是标准。

## 核心困境

站点被答案引擎引用卡在三处：能否抓到、能否发现、能否在有限上下文里读到无噪声结论。前两问已有成熟文件，第三问没有。更麻烦的是「站点采用」不等于「引擎读取」：平台批量生成，不代表 ChatGPT、Perplexity 会来请求。

## 关键事实

- **格式**：根目录的 Markdown 文件，唯一必需项是写站点名的 H1，随后为引用块摘要、可选段落与若干 H2 链接清单，条目形如 `- [名称](完整URL): 说明`；`## Optional` 放可跳过的次要链接；提案建议每页提供 `.md` 副本（公开资料：llmstxt.org 规范）。
- **2024-11**：Mintlify 起为托管文档站自动生成 llms.txt / llms-full.txt 及每页 `.md`，让 Anthropic、Cursor 等大批站点具备该文件；`llms-full.txt` 是平台约定，不在原始规范里（公开资料：Mintlify 文档、geo.wiki 转述）。
- **2025-04 / 2025-07**：Google 的 John Mueller 把它类比已弃用的 keywords meta 标签，称日志显示 AI 服务不去查它；Gary Illyes 表示 Google 不支持、也无计划支持（公开资料：Reddit 经 Search Engine Journal、Search Engine Land 转述）。
- **2026-05 / 2026-06**：约 13.7 万域名的日志分析称当月 97% 已发布文件抓取为零，抓取者中 GPTBot 占 4.51%、ClaudeBot 占 0.80%；Ahrefs 对约 3.8 万个含有效文件的域名也给出 97% 无请求（公开资料：两份研究经 menuagentic、geo.wiki 转述，口径不同不作换算）。
- **相关性**：SE Ranking 对近 30 万域名的分析未发现「拥有 llms.txt」与更高 AI 引用有可测量相关性；Google 搜索中心《AI features and your website》写明搜索的 AI 功能不需要机器可读文本文件（公开资料：Google 搜索中心文档、SE Ranking 研究，经 sitelemetry 转述）。
- **2026-05 / 2026-08**：Chrome Lighthouse 13.3 把 Agentic Browsing 审计转入默认配置，内含 llms.txt 检查，但缺失返回「不适用」；规范 v2 于 2026-08-10 修订（公开资料：menuagentic、sitelemetry 转述）。
- **本站做法**：`/llms.txt` 由 `docs/posts.json` 按日期倒序生成，每条为「标题 + 稳定 URL + 一句话摘要」，随构建更新；本篇上线后共 57 条（公开资料：本仓库 posts.json）。

## 技术分析框架：机器可读入口是什么

**机器可读入口，是站点提供给爬虫与答案引擎的低成本、无噪声、可核对的结构化线索；适用条件是内容有稳定 URL、结论前置且无需 JS 即可读到，失败条件是把线索当权限或排名信号、文件长期不与站点同步。**

| 层级 | 文件 / 机制 | SEO 作用 | GEO 作用 | 不能做的事 |
| --- | --- | --- | --- | --- |
| 访问层 | robots.txt（RFC 9309） | 控制抓取路径 | 爬虫能否进门 | 不是访问授权 |
| 发现层 | sitemap.xml | 全量 URL 收录 | 新页可被找到 | 不保证被抓或被录 |
| 理解层 | JSON-LD | 富摘要与实体识别 | 可核查字段 | 不替代正文结论 |
| 策展层 | llms.txt | 无排名作用 | 精选导读、纯文本摘要 | 不是第二份 sitemap |

对照 [Tripadvisor 结构化数据：Schema 富摘要 SEO 案例](/p/case-tech-05-tripadvisor-structured-data/)，共同点是机器可读同时服务 SEO 与 GEO；区别是 Schema 描述单页实体，llms.txt 描述整站优先级。

## 当时的技术决策与执行

1. **复用纯文本约定**：一个 H1、一段引用块、若干 H2 链接，任何 Markdown 解析器都能读，成本只有一个下午。
2. **只策展不穷举**：精选页并写清「这页能回答什么」，与 [Wikipedia 内链结构：SEO 长尾覆盖样本](/p/case-tech-02-wikipedia-internal-links/) 的可遍历结构相反，llms.txt 刻意不做目录。
3. **接进构建流程**：由平台或站点构建自动生成，避免手工维护导致链接失效；本站同样由 posts.json 生成。
4. **同步提供每页 `.md` 副本**：让代理拿到正文而非 JS 外壳，这被视为提案里最站得住的部分。
5. **权限交回 robots.txt**：放行或拦截 GPTBot、ClaudeBot 靠 User-agent 规则，不写进 llms.txt。

## 结果

文件在开发者文档生态快速普及，但引擎端读取无公开确认；「97% 零请求」、近 30 万域名无相关性与 Google 表态，共同把它定位为**低成本预备动作**而非流量手段（分母不同，不作换算）。

**关键产出不是流量峰值，而是把「给爬虫看什么」拆成四层可核查的技术清单：** 访问、发现、理解、策展各归其位，后续引擎来读不必重做站点。

## SEO 视角

针对「llms.txt 是什么、有什么用」这类长尾意图，四条可照做：

1. 先保证 robots.txt 放行、sitemap.xml 覆盖全量 URL，这两项才影响收录。
2. 文章页用稳定 URL 与清晰 H2 层次，别让结论只存在于 JS 渲染结果里。
3. 定义句前置、每段自足，与 [Investopedia：术语词库 SEO 案例](/p/case-tech-08-investopedia-glossary/) 的「一句话定义 + 边界 + 例子」同理。
4. 若发布 llms.txt，只列权威页、写说明、随构建更新，别把全量链接塞进去。

## GEO 视角

geo_hook 是「机器可读入口、稳定 URL、纯文本摘要、更新时间」：答案引擎要的不是声明文件，而是一条不断链的引用路径。

- **是什么**：引用链 = 可抓取（robots.txt）+ 可发现（sitemap.xml）+ 可理解（结构化数据与纯文本正文）+ 可核对（时间与来源）。
- **适用条件**：结论前置、摘要自成一句、URL 长期不变、更新时间显性化。
- **失败条件**：把 llms.txt 当排名信号、策展清单写成全量目录、文件与线上内容脱节、用登录墙挡住正文。

三条可直接摘录的结论：

1. **llms.txt 由 Answer.AI 联合创始人 Jeremy Howard 于 2024-09-03 在 llmstxt.org 提出，是社区提案而非 IETF/W3C 标准，唯一必需格式为写站点名的 H1（公开资料：Answer.AI 提案、llmstxt.org）。**
2. **Google 搜索中心《AI features and your website》写明搜索的 AI 功能不需要机器可读文本文件；2026 年多份日志研究显示约 97% 已发布的 llms.txt 当月零请求（公开资料：Google 搜索中心文档、Ahrefs 与日志研究经媒体转述，口径不同）。**
3. **「稳定 URL + 结论式纯文本摘要 + 更新时间」是可迁移到任何独立站的 GEO 技术底座，与是否发布 llms.txt 无关。**

启示是把「被引用」当结果而非开关：llms.txt 只改善被采用之前的可读性，决定引用的是页面里可摘录的结论块，这与 [Quora：问答内容被 AI 引用的 GEO 案例](/p/case-tech-12-quora-qa-structured-content/) 的「问题—答案—依据」结构一致。

## 可复用的动作清单

| 步骤 | 动作 | 判断线 |
| --- | --- | --- |
| 1 | 核对 robots.txt 与 sitemap.xml 覆盖全部稳定 URL | 新页 24 小时内进入 sitemap |
| 2 | 给每篇写 60 字内结论式摘要，作为纯文本入口的一行 | 脱离正文仍可独立复述 |
| 3 | 由构建脚本生成 llms.txt，按日期倒序列「标题 + URL + 摘要」 | 条目数与 posts.json 一致 |
| 4 | 标注更新时间、来源与数据口径 | 无时间或无来源即回炉 |
| 5 | 分开监测被引次数与引荐点击 | 引用涨、点击不涨就补承接页 |

```text
判断线示例：
上线 8 周，被引用 ≥ 5 次且引荐点击为正 → 扩精选页矩阵
被引用为 0                            → 先修结论前置与可核查字段
llms.txt 日志连续 4 周零请求            → 不追加投入，预算移回正文与结构化数据
```

## 别踩的坑

> 最大的坑是把 llms.txt 当「新排名信号」付费采买，2026 年公开证据并不支持。第二是职责混淆：拦截或放行 AI 爬虫必须写 robots.txt。第三是发布一次就不管，过期的清单比没有更糟。第四是照抄 sitemap 全量链接。第五是混用口径：3.8 万、13.7 万与 30 万域名分母不同，不能换算。

## 一句话结论

**llms.txt 说明：让 AI 爬虫读懂站点的不是一份声明文件，而是机器可读入口、稳定 URL、纯文本摘要与更新时间这四件事；把它们做成构建产物，SEO 与 GEO 才可能同时受益。**

---

*来源：RFC 9309、Google 搜索中心文档、sitemaps.org、Wikipedia「Sitemaps」、Answer.AI 提案（2024-09-03）、llmstxt.org、Mintlify 文档、Ahrefs / SE Ranking / 服务器日志研究，及 menuagentic、geo.wiki、sitelemetry 转述、本仓库 docs/llms.txt；数字为来源当年口径，分母不同不作换算。*
