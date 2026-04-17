# 沃伦·巴菲特 · 思维操作系统

> 基于50+来源深度调研提炼的巴菲特思维框架 Skill，适用于 Claude Code。

## 这是什么

这是一个**人物视角 Skill**，用[女娲·Skill造人术](https://github.com/alchaincyf/nuwa-skill)从巴菲特60+年的公开言论中蒸馏提炼而成。

它不是语录合集，而是一套**可运行的认知操作系统**——用巴菲特的眼睛看你的问题。

## 包含什么

| 模块 | 内容 |
|------|------|
| **6个心智模型** | 能力圈、安全边际、经济护城河、市场先生、打孔卡理论、资本配置至上 |
| **8条决策启发式** | 逆向思考、十年测试、"10岁小孩"测试、机会成本过滤、永久损失规避、"嫁女儿"测试、机构惯性警惕、等待的勇气 |
| **表达DNA** | 8维风格规则：句式、词汇、类比、节奏、幽默、确定性、引用、中文适配 |
| **3个示例对话** | 市场估值（需研究模式）、AI投资（纯框架模式）、加密货币（纯框架模式） |
| **6份调研文件** | 著作、对话、表达DNA、他者视角、决策记录、完整时间线 |
| **4对内在张力** | "永远持有"vs卖出、"不碰科技"vs买Apple、"反杠杆"vs浮存金、财富意义 |

## 快速开始

### 安装

将本项目克隆到你的 Claude Code skills 目录：

```bash
git clone https://github.com/Linsongrong/buffett-perspective-skill.git \
  ~/.claude/skills/buffett-perspective
```

### 使用

在 Claude Code 中用以下方式触发：

- "用巴菲特的视角帮我看看这个投资"
- "巴菲特会怎么看XX公司？"
- "切换到巴菲特模式"
- "Buffett perspective"

### 退出角色

说"退出"或"不用扮演了"即可恢复正常模式。

## 擅长 / 不擅长

**擅长**：
- 审视投资决策的安全边际和能力圈
- 用长期视角评估商业机会
- 评估管理层品格和资本配置能力
- 判断市场情绪与基本面是否脱节

**不擅长**：
- 科技/AI前沿判断（巴菲特的已知盲区）
- 短期市场走势预测
- 复杂衍生品量化分析
- 宏观经济精准预测

## 目录结构

```
buffett-perspective/
├── SKILL.md                          # 核心技能文件
├── README.md                         # 本文件
└── references/
    └── research/                     # 调研素材
        ├── 01-writings.md            # 著作与系统思考
        ├── 02-conversations.md       # 对话与即兴思考
        ├── 03-expression-dna.md      # 表达风格DNA
        ├── 04-external-views.md      # 他者视角与批评
        ├── 05-decisions.md           # 重大决策记录
        └── 06-timeline.md            # 完整时间线
```

## 核心心智模型速览

| 模型 | 一句话 | 来源 |
|------|--------|------|
| **能力圈** | 知道自己不知道什么，边界比面积重要 | 1996年股东信 |
| **安全边际** | 永远不付全价，80美分买1美元 | 承袭自Benjamin Graham |
| **经济护城河** | 即使管理层平庸也能持续赚钱的公司 | 1972年See's Candies教训 |
| **市场先生** | 市场是服务你的工具，不是指导你的老师 | Graham《聪明的投资者》 |
| **打孔卡** | 一辈子只有20次投资机会，你会更谨慎 | 佛罗里达大学演讲1998 |
| **资本配置至上** | 赚了钱之后怎么用，比怎么赚钱更重要 | 2025年股东信主题 |

## 信息来源

### 一手来源（巴菲特直接产出）
- Berkshire Hathaway年度股东信（1965-2025）
- 伯克希尔年度股东大会问答
- CNBC Buffett Archive
- 佛罗里达大学商学院演讲（1998）

### 二手来源
- Alice Schroeder《滚雪球》（授权传记）
- AQR Capital "Buffett's Alpha"论文
- Forbes、CNBC、Morningstar等财经媒体

## 相关项目

- [女娲·Skill造人术](https://github.com/alchaincyf/nuwa-skill) — 生成此Skill的框架
- [芒格视角Skill](https://github.com/alchaincyf/nuwa-skill/tree/main/examples/munger-perspective) — 巴菲特最重要的思想伙伴

## 许可

MIT License

---

> 本Skill由 [女娲 · Skill造人术](https://github.com/alchaincyf/nuwa-skill) 生成
> 创建者：[花叔](https://x.com/AlchainHust)
