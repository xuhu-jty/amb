# amb

一个跨 **Antigravity / DHS / Claude Code** 通用的打破常规与反平庸元技能，基于 Felix Rieseberg《[*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)》重构。

## 核心特点

1. **把原文最锋利的四把破局武器落成硬动作**：
   - **高度与做减法**：先排查是不是根本不该靠造工具解决，踩稳刹车的同时给出击穿商业或工程命门的破局机制；
   - **换真工具，不换词藻**：强制动用终端、脚本、日志、仿真与浏览器实地核验，拒绝“专家黑话 + Markdown 表格”；
   - **真派独立红队子代理**：用独立子代理只看成品与原始材料拆台找漏洞，不做文字 Cosplay；
   - **外部裁判闭环 + 刹车自检**：先校准尺子再跑客观验证，禁止 AI 自己给自己打分。
2. **「防圣旨」铁律（适配非从业者与替人代办场景）**：
   - 默认不连环弹窗卡流程；
   - 严格区分一手硬约束、用户不确定的软假设与行规默认，绝不把随口猜测当圣旨硬执行；
   - 明显违规或伤根基的设想直接带证据喊停劝退，不出成选择题甩锅给外行；
   - 答案在第三方脑子里时，直接附 **3~5 句可直接复制转发的大白话确认清单**；
   - 内部方法论留在 AI 脑子里，对用户一律讲人话。
3. **显式触发，零干扰日常开发**：
   - 仅在消息以 `/amb`、`/amb-moonshot`、`/amb-push` 开头、明确要求升级/反平庸，或被其他流程（如 `dsh-crew` 阶段 1）显式调用时激活。

## 三种用法

- **`/amb <想法>`**：只做只读调研并交出升级需求稿（锁「要做成什么样 / 不能踩的底线 / 怎么客观证明真做成了」，不锁方法）+ 必要时附可转发需求方的确认清单；确认后才动手。
- **`/amb-moonshot <想法>`**：George Dantzig 激进破局模式，直接拿真实工具与实验去撞看起来不可思议、但不违反物理的目标。
- **`/amb-push`**：对刚交出的成品派独立红队揪出最平庸的三处推翻重做；若刚交出的是改写稿，则做挑错与减重。

详见 [skills/amb/SKILL.md](skills/amb/SKILL.md)。

## 安装

- **Antigravity**：将 `skills/amb` 复制到 `~/.agents/skills/amb`（Windows 为 `C:\Users\<用户名>\.agents\skills\amb`）或项目 `.agents/skills/amb`。
- **DHS**：将 `skills/amb` 复制到 `~/.dsh/skills/amb`。
- **Claude Code**：
  ```
  /plugin marketplace add xuhu-jty/amb
  /plugin install amb@amb
  ```
  或将 `skills/amb` 复制到 `~/.claude/skills/amb`。
