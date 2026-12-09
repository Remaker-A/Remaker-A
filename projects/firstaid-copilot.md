# FirstAid Copilot：让端侧 Agent 听懂提问，但不把提问当成事实

**Gemma 4 开发者大赛 · Edge AI 赛道冠军｜团队项目，我主导产品、架构与主要软件开发。**

FirstAid Copilot 是面向成人 CPR 场景的离线急救辅助原型。普通人腾不出手一直看屏幕；试用中我们也发现，手机平放时，摄像头不一定看得全施救动作。因此我们把语音放在前面，让摄像头在视角合适时提供额外信息。此前的 Android、iOS 原型均做过真机断网流程验证。

[Android 源码](https://github.com/Remaker-A/first-aid-co-pilot/tree/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/android) · [iOS 源码](https://github.com/Remaker-A/first-aid-co-pilot/tree/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/ios) · [iOS 演示步骤与运行条件](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/docs/iOS_Gemma_Demo_Runbook.md) · [12 月 9 日公开提交](https://github.com/Remaker-A/first-aid-co-pilot/commit/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f)

## 怎样区分提问和确认

用户问“要不要打 120？”时，界面应当回应这句话，但不能把会话状态更新为“已经呼叫”。换成“和 120 那边已经保持通话了”，如果这句话是端侧模型识别出来的，界面先让用户确认；“继续”不算确认。前者是一个问题，后者是模型对一条现场事实的理解，二者需要不同的产品行为。

可以分别看[提问的语音路由用例](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/conformance/cases/routing_ask_emergency_call_should_we_call.json)、[提问不会推进当前步骤的用例](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/conformance/cases/ask_emergency_call_does_not_advance_s5.json)、[用户确认与候选过期的测试](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/ios/Packages/FirstAidLive/Tests/FirstAidLiveCoreTests/GemmaConfirmationPolicyTests.swift#L5-L36)。

## iOS 版本把哪些工作交给 Gemma

**理解当前阶段的口语、补充回答、改写由规则触发的提醒、根据既有报告生成口头摘要**，这四项任务共用一个端侧 Gemma 模型。调度器按优先级安排任务。按压等时效敏感环节不等待模型；处于哪个阶段、能执行什么动作，由规则状态机决定。交接时先按会话事件生成结构化报告，模型的口头摘要是单独的补充。可查看[同一模型和调度器的接入代码](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/ios/FirstAidCopilotApp/FirstAidCopilotApp/GemmaNluSetup.swift#L122-L156)。

[语言评测集](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/knowledge/gemma_stage_nlu_corpus.json)覆盖 **7 个阶段，每阶段 20 条，共 140 条中文口语用例**，包括否定、改口、转述和跨阶段表达。[一致性用例](https://github.com/Remaker-A/first-aid-co-pilot/blob/3cd6e13b65d54a94a15ede8e58f8d5da73452a2f/conformance/manifest.json)另行检查给定输入应如何路由、能否推进流程，以及允许执行哪些动作。这两套数据分别检查语言理解和流程行为。

## 复核了什么

2026 年 12 月 9 日，从上述公开提交在 macOS 运行了三组测试：Swift 的 FirstAidCore **253 项通过**；所选语音确认、意图写回与回合策略测试 **29 项通过**；Node 参考实现的一致性测试 **16 项通过**。这些数字是软件测试结果，140 条是语料规模，均不代表模型准确率或临床效果。

普通 iOS 构建默认不开启 Gemma 增强；GemmaDemo 需要另备模型和 LiteRT-LM 二进制。此次未在 iPhone 上重跑这一配置，演示文档中的准确率、延迟门槛不作为实测结果。
