# Reflect：让 Agent 从过去的会话中学到值得保留的经验

**DeepSeek Harness 会话复盘插件｜个人项目 · 2026.08**  
我基于 DeepSeek Harness 的公开扩展 API，独立设计并开发了 Reflect 会话复盘插件。用户可以让 Agent 按反馈重新总结，并逐条决定哪些经验写成 Skill。实现位于 DeepSeek Harness 的[个人 fork · reflect 分支](https://github.com/Remaker-A/deepseek-harness/tree/reflect)，可以直接看[完整提交](https://github.com/Remaker-A/deepseek-harness/commit/af9d07056c9876c8890a93070dde5e79a9483ae6)。

做 Agent Evolution 时，我关心的是：一个 Agent 已经成功做过一件事，或者已经被人纠正过一次，下一次能不能用上这段经验？Reflect 是我为这个问题做的一个插件。设计时最难取舍的是谁来决定什么值得记住：模型能从历史里找线索，却也可能把一次任务的特例写成以后都要遵守的规则。

## 用户怎样用

1. **带着问题回看。** 用户输入 `/reflect`，可一并说明想复盘什么。只读子 Agent 分头检查过去的会话，带回建议和对应依据。主 Agent 汇总相同建议；有子任务未能完成时，工具会标出部分结果和原因。
2. **先看这次总结说得对不对。** 用户阅读总结，重点跑偏时可以选择 `Keep reflecting`，也可以写下哪段证据被漏掉。反馈回到 Agent，本次复盘保持开启。选择 `Approve` 才会结束这次审阅；这一步不写入 Skill。
3. **再决定哪条值得下次用。** 当 Agent 提议把一条经验存成 Skill，界面会展示它的具体正文。用户选 `Save skill` 才会写文件；选 `Skip`、只给修改意见或关闭审阅，都不会写入。保存时另记**这次写入**所属的会话和事件序号，和建议引用的历史依据是两回事。

**一个例子（交互示意）。** 假设 Agent 把“上一次修页面时重新装依赖才解决问题”总结成“以后改页面前都先重装依赖”。用户可以指出：“当时只有锁文件变动才需要重装，请按这个条件再总结。”即使修改后的总结准确，用户仍然可以跳过保存，因为这未必值得成为以后每个任务都要遵守的规则。

## 怎样检查

| 想看什么 | 实现与测试 |
| --- | --- |
| 子 Agent 能读什么、怎样分工 | [只读工具列表](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/tool-reflect/src/index.ts#L28-L44) · [会话切分、结果合并和失败记录](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/tool-reflect/src/index.ts#L372-L445) |
| 用户要求再总结时会发生什么 | [总结的审阅与反馈](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-mode/src/index.ts#L388-L435) · [有反馈和无反馈的用例](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-mode/tests/reflect-mode.spec.ts#L927-L948) |
| 保存与跳过的区别 | [逐条审批](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-learning/src/index.ts#L196-L232) · [写入和记录](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-learning/src/index.ts#L264-L277) · [跳过、只提修改意见均不写入的用例](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-learning/tests/reflect-learning.spec.ts#L270-L290) |

2026-12-09 在[该实现提交](https://github.com/Remaker-A/deepseek-harness/commit/af9d07056c9876c8890a93070dde5e79a9483ae6)上运行了 `reflect-mode`、`tool-reflect`、`reflect-learning` 三组仓库自带测试：**7 个测试文件，155 项通过**。其中 Agent 循环集成测试使用脚本模拟模型响应；结果验证插件行为，不衡量真实模型总结得好不好。

还没有数据表明保存 Skill 能提高后续任务成功率。下一步想用两类任务做对照：一类与旧经验的适用条件相同，另一类只改一个关键条件。比较有无 Skill 时 Agent 是否少犯同样的错，以及遇到例外时会不会生搬硬套。
