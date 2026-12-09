# 我是 Max，做 Agent 产品和工具

我关心两个问题：工具没找到时，Agent 下一步该做什么？它说「完成了」，怎么知道真的完成了？这里有几个可以直接看实现的项目。

| 项目 | 我在解决什么 | 建议从这里看 |
| --- | --- | --- |
| [DeepSeek Harness · Reflect 复盘插件](https://github.com/Remaker-A/Remaker-A/blob/main/projects/deepseek-harness-reflect.md) | 基于 DeepSeek Harness 的公开扩展 API，独立设计并开发会话复盘插件。用户可让 Agent 按反馈重新总结，再逐条决定哪些经验写成 Skill。 | [反馈后继续复盘](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-mode/src/index.ts#L388-L435) · [实现提交](https://github.com/Remaker-A/deepseek-harness/commit/af9d07056c9876c8890a93070dde5e79a9483ae6) |
| [FirstAid Copilot · 端侧离线急救 Agent](https://github.com/Remaker-A/Remaker-A/blob/main/projects/firstaid-copilot.md) | 我主导产品、架构与主要软件开发。端侧模型理解口语，规则和用户确认决定流程是否推进，避免把“要不要打 120？”记成“已经呼叫”。 | [iOS 演示说明](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/docs/iOS_Gemma_Demo_Runbook.md) · [双端源码](https://github.com/Remaker-A/first-aid-co-pilot/tree/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f) |
| [OpenClaw 插件管理器](https://github.com/Remaker-A/Openclaw-plugin-manager-) | 把技能检查、插件搜索和安装做成 MCP 工具。除了本地目录，还能从 GitHub 和 npm 找插件。 | [搜索工具的实现](https://github.com/Remaker-A/Openclaw-plugin-manager-/blob/main/src/tools/search-market.ts) |
| [AGENIX · Agent 场景评测](https://github.com/Remaker-A/AGENIX) | 在模拟行程改签中，检查 Agent 有没有先查行程、过境签和行李限制，再选对路线。沙箱重放工具调用，按过程和最终状态判分。 | [一条完整的改签用例](https://github.com/Remaker-A/AGENIX/blob/main/engine/tasks/generated/_bridge/u2_trip_replan__medium__s100000.json) |
| [Multi-Agent 视频创作平台](https://github.com/Remaker-A/Cognitive-Multi-VideoAgent-) | 48 小时黑客松原型。导演 Agent 把任务分给编剧、分镜和美术，让各阶段的产出接得起来。 | [仓库与演示入口](https://github.com/Remaker-A/Cognitive-Multi-VideoAgent-#readme) |

[个人作品集](https://remaker-a.github.io/bymax-site/) 还有 [Tapnow 客服 Agent 的上线复盘](https://remaker-a.github.io/bymax-site/work/tapnow-cs-agent/) 和 [PEARL 的研究设计](https://remaker-a.github.io/zh/)。我也参与过 [双臂机器人的语音链路](https://github.com/Remaker-A/CyberPartner/tree/main/scripts) 和 [余光桌面宠物团队项目](https://github.com/Remaker-A/RedHeckson--)。
