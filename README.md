# amb（Antigravity 破局版）

一个专为 **Antigravity** 重构的打破常规与反平庸元技能，基于 Felix Rieseberg 原文 [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) 从头编写。

相比 `main` 分支（偏 Claude Code 需求风控与弹窗澄清），`antigravity` 分支做了四项核心重构：

1. **还原原文最锋利的四把破局武器**：
   - **George Dantzig 破局探底**：把“当时觉得不可思议、没人试过、但不违反物理”的目标当普通作业来解，撞物理墙而不是心理墙；
   - **换真工具，不换词藻**：强制动用终端、脚本、仿真、数据工具与浏览器，拒绝“专家黑话 + Markdown 表格”；
   - **真派独立红队子代理**：接入 Antigravity 原生 `invoke_subagent`，派独立反方只看成品和原始材料拆台找漏洞；
   - **外部裁判闭环（Outside Judge）**：先校准尺子再跑外部验证，禁止 AI 自己给自己打分。
2. **「防圣旨」铁律（适配非从业者与替人代办场景）**：
   - 砍掉连环弹窗问卷地狱（默认不弹窗，仅极端方向分叉最多 1 轮 `ask_question`）；
   - 严格区分「一手硬约束」「用户不确定的软假设」「AI 补的行规默认」，绝不把用户随口猜测当圣旨硬执行，并赋予 AI 带证据反向纠偏的义务；
   - 未知项在第三方脑子里时，直接附 **3~5 句可复制转发给甲方的大白话确认清单**。
3. **显式触发，零干扰日常开发**：
   - 仅在消息以 `/amb`、`/amb-moonshot`、`/amb-push` 开头，或明确要求「用 amb / 打破常规 / 反平庸」时激活，不污染常规修 bug、写业务代码。

## 三种用法

- **`/amb <想法>`**：只做只读调研并交出升级改写稿（锁「目标 / 边界 / 外部通过标准」，不锁方法）+ 必要时附可转发需求方的确认清单；你回复「执行」后才动手。
- **`/amb-moonshot <想法>`**：激进破局模式，直接拿真实工具与实验去撞看起来不可思议的目标，带着实测结果与（必要时的）保底对照路径回来。
- **`/amb-push`**：对刚交出的成品派独立红队揪出最平庸的三处并推翻重做；若刚交出的是改写稿，则做挑错与减重。

详见 [skills/amb/SKILL.md](skills/amb/SKILL.md)。

## 在 Antigravity 中安装

将 `skills/amb` 复制到你的全局 skills 目录（Windows 通常为 `C:\Users\<用户名>\.agents\skills\amb`，macOS/Linux 为 `~/.agents/skills/amb`），或放到单个项目的 `.agents/skills/amb` 即可生效。
