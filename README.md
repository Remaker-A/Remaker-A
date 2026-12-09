# 我是 Max，做 Agent 产品和工具

我关心两个问题：工具没找到时，Agent 下一步该做什么？它说「完成了」，怎么知道真的完成了？这里有几个可以直接看实现的项目。

| 项目 | 我在解决什么 | 建议从这里看 |
| --- | --- | --- |
| [DeepSeek Harness · Reflect 复盘插件](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/.agents/notes/implemented/feature/2026-08-20-reflect-mode.zh.md) | 我们在框架的 fork 上加了 `/reflect`。只读子 Agent 从历史会话中找出带依据的建议，由用户决定哪些值得保存成 Skill。 | [复盘工具](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/tool-reflect/src/index.ts#L372-L429) · [保存前的用户确认](https://github.com/Remaker-A/deepseek-harness/blob/af9d07056c9876c8890a93070dde5e79a9483ae6/packages/reflect/reflect-learning/src/index.ts#L196-L232) |
| [OpenClaw 插件管理器](https://github.com/Remaker-A/Openclaw-plugin-manager-) | 把技能检查、插件搜索和安装做成 MCP 工具。除了本地目录，还能从 GitHub 和 npm 找插件。 | [搜索工具的实现](https://github.com/Remaker-A/Openclaw-plugin-manager-/blob/main/src/tools/search-market.ts) |
| [AGENIX · Agent 场景评测](https://github.com/Remaker-A/AGENIX) | 在模拟行程改签中，检查 Agent 有没有先查行程、过境签和行李限制，再选对路线。沙箱重放工具调用，按过程和最终状态判分。 | [一条完整的改签用例](https://github.com/Remaker-A/AGENIX/blob/main/engine/tasks/generated/_bridge/u2_trip_replan__medium__s100000.json) |
| [FirstAid Copilot](https://github.com/Remaker-A/first-aid-co-pilot) | 离线急救引导原型：规则状态机推进步骤，端侧模型异步补充提示。 | [Android 源码](https://github.com/Remaker-A/first-aid-co-pilot/tree/main/android) |
| [Multi-Agent 视频创作平台](https://github.com/Remaker-A/Cognitive-Multi-VideoAgent-) | 48 小时黑客松原型。导演 Agent 把任务分给编剧、分镜和美术，让各阶段的产出接得起来。 | [仓库与演示入口](https://github.com/Remaker-A/Cognitive-Multi-VideoAgent-#readme) |

[个人作品集](https://remaker-a.github.io/bymax-site/) 还有 [Tapnow 客服 Agent 的上线复盘](https://remaker-a.github.io/bymax-site/work/tapnow-cs-agent/) 和 [PEARL 的研究设计](https://remaker-a.github.io/zh/)。我也参与过 [双臂机器人的语音链路](https://github.com/Remaker-A/CyberPartner/tree/main/scripts) 和 [余光桌面宠物团队项目](https://github.com/Remaker-A/RedHeckson--)。
