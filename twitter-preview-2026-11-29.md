# 愿你的好奇心，今天也有收获。
**日期**：2026-11-29 · AI 动态
**更新**：2026-11-29 06:53 北京时间

1. **GLM-5.4用循环层扩展至750B规模**
   Z.ai将GLM-5基座通过继续训练改为循环Transformer，78层权重每token执行106次层计算，并加入阻尼门与稀疏KV复用。
   [@theturingpost](https://x.com/TheTuringPost/status/2126666782052319405) · [原文](https://www.turingpost.com/p/glm-5-4-inkling-2-mini-why-looped-transformers-and-why-now)

2. **Neon成为系统工作默认模型**
   DHH表示Neon已成为其处理系统工作与优化的默认模型，称其能完成相关任务并支持更高吞吐的多代理工作流。
   [@demishassabis](https://x.com/demishassabis/status/2126547090897543250)

3. **Bonsai 2.5 27B承载生产负载**
   用户称已将大部分生产工作负载迁移至单张RTX 3060运行的Bonsai-2.5-27B，并采用4个并行槽位。
   [@prismml](https://x.com/PrismML/status/2126550802064138422)

4. **Kimi K3.1登顶Terminal-Bench 4.1**
   Kimi K3.1在169项Terminal-Bench 4.1中以68.2%排名第一，但在GDPx私有基准中以6.3%列第16，落后于Qwen 4 Max。
   [@semianalysis_](https://x.com/SemiAnalysis_/status/2126488849090060483)

5. **实际token均价年内下降83%**
   OpenRouter称实际token价格年内下降83%，其中47%来自缓存改进、30%来自转向更便宜的开源权重模型，模型直接降价贡献不足1%。
   [@peterj_walker](https://x.com/PeterJ_Walker/status/2126693485944377617)

<details>
<summary>还有精力？再看 3 条</summary>

1. **UCIe 4.0拆解揭示互连能效**
   拆解显示UCIe 4.0新12列设计带宽达448GB/s/mm、互连能效为0.3pJ/b，UCIe.mem读带宽为1.2TB/s/mm。
   [@semianalysis_](https://x.com/SemiAnalysis_/status/2126783461297987891)

2. **中国半导体设备需求仍保持增长**
   SemiAnalysis称中国半导体设备收入增速在3Q26放缓，但Piotech新订单同比翻倍以上，ACMR上海截至9月积压订单达171亿元。
   [@semianalysis_](https://x.com/SemiAnalysis_/status/2126708546192507107)

3. **Michael Nielsen下架旧版神经网络教材**
   Michael Nielsen已撤下其旧版神经网络教材；相关讨论认为教材中的AI原理解释正成为训练数据，难以从模型中移除。
   [@gklambauer](https://x.com/gklambauer/status/2126565643180785714) · [原文](https://neuralnetworksanddeeplearning.com/) · [原文](https://michaelnotebook.com/whichfuture/index.html)

</details>

---

## 完整推文 · 43 条

抓取范围：最近 24 小时；来源按账号分组。

## 🏢 公司发布（16条）

### @openrouter | Infra

- Why has the effective price per token has fallen 83% this year?  47% = Improved cache, both b/c more traffic is from agents and caching itself has gotten better  30% = shifting workloads to cheaper, open-weight models  Less than 1% comes from a model getting its list price cut https://t.co/BagbHMmhib
  [查看](https://x.com/OpenRouter/status/2126685067229769892)

### @prismml | Research

- RT @barronnotbaron: It's a holiday weekend! Had a bunch of Bonsai 2.5 27B agents (8 parallel, but &gt;20 sessions total) work on my local RTX…
  [查看](https://x.com/PrismML/status/2126728561948324210)
- RT @PaulGug: I've tried hard to make Inkling 2 Mini work on my RTX 3080 10GB + 32GB RAM. Unsloth IQ2, Strata, mainline llama.cpp, and now t…
  [查看](https://x.com/PrismML/status/2126552477101437141)
- RT @JoelDeTeves: I've moved the bulk of my production workloads on to a single RTX 3060 running Bonsai-2.5-27B.  4 slots with the fastest s…
  [查看](https://x.com/PrismML/status/2126550802064138422)

### @semianalysis_ | Infra

- UCIe 4.0 teardown: capped at 64GT/s  New 12-col UCIe-S bumps hit 448GB/s/mm (+21%) for an extra substrate layer and 0.05UI  Co-op gets 0.3pJ/b by killing interop  UCIe.mem for cHBM: the 2.5TB/s/mm headline is 1.2TB/s/mm of reads at 0.64pJ/b, poison-only RAS  HBM goes custom PHY https://t.co/Ix2rmf3cJJ
  [查看](https://x.com/SemiAnalysis_/status/2126783461297987891)
- 🚨🚨🚨RIVALRY DAY HAS ARRIVED 🚨🚨🚨  The last time Ohio State beat Michigan in Columbus:  OpenAI was a nonprofit where Dario worked on safety NVIDIA’s market cap was $90B The SOTA LLM was BERT EUV wasn’t in volume production at TSMC  Today, in honor of The Game, we highlight Wolverines and Buckeyes who have played a central role in the history of our industry. (1/7)🧵
  [查看](https://x.com/SemiAnalysis_/status/2126727775897653646)
- Chinese semicap revenue growth slowed in 3Q26. We don’t think demand did. Piotech’s new orders more than doubled YoY through 3Q. ACMR Shanghai’s backlog reached RMB17.1B as of Sep-26, up 88% YoY and 2.3x its trailing-four-quarter revenue. (1/3)🧵 https://t.co/Hh7sRjhd9G
  [查看](https://x.com/SemiAnalysis_/status/2126708546192507107)
- https://t.co/y9pDziIbDf https://t.co/x8L585SzHj
  [查看](https://x.com/SemiAnalysis_/status/2126526610413146519)
- BENCHMAXXING ALERT🚨: @Kimi_Moonshot K3.1 is #1 of 169 on Terminal-Bench 4.1 (68.2%).  On GDPx, our private benchmark, it falls to #16 of 26 at 6.3%, behind Qwen 4 Max.  Public benches are easy to sloptimize for. Private expert tasks are not. https://t.co/TyWurk3GmM
  [查看](https://x.com/SemiAnalysis_/status/2126488849090060483)

### @theturingpost | Research

- RT @TheTuringPost: GLM-5.4 is a good case study in how Looped Transformers can work at 750B scale.  Here's the recipe:  1. First, @Zai_org…
  [查看](https://x.com/TheTuringPost/status/2126803446246649963)
- RT @TheTuringPost: People didn’t believe me when I said that the Google’s great cleanse - when Jeff Dean left and Demis Hassabis stepped ba…
  [查看](https://x.com/TheTuringPost/status/2126797758833045758)
- RT @TheTuringPost: I canceled my Claude subscription awhile ago and now happily driving Neon and ChatGPT. Combined, these models are just e…
  [查看](https://x.com/TheTuringPost/status/2126778030051786757)
- People didn’t believe me when I said that the Google’s great cleanse - when Jeff Dean left and Demis Hassabis stepped back from running Google DeepMind - would be good for Google. As it turned out: it was. @koraykv team is crushing it   https://t.co/FJjjtBBSHR
  [查看](https://x.com/TheTuringPost/status/2126751451342848116)
- I canceled my Claude subscription awhile ago and now happily driving Neon and ChatGPT. Combined, these models are just everything you might need.
  [查看](https://x.com/TheTuringPost/status/2126749113190408354)
- GLM-5.4 is a good case study in how Looped Transformers can work at 750B scale.  Here's the recipe:  1. First, @Zai_org took the pretrained GLM-5 base and turned it into a looped model through continued training.  2. Then they looped the middle of the stack. Layers 1–26 run once, 27–54 run twice with shared weights, and 55–78 run once. That's 106 layer passes per token from 78 layers of weights.  ...
  [查看](https://x.com/TheTuringPost/status/2126666782052319405)
- Very well put. Without understanding what AI, as a technology, actually is, how can we make it safer?   Michael Nielsen's book is how a lot of people first understood backprop. Many of them now work on interpretability and safety. Taking down the explanations doesn't slow the labs. It just makes it harder for everyone else to follow what they're building.
  [查看](https://x.com/TheTuringPost/status/2126657975129444544)

## 👤 研究者动态（27条）

### @alexolegimas [Google DeepMind] | Research

- RT @jasonfurman: And the much anticipated (at least by me) 4th installment of my series on the consequences of an AI bubble bursting is now…
  [查看](https://x.com/alexolegimas/status/2126794245185126655)
- RT @sebkrier: Used Neon to control Bryce3D and add me to the Warp Record 'Artificial Intelligence' 1992 album cover. https://t.co/swtQqbnUzd
  [查看](https://x.com/alexolegimas/status/2126787988793282631)
- I don’t know what this is but looks bad
  [查看](https://x.com/alexolegimas/status/2126783784775270772)
- RT @GavinSBaker: The most important assumption in the SALP letter is that RSI creates an oligopoly at the frontier with real pricing power.…
  [查看](https://x.com/alexolegimas/status/2126769722075091006)
- RT @Dr_Atoosa: I think "AI handoverism" can best be analyzed by "agentic profiles." A rigorous concept @IasonGabriel and I published in a @…
  [查看](https://x.com/alexolegimas/status/2126741520745484771)
- RT @finmoorhouse: I think it's easy to underrate the extent to which smart people working in AI (including decision-makers at AI companies)…
  [查看](https://x.com/alexolegimas/status/2126735702813815246)
- RT @nberpubs: Automation drove past US growth by replacing slowly-improving humans with rapidly-improving machines on more tasks. With AI,…
  [查看](https://x.com/alexolegimas/status/2126719138328629382)
- RT @erikbryn: In 1945, Friedrich Hayek argued that the knowledge needed to run an economy is inherently decentralized among millions of peo…
  [查看](https://x.com/alexolegimas/status/2126718175240982892)
- RT @JesusFerna7026: @alexolegimas Thanks!  From my paper with Dario: https://t.co/UT1odsG0Rs
  [查看](https://x.com/alexolegimas/status/2126716636858364188)
- Worth reading this in full. Yes it is framed around academic papers and verification, but the insights are much broader—to AI agent delegation more generally.   One of the biggest questions we will be facing is who will be held liable for agentic misbehavior, what inferences will we draw from delegating decisions vs not, etc. All of this is the realm of mechanism design and game theory.
  [查看](https://x.com/alexolegimas/status/2126711547984540005)

### @demishassabis [Isomorphic Labs / Google DeepMind] | Research

- Yes, as we discussed, I think a 'hall monitor'-type AI would be very useful in the mix to help keep track of an AI/SI swarm and to ensure it stays within bounds.
  [查看](https://x.com/demishassabis/status/2126802664591958209)
- RT @dhh: This has held up all week, so now Neon is my default driver for anything to do with systems work and optimization. It's the first…
  [查看](https://x.com/demishassabis/status/2126547090897543250)

### @gklambauer | Research

- RT @badlogicgames: recommended reading. again by @michael_nielsen first time i saw the phrase "external alignement". read it in full, it is…
  [查看](https://x.com/gklambauer/status/2126568375891456480)
- I have never published my Deep Learning and Neural Networks lecture notes with 300+ pages and explicitly disallowed students to upload them to such third parties ...   However, I think most of these ML books have already ended up as training data, and cannot be removed anymore
  [查看](https://x.com/gklambauer/status/2126567654819279263)
- RT @michael_nielsen: I took down my old book on neural nets: https://t.co/bISCsIZe6g https://t.co/WBXNa6Hnia
  [查看](https://x.com/gklambauer/status/2126565643180785714)

### @peterj_walker | App

- Effective price per token (meaning what ppl actually paid) has fallen 83% so far this year.   It’s mostly a story of much improved cache (thx to agentic work) and swapping in cheaper open-weight models.
  [查看](https://x.com/PeterJ_Walker/status/2126693485944377617)

### @steipete [OpenClaw] | Application

- RT @_lyraaaa_: adversarial images are fun this one targets a specific neuron in inkling2mini https://t.co/4XygpvPh2f
  [查看](https://x.com/steipete/status/2126802295262482843)
- RT @kepano: The files are editable! https://t.co/PxNS8wN5gi
  [查看](https://x.com/steipete/status/2126801589335884026)
- RT @dvassallo: If you can’t understand why Amazon is banning AI agents, Amazon is basically an ad company: https://t.co/hqiMVY7Hdr
  [查看](https://x.com/steipete/status/2126772987374498182)
- RT @thdxr: we are in a stupid phase where companies are trying too hard to keep you safe when using agents  for example the official gmail…
  [查看](https://x.com/steipete/status/2126756931826270209)

### @swyx [AI社区] | App

- Why labs DON'T usually have an exclusivity clause when buying data from rl env vendors — big surprise moment for me personally chatting with @gabegreenberg https://t.co/eWwNJ73pYB
  [查看](https://x.com/swyx/status/2126727822316376312)
- theres a lot of disingenuous/wishful thinking on “open catching up to closed” and more recently have heard that a few top open models are benchmaxxed (rank much lower on any private eval)  this pretrain pplx estimate probably better reflects reality at least from a pretrain perspective.   the good news - open models eventually get there! only 1.5 year behind!  the bad news - best model rn is opus ...
  [查看](https://x.com/swyx/status/2126643285443919993)
- worthwhile talk on whats going on with the neolab reinventions https://t.co/OHtWw6m1Vp
  [查看](https://x.com/swyx/status/2126528882262348003)

### @ylecun [NYU] | Research

- RT @context_maxxer: This is f*cking insane.  6 million people read that Claude secretly sabotages your work. Last night Anthropic admitted…
  [查看](https://x.com/ylecun/status/2126657760682991854)
- RT @burkov: The idea that LLM-based AI can become the kind of AI we usually see in sci-fi movies, and therefore is a threat to humanity, is…
  [查看](https://x.com/ylecun/status/2126653226606874817)
- RT @beffjezos: Anthropic: - burns books, sells you token - funds Dems to destroy enemies - coup'd Jensen - sabotages ML research of users -…
  [查看](https://x.com/ylecun/status/2126652371874816413)
- RT @Cloud2005n: 过去几个月，OpenAI 和 Anthropic 天天跑去华盛顿哭诉中国实验室搞“模型蒸馏攻击”——Anthropic 甚至晒出自己端掉了 24,000 个违规账号组成的“九头蛇集群”，连阿里都被点名扯进 5,000 个账号的风波。结果两小时前，…
  [查看](https://x.com/ylecun/status/2126648566542221574)
