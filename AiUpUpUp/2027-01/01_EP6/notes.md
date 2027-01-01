# EP6 信息

- 节目：AiUpUpUp（show 05CbNCCD3Q9sCtxxCKXSJF）
- 标题：AiUp | 四个人60天训出2.66万亿参数，River-1把大模型门槛打下来
- 计划发布：2027-01-01 20:00（Asia/Hong_Kong），Season 1 Episode 6，explicit No，promotional No
- 声音：avocado_v2:MAI_03_zh_cn_033d776d
- 成片：9 分 13 秒，48kHz/192kbps，-15.32 LUFS，真峰值 -1.06dB

## 简介

四个人、约六十天，训出总参数 2.66 万亿的 River-1-Base：每 token 只激活 52.8B，50.4 倍稀疏，原生 1M 上下文，权重开源。这一期拆稀疏架构、样本效率与硬件效率如何相乘，也把自测未复跑、纯基座非产品、部署仍是机架级三条边界说清。Ai 之旅，一路 UpUpUp。[EP6]

## 来源

- https://river.ai/river-1-base （2026-12-31 发布；2.66T 总参数、52.8B 激活、50.4× 稀疏、每层 1536 专家激活 16、原生 1M 上下文、15.42T tokens、2304 张 GB300、57.3% MFU、97.7% goodput、约 138 万 GPU 小时、示例价约 750 万美元、4 人约 60 天、自研 Cork 与 RuCCL、开源许可仅要求衍生模型名保留 River）
- 口径边界：成绩为 River 自测、无独立复跑；SWE-bench 为 232 题子集（59.91% vs DeepSeek-V4-Pro-Base 44.40%）；纯基座需后训练；前 20 层 25.5% 单元休眠；闭卷 trivia 与非英语召回弱于 DeepSeek-V4-Pro-Base；成本不含薪资、数据与前期实验；部署仍是机架级。

- Spotify 单集：https://open.spotify.com/episode/2azpFtocrnK2VGOLXOcO0C
