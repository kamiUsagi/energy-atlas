# gap-sources · 实际下载清单（INDEX）

抓取日期：2026-12-20 ｜ 目录：`D:\工作间\energy-distill\gap-sources\` ｜ 脚本：`fetch_gap.py`、`fetch_blocked.js`

- `raw/`：原始文件（HTML / PMC XML / PDF 原件）；`text/`：去标签后的可读文本（文献为 `.md`：元数据 + PubMed 摘要 + PMC 正文）
- 覆盖：**16 条文献**（全文 14、仅摘要 2）+ **27 条官方网页/PDF**；另有 4 条未拿到（见文末）
- 抓取内容合计约 **1,109,070 字符**；含原件共 7.7 MB

## 一、文献（PubMed 摘要 + PMC 开放全文）

| # | 资料 | 拿到什么 | 文本文件 | 字符 | 原始件 |
|---|---|---|---|---:|---|
| A01 | ACP 2016 慢性失眠临床实践指南（Qaseem, Ann Intern Med） | 仅摘要 | `text/A01_ACP-2016_insomnia-guideline.md` | 2,485 | `raw/A01_ACP-2016_insomnia-guideline.pubmed.txt` |
| A02 | AASM 2021 慢性失眠行为与心理治疗指南（Edinger, JCSM） | 全文（摘要+正文） | `text/A02_AASM-2021_behavioral-insomnia.md` | 53,098 | `raw/A02_AASM-2021_behavioral-insomnia.pmc.html`、`raw/A02_AASM-2021_behavioral-insomnia.pmc.xml`、`raw/A02_AASM-2021_behavioral-insomnia.pubmed.txt` |
| A03 | AASM 2017 慢性失眠药物治疗指南（Sateia, JCSM） | 全文（摘要+正文） | `text/A03_AASM-2017_pharmacologic-insomnia.md` | 268,975 | `raw/A03_AASM-2017_pharmacologic-insomnia.pmc.html`、`raw/A03_AASM-2017_pharmacologic-insomnia.pmc.xml`、`raw/A03_AASM-2017_pharmacologic-insomnia.pubmed.txt` |
| A04 | AASM/SRS 2015 成人睡眠时长共识（Watson, Sleep） | 全文（摘要+正文） | `text/A04_AASM-SRS-2015_adult-sleep-duration.md` | 11,689 | `raw/A04_AASM-SRS-2015_adult-sleep-duration.pmc.html`、`raw/A04_AASM-SRS-2015_adult-sleep-duration.pmc.xml`、`raw/A04_AASM-SRS-2015_adult-sleep-duration.pubmed.txt` |
| A05 | AASM 2016 儿童青少年睡眠时长共识（Paruthi, JCSM） | 全文（摘要+正文） | `text/A05_AASM-2016_pediatric-sleep-duration.md` | 11,749 | `raw/A05_AASM-2016_pediatric-sleep-duration.pmc.html`、`raw/A05_AASM-2016_pediatric-sleep-duration.pmc.xml`、`raw/A05_AASM-2016_pediatric-sleep-duration.pubmed.txt` |
| A06 | AASM 2015 内源性昼夜节律睡眠-觉醒障碍治疗指南（Auger, JCSM） | 全文（摘要+正文） | `text/A06_AASM-2015_circadian-rhythm-disorders.md` | 200,142 | `raw/A06_AASM-2015_circadian-rhythm-disorders.pmc.html`、`raw/A06_AASM-2015_circadian-rhythm-disorders.pmc.xml`、`raw/A06_AASM-2015_circadian-rhythm-disorders.pubmed.txt` |
| A07 | AASM 2026 轮班工作障碍管理指南（Wright, JCSM；PMC 开放全文） | 全文（摘要+正文） | `text/A07_AASM-2026_shift-work-disorder-guideline.md` | 92,003 | `raw/A07_AASM-2026_shift-work-disorder-guideline.pmc.xml`、`raw/A07_AASM-2026_shift-work-disorder-guideline.pubmed.txt` |
| B06 | Consensus Sleep Diary 共识睡眠日志（Carney 2012, Sleep） | 全文（摘要+正文） | `text/B06_CONSENSUS_sleep-diary.md` | 44,834 | `raw/B06_CONSENSUS_sleep-diary.pmc.html`、`raw/B06_CONSENSUS_sleep-diary.pmc.xml`、`raw/B06_CONSENSUS_sleep-diary.pubmed.txt` |
| B07 | Nowakowski 2013 Sleep and Women's Health（PMC4327930） | 全文（摘要+正文） | `text/B07_SLEEP-WOMEN-2013_Nowakowski.md` | 26,848 | `raw/B07_SLEEP-WOMEN-2013_Nowakowski.pmc.xml`、`raw/B07_SLEEP-WOMEN-2013_Nowakowski.pubmed.txt` |
| B08 | The Menstrual Cycle and Sleep 综述（PMC11562818） | 全文（摘要+正文） | `text/B08_MENSTRUAL-CYCLE_sleep-review.md` | 42,421 | `raw/B08_MENSTRUAL-CYCLE_sleep-review.pmc.xml`、`raw/B08_MENSTRUAL-CYCLE_sleep-review.pubmed.txt` |
| C01 | Blume 2019 光对昼夜节律、睡眠与情绪的影响（Somnologie） | 全文（摘要+正文） | `text/C01_LIGHT-2019_Blume.md` | 37,499 | `raw/C01_LIGHT-2019_Blume.pmc.xml`、`raw/C01_LIGHT-2019_Blume.pubmed.txt` |
| D01 | Liu 2022 NEJM 热量限制 ± 限时进食 12 个月 RCT（PMID 35443107） | 仅摘要 | `text/D01_LIU-2022_NEJM_time-restricted-eating.md` | 3,277 | `raw/D01_LIU-2022_NEJM_time-restricted-eating.pmc.xml`、`raw/D01_LIU-2022_NEJM_time-restricted-eating.pubmed.txt` |
| D04 | Alcohol, Wine, and Sleep 叙述性综述（Nutrients；PMC12942847） | 全文（摘要+正文） | `text/D04_ALCOHOL-2025_sleep-review.md` | 38,713 | `raw/D04_ALCOHOL-2025_sleep-review.pmc.xml`、`raw/D04_ALCOHOL-2025_sleep-review.pubmed.txt` |
| F01 | Allen 2016 EHP 室内 CO₂/通风/VOC 与认知功能 | 全文（摘要+正文） | `text/F01_ALLEN-2016_CO2-cognition.md` | 43,393 | `raw/F01_ALLEN-2016_CO2-cognition.pmc.xml`、`raw/F01_ALLEN-2016_CO2-cognition.pubmed.txt` |
| F02 | Satish 2012 EHP CO₂ 与决策表现 | 全文（摘要+正文） | `text/F02_SATISH-2012_CO2-pollutant.md` | 42,063 | `raw/F02_SATISH-2012_CO2-pollutant.pmc.xml`、`raw/F02_SATISH-2012_CO2-pollutant.pubmed.txt` |
| F03 | Okamoto-Mizuno 2012 热环境对睡眠与节律的影响 | 全文（摘要+正文） | `text/F03_OKAMOTO-2012_thermal-sleep.md` | 32,727 | `raw/F03_OKAMOTO-2012_thermal-sleep.pmc.xml`、`raw/F03_OKAMOTO-2012_thermal-sleep.pubmed.txt` |

## 二、官方网页与 PDF 原件

| # | 资料 | 拿到什么 | 文本文件 | 字符 | 原始件 |
|---|---|---|---|---:|---|
| A08 | NICE NG206：ME/CFS 指南（2021） | 网页正文 | `text/A08_NICE_NG206_ME-CFS.txt` | 4,509 | `raw/A08_NICE_NG206_ME-CFS.html` |
| A10 | WHO 2020 身体活动与久坐行为指南 | 网页正文 | `text/A10_WHO-2020_physical-activity.txt` | 3,474 | `raw/A10_WHO-2020_physical-activity.html` |
| A11 | 《中国成人失眠诊断与治疗指南（2023 版）》目次页（中华神经科杂志） | 网页正文 | `text/A11_CHINA_insomnia-guideline-2023_TOC.txt` | 3,396 | `raw/A11_CHINA_insomnia-guideline-2023_TOC.html` |
| A12 | 《中国居民膳食指南（2022）》官网首页（dg.cnsoc.org） | 网页正文 | `text/A12_CHINA_dietary-guidelines-2022_home.txt` | 1,092 | `raw/A12_CHINA_dietary-guidelines-2022_home.html` |
| A13 | 国务院关于实施健康中国行动的意见（国发〔2019〕13号，政府网公报） | 网页正文 | `text/A13_HEALTHY-CHINA-2030_opinion.txt` | 5,874 | `raw/A13_HEALTHY-CHINA-2030_opinion.html` |
| B01 | STOP-BANG 官网（stopbang.ca） | 网页正文 | `text/B01_STOP-BANG_home.txt` | 4,798 | `raw/B01_STOP-BANG_home.html` |
| B02 | PSQI 匹兹堡睡眠质量指数官方评分表 PDF（匹兹堡大学） | PDF 原件+文本 | `text/B02_PSQI_official_scoring.txt` | 5,564 | `raw/B02_PSQI_official_scoring.pdf` |
| B03a | PHQ-9 英文官方 PDF（phqscreeners.com） | PDF 原件+文本 | `text/B03a_PHQ-9_official_PDF.txt` | 1,770 | `raw/B03a_PHQ-9_official_PDF.pdf` |
| B03b | GAD-7 英文官方 PDF（phqscreeners.com） | PDF 原件+文本 | `text/B03b_GAD-7_official_PDF.txt` | 981 | `raw/B03b_GAD-7_official_PDF.pdf` |
| B04 | Epworth 嗜睡量表官网（ESS） | 网页正文 | `text/B04_Epworth_ESS.txt` | 6,322 | `raw/B04_Epworth_ESS.html` |
| B05a | MCTQ 慕尼黑时间类型问卷 NCI 页面 | 网页正文 | `text/B05a_MCTQ_NCI_page.txt` | 5,814 | `raw/B05a_MCTQ_NCI_page.html` |
| B05b | MCTQ 问卷 PDF（UPenn） | PDF 原件+文本 | `text/B05b_MCTQ_questionnaire_PDF.txt` | 3,794 | `raw/B05b_MCTQ_questionnaire_PDF.pdf` |
| C02 | CDC/NIOSH 护士轮班长工时培训（description 页） | 网页正文 | `text/C02_NIOSH_work-hour-training.txt` | 6,687 | `raw/C02_NIOSH_work-hour-training.html` |
| C03 | CDC/NIOSH：Sleep and Work（2012 通报） | 网页正文 | `text/C03_NIOSH-2012_sleep-and-work.txt` | 7,710 | `raw/C03_NIOSH-2012_sleep-and-work.html` |
| C04 | WHO 2018 欧洲区域环境噪声指南 | 网页正文 | `text/C04_WHO-2018_environmental-noise.txt` | 4,148 | `raw/C04_WHO-2018_environmental-noise.html` |
| C05 | CDC/NIOSH：Work Schedules and Reproductive Health | 网页正文 | `text/C05_NIOSH_work-schedule-repro.txt` | 3,080 | `raw/C05_NIOSH_work-schedule-repro.html` |
| D02 | FDA：Spilling the Beans — How Much Caffeine Is Too Much? | 网页正文 | `text/D02_FDA_caffeine-400mg.txt` | 9,847 | `raw/D02_FDA_caffeine-400mg.html` |
| D05 | 《中国居民膳食指南（2022）》平衡膳食八准则 | 网页正文 | `text/D05_CHINA_dietary-guidelines-2022_8principles.txt` | 1,755 | `raw/D05_CHINA_dietary-guidelines-2022_8principles.html` |
| E01 | WHO：Burn-out — an occupational phenomenon（ICD-11） | 网页正文 | `text/E01_WHO_burn-out_ICD11.txt` | 4,054 | `raw/E01_WHO_burn-out_ICD11.html` |
| E02 | Maslach & Leiter《The Burnout Challenge》HUP 页面 | 网页正文 | `text/E02_MASLACH_burnout-challenge_HUP.txt` | 12,332 | `raw/E02_MASLACH_burnout-challenge_HUP.html` |
| E03 | NCCIH：Meditation and Mindfulness | 网页正文 | `text/E03_NCCIH_meditation-mindfulness.txt` | 31,546 | `raw/E03_NCCIH_meditation-mindfulness.html` |
| F04 | US EPA：Introduction to Indoor Air Quality | 网页正文 | `text/F04_EPA_indoor-air-quality.txt` | 8,992 | `raw/F04_EPA_indoor-air-quality.html` |
| G01 | NIA：Sleep and Older Adults | 网页正文 | `text/G01_NIA_sleep-older-adults.txt` | 3,322 | `raw/G01_NIA_sleep-older-adults.html` |
| G06 | NHS Every Mind Matters：How to fall asleep faster | 网页正文 | `text/G06_NHS_fall-asleep-faster.txt` | 5,037 | `raw/G06_NHS_fall-asleep-faster.html` |
| H01 | VA Mobile：CBT-i Coach | 网页正文 | `text/H01_VA_CBT-i-Coach.txt` | 4,627 | `raw/H01_VA_CBT-i-Coach.html` |
| H02 | VA Mobile：Insomnia Coach | 网页正文 | `text/H02_VA_Insomnia-Coach.txt` | 4,791 | `raw/H02_VA_Insomnia-Coach.html` |
| H03 | NHS：Breathing exercises for stress | 网页正文 | `text/H03_NHS_breathing-exercises.txt` | 1,838 | `raw/H03_NHS_breathing-exercises.html` |

## 三、未拿到 / 受限

| # | 资料 | 情况 |
|---|---|---|
| A09 | NICE CKS：成人疲乏 | 仅英国 IP 可访问；无头 Chrome 返回的是 "CKS is only available within the UK" 授权说明页，无正文 |
| D03 | EFSA 2015 咖啡因意见 | 官网 403 并跳转到 Wiley，Cloudflare 人机验证拦截（"请稍候…"）；Europe PMC 也未收录该文 |
| B03 | phqscreeners.com 网站本体 | 前端 JS 渲染，抓到的只是空壳；**已改抓官方 PHQ-9 / GAD-7 PDF（见 B03a、B03b）** |
| A07w | AASM 轮班指南新闻页 | aasm.org 对自动抓取返回 403（Cloudflare）；**已改抓指南原文全文（A07，PMC13695634）** |

## 四、核对发现

- **PMID 笔误已修正**：`gap-resources.md` 的 D1 原写 `PMID 36170501`，实际是 *GPRC5D-Targeted CAR T Cells for Myeloma*（NEJM 2022）；Liu 2022 限时进食 RCT 的正确 PMID 是 **35443107**（DOI 10.1056/NEJMoa2114833，NEJM 2022;386(16):1495–1504）。已改正清单并抓取了正确文献。
- **A07 已升级为原文**：AASM 轮班工作障碍指南 2026 版（Wright 等，JCSM，PMC13695634）已拿到 PMC 全文约 7.9 万字符。
- **A13**：国家卫健委原页面对非浏览器返回 412，改抓中国政府网《国务院公报》同主题官方文件（国发〔2019〕13号）；《健康中国行动（2019—2030年）》正文电子版目前需在浏览器打开原链接查看。
- 文献摘要来自 NCBI E-utilities，全文来自 PMC（eutils XML 或 PMC 文章页）；网页与 PDF 经代理 + 无头 Chrome 双通道抓取后去标签存档，均可用 `text/` 下文件直接检索。
