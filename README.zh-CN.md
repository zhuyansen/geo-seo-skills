# 开源 GEO / SEO Agent Skills 技能库（`SKILL.md`）

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](./LICENSE)
[![Skills](https://img.shields.io/badge/Skills-11-blue.svg)](#收录技能清单)
[![Web Showcase](https://img.shields.io/badge/在线指南-jasonzhu.ai%2Fzh%2Fskills-111827.svg)](https://jasonzhu.ai/zh/skills)

[English](./README.md) | 简体中文

由 **Jason Zhu（祝彦森）** 基于真实出海 SaaS 站点的做法、4 引擎 AI 推荐月榜与 OpenSEO MCP 工作流沉淀的 **11 套 MIT 开源 `SKILL.md` 实战规范**（11 套都在埋了问题的测试站和样例数据上盲测过，见[实测情况](#实测情况)），开箱适配 **Claude Code**、**Cursor**、**Codex CLI** 与 **Windsurf**。

覆盖：知识图谱实体缺口诊断、`llms.txt` 校验、AI 爬虫 `robots.txt` 审计、Schema.org `@graph`、多引擎 AEO 推荐月榜、GA4 ChatGPT 流量归因、GSC 品牌词光环效应、Reddit GEO、技术 SEO 抓取预算与图片 SEO 剪枝。

---

## 快速安装

### 方式一：使用 `skills` CLI 一键安装（推荐）

```bash
# 安装全部 11 套 GEO / SEO Skills
npx skills add zhuyansen/geo-seo-skills

# 或只安装单个 Skill
npx skills add zhuyansen/geo-seo-skills --skill geo-entity-gap-audit
```

### 方式二：Claude Code 插件市场安装

```text
/plugin marketplace add zhuyansen/geo-seo-skills
/plugin install geo-seo-skills@jasonzhu-geo-seo-skills
```

### 方式三：单条 `curl` 命令安装到 `.claude/skills`

```bash
mkdir -p .claude/skills/geo-entity-gap-audit && \
  curl -fsSL https://jasonzhu.ai/skills/geo-entity-gap-audit/skill.md \
  -o .claude/skills/geo-entity-gap-audit/SKILL.md
```

### 方式四：克隆到本地

```bash
git clone https://github.com/zhuyansen/geo-seo-skills.git
cp -r geo-seo-skills/skills/* ~/.claude/skills/
```

---

## 收录技能清单（11 套）

| Skill | 分类 | 解决什么问题 | 在线文档 / Raw |
| --- | --- | --- | --- |
| [`geo-entity-gap-audit`](./skills/geo-entity-gap-audit/SKILL.md) | 实体 SEO 与知识图谱 | 系统排查 Google Knowledge Graph、Wikidata、Schema.org JSON-LD 与 AI 搜索引擎对品牌/创始人的实体识别缺口，自动生成精确的 Entity Home 与 sameAs 修复方案。 | [中文指南](https://jasonzhu.ai/zh/skills/geo-entity-gap-audit) · [Raw](https://jasonzhu.ai/skills/geo-entity-gap-audit/skill.md) |
| [`aeo-answer-index`](./skills/aeo-answer-index/SKILL.md) | AEO 答案引擎优化 | 设计、运行并发布可复现的多引擎 AI 推荐月榜（ChatGPT / Perplexity / Gemini / Claude），自带 Schema.org Dataset 结构化数据、CC BY 4.0 原始 CSV 与买方实证方法论。 | [中文指南](https://jasonzhu.ai/zh/skills/aeo-answer-index) · [Raw](https://jasonzhu.ai/skills/aeo-answer-index/skill.md) |
| [`gsc-genai-branded-halo`](./skills/gsc-genai-branded-halo/SKILL.md) | AI 搜索归因与数据分析 | 结合 Google Search Console 官方 brandedClassification API、GSC Generative AI 导出 CSV 与 GA4 ChatGPT/Perplexity 自然流量正则，精确衡量 AI 推荐带来的品牌搜索增长。 | [中文指南](https://jasonzhu.ai/zh/skills/gsc-genai-branded-halo) · [Raw](https://jasonzhu.ai/skills/gsc-genai-branded-halo/skill.md) |
| [`seo-image-chisel`](./skills/seo-image-chisel/SKILL.md) | 内容剪枝与图片 SEO | 彻底干掉 AI 废话与装饰性配图：强制使用真实截图、确定性 SVG 数据图、<=220KB WebP、80–160 字符描述性 alt 与高信息密度 RAG 段落结构。 | [中文指南](https://jasonzhu.ai/zh/skills/seo-image-chisel) · [Raw](https://jasonzhu.ai/skills/seo-image-chisel/skill.md) |
| [`llms-txt-validator`](./skills/llms-txt-validator/SKILL.md) | AI Agent 协议与发现 | 生成并校验规范的 /llms.txt、/llms-full.txt、RFC 8288 Link 响应头与 Markdown 镜像（.md），让 ChatGPT、Claude 与编码 Agent 高信噪比读取全站核心页面。 | [中文指南](https://jasonzhu.ai/zh/skills/llms-txt-validator) · [Raw](https://jasonzhu.ai/skills/llms-txt-validator/skill.md) |
| [`robots-ai-crawler-audit`](./skills/robots-ai-crawler-audit/SKILL.md) | AI 爬虫与 robots.txt 审计 | 精准区分 AI 搜索抓取爬虫（OAI-SearchBot / PerplexityBot / Claude-SearchBot）与模型训练爬虫（GPTBot / ClaudeBot），排查 Cloudflare WAF 误拦截并输出标准 robots.txt。 | [中文指南](https://jasonzhu.ai/zh/skills/robots-ai-crawler-audit) · [Raw](https://jasonzhu.ai/skills/robots-ai-crawler-audit/skill.md) |
| [`schema-org-graph-builder`](./skills/schema-org-graph-builder/SKILL.md) | 结构化数据与 JSON-LD 图谱 | 用稳定 @id 锚点构建互联的 Schema.org @graph JSON-LD（WebSite / Organization / Person / SoftwareApplication / Article / Dataset），杜绝孤立节点与 sameAs 污染。 | [中文指南](https://jasonzhu.ai/zh/skills/schema-org-graph-builder) · [Raw](https://jasonzhu.ai/skills/schema-org-graph-builder/skill.md) |
| [`ga4-chatgpt-ai-traffic`](./skills/ga4-chatgpt-ai-traffic/SKILL.md) | AI 流量归因与 GA4 实战 | 在 GA4 中配置专属 AI Search 渠道分组，维护 ChatGPT / Perplexity / Claude / Gemini / 豆包 / 元宝等引荐正则，对比 AI 流量与传统自然搜索的真实转化率，并把直接访问里从别的网站点过来的那部分拆出来（不带来源的 AI 点击就藏在这里）。 | [中文指南](https://jasonzhu.ai/zh/skills/ga4-chatgpt-ai-traffic) · [Raw](https://jasonzhu.ai/skills/ga4-chatgpt-ai-traffic/skill.md) |
| [`reddit-ai-visibility-playbook`](./skills/reddit-ai-visibility-playbook/SKILL.md) | 站外共现与 Reddit GEO | 通过零垃圾广告、防封号的 Reddit 真实参与赢得 Google AI Overviews、ChatGPT 与 Perplexity 的高频引用：高权帖子发现、数据先行回复、创始人透明披露与引用监测。 | [中文指南](https://jasonzhu.ai/zh/skills/reddit-ai-visibility-playbook) · [Raw](https://jasonzhu.ai/skills/reddit-ai-visibility-playbook/skill.md) |
| [`technical-seo-crawl-budget`](./skills/technical-seo-crawl-budget/SKILL.md) | 技术 SEO 与抓取预算工程 | 排查程序化与多语言 SaaS 站点最致命的隐性技术 SEO 坑：未翻译双语页规范冲突、预览域名泄漏、sitemap 回归与零曝光抓取黑洞。 | [中文指南](https://jasonzhu.ai/zh/skills/technical-seo-crawl-budget) · [Raw](https://jasonzhu.ai/skills/technical-seo-crawl-budget/skill.md) |
| [`seo-content-factory-audit`](./skills/seo-content-factory-audit/SKILL.md) | AI 内容流水线与 GEO 质检 | 把 Gemini 4 Neon / Claude Code + OpenSEO MCP 改造成反自相残杀的 SEO & GEO 内容流水线：包含 brief.md 原创证据清单、确定性 plan.csv 五态裁决、冻结页 60 天冷却护栏、单页 7 项门禁与跨页 Sameness Test 防批量内容惩罚。 | [中文指南](https://jasonzhu.ai/zh/skills/seo-content-factory-audit) · [Raw](https://jasonzhu.ai/skills/seo-content-factory-audit/skill.md) |

---

## 实测情况

2026-12-03，11 个 skill 都做了盲测：让 AI 编程 agent 只拿 `SKILL.md` 和测试材料去跑（不给答案），修完后对改动大的再跑一遍。测试材料是两个埋了问题的本地小站、带标准答案的 GA4 / Search Console / 页面清单样例数据，以及一个带版规陷阱的 Reddit 帖子。

| Skill | 测什么 | 1.0 版 | 最新版 |
| --- | --- | --- | --- |
| `schema-org-graph-builder` | 埋 7 处 `@id` / `sameAs` 问题 | 7/7 | 7/7，并开始查 canonical |
| `geo-entity-gap-audit` | 埋 9 处（上面 7 处 + 2 处爬虫拦截） | 8/9，漏了防火墙 403；写了不存在的 OpenSEO 工具名 | 9/9 |
| `robots-ai-crawler-audit` | 2 处爬虫拦截 | 2/2 | 2/2，也查深层页面 |
| `aeo-answer-index` | 数据集缺作者、缺下载 | 2/2，查普通数据页会多挑错 | 加了适用范围说明，未重测 |
| `llms-txt-validator` | 埋 8 处 llms.txt 问题 | 8/8，但有 2 处是测试者多看了正文才抓到，照原文会漏软 404 和跳登录 | 照原文就能查出（已重测） |
| `technical-seo-crawl-budget` | 埋 7 处 | 7/7；写着 ChatGPT Search 用 IndexNow | 1.2：7/7；不再叫人用 `noindex` 省抓取预算；未翻译页不会被改成指向自己的 canonical（已重测） |
| `seo-image-chisel` | 埋 10 处图片和文字问题 | 9.5/10（空 alt 判不了） | 1.2：10/10，空 alt 默认按信息图判；格式只认文件字节；会查放大糊图（已重测） |
| `ga4-chatgpt-ai-traffic` | GA4 来源导出，答案 327 个会话；1.2（2026-12-15）的导出加了豆包、元宝、Meta AI、一条长得像的域名和一条付费陷阱（答案 405），另加「真实 AI 流量是多少」和「边缘该记什么」两题 | 算错：按匹配方式不同得 322 或 357 | 1.2：405 / 296 / 42，完全一致；把渠道数写成下限，不给修正系数；说清 `Sec-Fetch-Site` 说明不了什么（哪家 AI、App 里的点击、没带这个头的访问） |
| `gsc-genai-branded-halo` | Search Console 导出 | 数字对；导出格式写错，「5–8 倍」无出处 | 1.2：数字对；能筛出那 2 个零点击页（改用全站 CTR，不用中位数）；兜底正则和原生分类完全一致（已重测） |
| `seo-content-factory-audit` | 8 个页面 + 2 个新选题 | 10 个裁决对 9 个；裁决没有先后顺序 | 1.2：10/10；引用研究写明真实样本（6 对 40 个提示词）（已重测） |
| `reddit-ai-visibility-playbook` | 带版规陷阱的帖子 | 照字面做会把无关产品塞进去、无视 AI 内容禁令 | 加了「相关性和版规」关卡，照字面做也不再推销（已重测） |

需要真去问 AI、或要登录第三方平台的步骤不在测试里。测试材料是我们自己做的、样本小，数字只当自检，不当基准。改动见 [CHANGELOG.md](./CHANGELOG.md)。

---

## 配套在线工具与开源数据

- **Web 落地页与完整中文说明**：[jasonzhu.ai/zh/skills](https://jasonzhu.ai/zh/skills)
- **AI 网站急诊室（28 项实时体检）**：[jasonzhu.ai/zh/go-global/ai-readiness](https://jasonzhu.ai/zh/go-global/ai-readiness)
- **Jason Zhu GEO 月榜与全量公开 CSV**：[jasonzhu.ai/zh/geo](https://jasonzhu.ai/zh/geo)
- **实证工作论文与开源数据集**：[jasonzhu.ai/zh/research](https://jasonzhu.ai/zh/research)
- **安全评级 AI Agent Skills 导航站**：[agentskillshub.top](https://agentskillshub.top)

---

## 开源协议

MIT © 2026 [Jason Zhu（祝彦森）](https://jasonzhu.ai)
