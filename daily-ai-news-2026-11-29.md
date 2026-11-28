## 11月29日 AI 前沿动态

> 自动汇总 | 时间窗口: 24h | 全局精选 15 条

---

## 要点汇总

- 模型前沿：国产芯片训练 285B 大模型：权重与 32 页训练手册公开; GLM-5.4 以循环 Transformer 扩展至 750B：78 层权重执行 106 次层传递
- 产业动态：OpenAI 就商业秘密争议对 Apple 提起反诉; Google 收紧 AI 助手访问 Gmail 与 Workspace 数据的方式; 河套学院与华为 GTS 探索 Agent 自主优化昇腾 Kernel
- 算力追踪：报道称受限版 Nvidia Blackwell 芯片被安装于上海数据中心; 中国半导体设备收入增速放缓，订单与积压仍保持增长; UCIe 4.0 拆解：传输上限 64GT/s，新版 12 列 UCIe-S 带宽达 448GB/s/mm
- 初创&融资：具身智能融资热度降温，白泽通境四个月融资近亿元
- 研究关注：黎曼猜想证明通过六项独立检查; GOLD-SLAM：融合全向激光雷达深度与高斯泼溅，提升几何精度并支持无人机在线运行; ProxyGenBench：用 312 个案例检验视频生成的代理控制、内容补全与多模态绑定
- X讨论：Kimi K3.1 登顶 Terminal-Bench 4.1：169 个模型中得分 68.2%; Carbon 被指以单个提示完成 43 页数学证明; OpenRouter：今年有效每 token 价格下降 83%，主要来自缓存与开源模型分流

---

## 📖 详细参考

### 模型前沿
**国产芯片训练 285B 大模型：权重与 32 页训练手册公开**
- 量子位报道，一项使用 8192 张昇腾芯片训练 285B 大模型的项目公开了模型权重与 32 页训练手册。公开材料覆盖了国产芯片训练千亿参数模型的具体实施过程。
  > 💡 权重和训练手册同步公开，有助于开发者复核训练方案并降低复现门槛，其实际价值仍取决于公开配置能否被更多硬件环境复现。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513535.html)

**GLM-5.4 以循环 Transformer 扩展至 750B：78 层权重执行 106 次层传递**
- GLM-5.4 将预训练的 GLM-5 基座通过继续训练改造为循环模型。模型中第 1 至 26 层执行一次，第 27 至 54 层执行两次并共享权重，第 55 至 78 层执行一次，因此每个 token 共进行 106 次层传递，对应 78 层权重。
  > 💡 GLM-5.4 展示了大模型通过共享权重和重复执行中间层来扩展计算路径的方案。其核心取舍在于以额外层传递换取计算深度，但现有证据未提供训练成本、推理吞吐或质量提升幅度。
   - 来源: [@theturingpost](https://x.com/TheTuringPost/status/2126666782052319405)

### 产业动态
**OpenAI 就商业秘密争议对 Apple 提起反诉**
- 据 Financial Times 报道，OpenAI 已针对 Apple 窃取商业秘密的诉讼提出反诉。OpenAI 在诉状中称，Apple 曾以入职 Cupertino 为条件吸引员工，但员工随后难以离开。Apple 表示，OpenAI 的反诉旨在转移对其自身诉讼实质的注意力，并称 OpenAI 已被命令停止使用 Apple 的机密信息。
  > 💡 双方围绕员工流动与机密信息使用的诉讼仍处于早期阶段，后续争议将取决于法院对相关主张和证据的审理。
   - 来源: [Daring Fireball](https://www.ft.com/content/af599e07-d44c-4068-ab84-6ee3c85551d4?syn-25a6b1a6=1)

**Google 收紧 AI 助手访问 Gmail 与 Workspace 数据的方式**
- Google 宣布对 AI 助手访问 Gmail 及其他 Workspace 应用实施新的控制措施。相关变化将于次年 2 月生效，届时 AI 代理需要通过专用协议访问 Workspace 文件，不再与传统软件共用现有 API。企业客户和开发者认为，这一调整可能增加构建业务数据代理的复杂度。
  > 💡 专用协议将企业数据访问从通用 API 路径中分离，Google 可能借此强化权限治理，但也会提高 AI 代理接入现有业务流程的改造成本。
   - 来源: [The Information](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps)

**河套学院与华为 GTS 探索 Agent 自主优化昇腾 Kernel**
- 深圳河套学院联合华为 GTS AI 团队，从垂域真实训推负载出发，探索让 Agent 自主优化昇腾底层算子。研究源于 GTS 在实际业务中面临的国产算力使用挑战，现有证据未披露具体优化指标。
  > 💡 该方向把 Agent 的代码优化能力直接接入国产算子的实际训推场景，但目前可核验信息仅覆盖研究动机与参与团队，尚不足以判断其性能收益或工程可复用性。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651076822&idx=3&sn=cf2cdb6dd460200c737fd87e239c5f6c&chksm=852562effe532f617f3920637ee2eb8c60c44effc93d61ccbf96c22aae4173bbdb54b627c54d&scene=0&xtrack=1)

### 算力追踪
**报道称受限版 Nvidia Blackwell 芯片被安装于上海数据中心**
- 据 Bloomberg 报道，两家中国企业在一个与 Alice Huang 和 Megaspeed 有关联的上海数据中心安装了 Nvidia Blackwell 芯片。提交给中国监管部门的文件显示，该设施采用 GB300 NVL72 机架，上海硕尧还将相关硬件作为抵押物取得 9600 万元贷款。另一家上海科展则在融资文件中描述了采用 Blackwell 芯片的 GB200 服务器。
  > 💡 监管文件中的序列号和融资披露为受限芯片流向提供了可核验线索，也可能加剧 Nvidia 合规审查与政策执行方面的压力。
   - 来源: [Daring Fireball](https://www.bloomberg.com/news/articles/2026-11-27/nvidia-blackwell-chips-turn-up-at-china-site-tied-to-alice-huang?accessToken=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzb3VyY2UiOiJTdWJzY3JpYmVyR2lmdGVkQXJ0aWNsZSIsImlhdCI6MTc5NTc4ODgyMywiZXhwIjoxNzk2MzkzNjIzLCJhcnRpY2xlSWQiOiJUUDFVMFJUOU5KTFMwMCIsImJjb25uZWN0SWQiOiI3QTcxRTEyQjY2RTM0RkI3ODlCQTA5NEZBQzVGMkE0OSJ9.tcyYBUyKr7A_4Qyf4S69z95uT1ZiyuOyOOZi73bhQ7Q&leadSource=article-gifting)

**中国半导体设备收入增速放缓，订单与积压仍保持增长**
- SemiAnalysis 表示，中国半导体设备行业在 2026 年第三季度的收入增速放缓，但其判断需求并未同步转弱。Piotech 的新订单量截至第三季度同比增至两倍以上，ACMR Shanghai 截至 2026 年 9 月的积压订单达到 171 亿元。ACMR Shanghai 的积压订单同比增长 88%，相当于其过去四个季度收入的 2.3 倍。
  > 💡 收入增速放缓与订单、积压增长并存，表明设备需求可能仍具韧性，但后续表现仍需结合交付和收入确认节奏观察。
   - 来源: [@semianalysis_](https://x.com/SemiAnalysis_/status/2126708546192507107)

**UCIe 4.0 拆解：传输上限 64GT/s，新版 12 列 UCIe-S 带宽达 448GB/s/mm**
- SemiAnalysis 对 UCIe 4.0 的拆解显示，其传输速率为 64GT/s。新版 12 列 UCIe-S 通过增加一层基板并采用 0.05UI 延迟，带宽达到 448GB/s/mm，增幅为 21%。面向定制 HBM 的 UCIe.mem 标称带宽为 2.5TB/s/mm，其中读取带宽为 1.2TB/s/mm，能耗为 0.64pJ/b，并仅提供 poison-only RAS。
  > 💡 UCIe 4.0 的标准上限与新版 12 列实现的带宽提升并存，反映先进封装互连正在通过增加层数与精细时序设计扩展性能；同时，UCIe.mem 的标称值与实际读取值存在明显差异，评估时需要区分峰值与有效吞吐。
   - 来源: [@semianalysis_](https://x.com/SemiAnalysis_/status/2126783461297987891)

### 初创&融资
**具身智能融资热度降温，白泽通境四个月融资近亿元**
- 机器之心称，今年秋季具身智能融资账本明显变薄，单月融资额从上半年月均 150 亿元以上降至刚过 100 亿元。与此同时，一支成立不到半年、由中科大“00 后”团队创办的白泽通境，在四个月内连续完成融资，累计金额接近 1 亿元。现有来源未披露其具体业务、投资方与融资轮次。
  > 💡 行业整体融资收缩与个别早期团队快速融资并存，说明资本仍会集中支持部分具身智能项目，但白泽通境获得认可的业务基础尚无法从现有证据确认。
   - 来源: [机器之心](http://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw%3D%3D&mid=2651076822&idx=1&sn=5fd55da9ad7ea848921603193d83e63f&chksm=8531d705a2189f79597f80dbf6b7a933f169b703ee55696744ae0ae58643aceb677fa22f8272&scene=0&xtrack=1)

### 研究关注
**黎曼猜想证明通过六项独立检查**
- 量子位报道称，最新黎曼猜想证明已通过六种检查。所有检查均通过，但现有证据未说明检查方法、验证机构及证明所采用的完整推导过程。
  > 💡 六项检查全部通过是重要验证进展，但在缺少检查细节、完整证明文本和独立专家复核信息的情况下，尚不能据此确认黎曼猜想已被最终解决。
   - 来源: [量子位](https://www.qbitai.com/2026/11/513484.html)

**GOLD-SLAM：融合全向激光雷达深度与高斯泼溅，提升几何精度并支持无人机在线运行**
- 论文提出 GOLD-SLAM，一套融合高斯泼溅、全向激光雷达深度信息的 SLAM 系统，在球面域中完成跟踪与建图，并利用激光雷达未覆盖区域的视觉特征改进位姿估计。论文同时提出 Depth-Aware Map Extension and Pruning，以处理增量建图中新观测表面覆盖不足和漂浮伪影问题。相较现有全景基线，GOLD-SLAM 的平均 PSNR 提升 5.56 至 9.10 dB，平均 Depth-L1 降低 71.9% 至 83.9%；其 16GB Jetson Orin NX 嵌入式配置可在线运行，但会牺牲重建质量。
  > 💡 GOLD-SLAM 将全向感知、激光雷达深度先验与面向资源受限平台的部署结合起来，对无人机等需要广域建图与定位的场景具有明确工程价值。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.32335)

**ProxyGenBench：用 312 个案例检验视频生成的代理控制、内容补全与多模态绑定**
- 论文提出 ProxyGenBench，用于评估视频生成模型在结构代理引导下的场景控制能力。基准包含来自 60 个场景的 312 个评测案例，覆盖三类场景任务，并控制代理保真度、文本细节和多模态输入等变量。论文使用按案例核验的检查清单评估五个视频生成器，结果显示结构代理能够改善时空控制，但代理细节增多可能伴随内容补全表现下降，较强的结构遵循也不代表多模态条件绑定正确。
  > 💡 该基准揭示了视频生成中结构控制与内容质量之间的权衡，有助于区分模型是否仅机械复现代理，以及能否正确完成缺失内容和多模态语义绑定。
   - 来源: [HuggingFace Daily Papers](https://huggingface.co/papers/2611.34457)

### X讨论
**Kimi K3.1 登顶 Terminal-Bench 4.1：169 个模型中得分 68.2%**
- SemiAnalysis 发布的榜单显示，Kimi K3.1 在 Terminal-Bench 4.1 的 169 个模型中排名第一，得分为 68.2%。在同一机构未公开的 GDPx 榜单中，Kimi K3.1 在 26 个模型中排名第十六，得分为 6.3%，落后于 Qwen 4 Max。
  > 💡 Kimi K3.1 在公开 Terminal-Bench 4.1 上领先，但在私有专家任务 GDPx 上名次明显回落，说明公开榜单成绩不能直接代表复杂专业任务表现。
   - 来源: [@semianalysis_](https://x.com/SemiAnalysis_/status/2126488849090060483)

**Carbon 被指以单个提示完成 43 页数学证明**
- 新智元标题称，Carbon 在一个提示下用 103 分钟提交了一份 43 页证明。现有来源仅提供标题，未说明模型版本、证明题目、验证结果及其他模型未被采用的依据。
  > 💡 该标题呈现出模型在长时数学推理与形式化证明上的潜力，但缺少测试设置和证明核验信息，暂不足以判断其实际突破程度。
   - 来源: [新智元](https://mp.weixin.qq.com/s?__biz=MzI3MTA0MTk1MA%3D%3D&mid=2652745576&idx=3&sn=a49245a39f77280484e491ad288684d2)

**OpenRouter：今年有效每 token 价格下降 83%，主要来自缓存与开源模型分流**
- OpenRouter 称，其今年有效每 token 价格下降了 83%。据其分解，47% 的降幅来自缓存效果改善，原因包括流量更多来自智能体以及缓存机制本身优化；30% 来自工作负载转向价格更低的开放权重模型。不足 1% 的降幅来自模型下调标价。
  > 💡 有效价格下降主要由调用结构、缓存命中和模型组合变化推动，而不是模型厂商普遍降价，反映智能体流量正在改变推理服务的成本结构。
   - 来源: [@openrouter](https://x.com/OpenRouter/status/2126685067229769892)


---
*更新时间: 2026-11-29 06:47*