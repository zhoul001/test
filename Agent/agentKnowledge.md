# opencode和agentscope在本质上是同一种agent处理流程吗？

OpenCode 的 Loop 是一个以“消息日志”为驱动核心的持久化任务队列，而 AgentScope 的 Loop 是一个以“ReAct 推理”为内核、由 Harness 层通过中间件进行工程化增强的认知循环。

## 核心 Loop 结构：while(true) 队列 vs. 分阶段 ReAct

OpenCode 的 Loop 在形式上极其简单，就是一个字面意义上的 while(true) 循环。它的独特之处在于，消息日志本身充当了工作队列（Log-as-Queue）。子 Agent 的生成、上下文压缩等操作，并不是通过复杂的控制流分支实现的，而是作为持久化的“消息部件”存在。循环的每一轮迭代，本质上是从这个日志队列中取出一个待处理项来执行。

相比之下，AgentScope 的 Loop 有更清晰的理论骨架。其核心是标准的 ReAct（推理-行动）循环：模型推理 → 若决定调用工具则执行 → 将结果作为新消息追加 → 再次推理，直到模型给出最终回复。在 Harness 层，这个循环被进一步抽象为五个明确的阶段：Prepare（准备上下文）、Model（模型推理）、Act（执行行动）、Observe（观察结果）、Verify（验证完成度）。

## 循环驱动逻辑：任务消费 vs. 认知收敛

两者 Loop 的驱动哲学截然不同。

OpenCode 的 Loop 由“任务消费”驱动：它的每一轮迭代，都在消费日志队列中的一个任务单元（例如一个待执行的子任务、一个待处理的压缩操作）。循环的推进，本质上是队列被逐步清空的过程。这使得它的 Loop 更像一个工作流引擎，专注于“把待办事项一件件做完”。

AgentScope 的 Loop 由“认知收敛”驱动：它的每一轮迭代，都是模型基于当前上下文进行一次“思考-行动”的认知步骤。循环的推进，依赖于模型判断“信息是否足够、任务是否完成”。它的 Loop 更像一个推理机器，目标是让模型的认识状态从“不确定”逐步收敛到“可交付”。

## 终止条件：自然排空 vs. 显式约束

这是两者 Loop 处理中最直观的差异之一。

| 终止机制 | OpenCode | AgentScope |
| --- | --- | --- |
| 默认行为 | 无默认步数上限（maxSteps 默认为无穷大），循环持续直到队列自然排空或任务完成。 | 有默认迭代上限（maxIters，常见默认值为 10 或 20），达到上限后框架会强制模型基于已有信息进行总结。 |
| 显式停止 | 当最后一轮 Assistant 回复的 finish 原因不是 "tool-calls"，且没有待处理的工具调用时，循环自然退出。 | 模型返回一条不包含工具调用的最终回复，或达到 maxIters 上限，或触发 stopOnReject（工具被拒绝时停止）等配置条件。 |
| 异常处理 | 设有 DOOM_LOOP_THRESHOLD（默认为 3）。如果连续 3 次出现字节完全相同的工具调用，会触发一次权限询问，由用户决定是否中止，而非框架自动中断。 | 通过 maxIters 硬性限制来防止无限推理循环，这是一种框架层面的安全网。 |

## 状态与恢复：事件溯源 vs. 调用无状态

Loop 如何管理状态，决定了其故障恢复能力。

OpenCode 是“事件溯源”的：它的会话被建模为一个持久化的事件聚合体。每个工具调用、每段文本输出，在发生前或结束后都会被持久化为事件。因此，它的 Loop 天然可恢复——进程重启后，只需从持久化的事件日志中重放即可恢复循环状态。其 Loop 的可恢复性来自于外部持久化存储。

AgentScope 的 ReActAgent 在调用之间是“无状态”的：它不持有“当前执行到第几步”的进度状态，进度只存在于单次 call 的上下文中。跨调用的状态恢复，依赖于 AgentStateStore 这一外部组件。Harness 层会在每次 call 结束时自动保存状态快照，并在下次调用时自动加载。它的 Loop 本身是“无状态”的，状态管理被外置了。

## 扩展机制：队列插槽 vs. 中间件钩子

两者扩展 Loop 能力的方式，也反映了它们的设计哲学。

OpenCode 通过“队列插槽”扩展：新的能力（如子 Agent 生成、压缩）被实现为一种可持久化的消息部件，放入日志队列中等待循环消费。这是一种数据驱动的扩展方式，本质上是在队列中“插入”新的任务类型。

AgentScope 通过“中间件钩子”扩展：Harness 的能力（如上下文压缩、子 Agent 编排、沙箱、Plan Mode）被实现为中间件（Middleware），它们被“挂载”到 ReAct 循环的关键事件点上（如推理前、行动前、行动后）。这是一种AOP（面向切面编程）式的扩展方式，在不修改 ReAct 核心算法的前提下，为其“叠加”工程能力。

## Loop 机制

OpenCode 的 Loop 被称为“持久化任务队列的消费循环”，核心在于它颠覆了传统 Agent 循环中“控制流”与“数据”的分离。在 OpenCode 中，消息日志（Message Log）本身就是工作队列（Work Queue）。循环不再是通过复杂的 if/else 或 switch 分支来决定下一步做什么，而是简单地从日志中“取出”并“消费”已经持久化的任务单元。

在 AgentScope 的五阶段 Loop 中，“谁在做”的划分非常清晰：Harness（Agent 的工程化外壳）负责“准备、执行、观测、验证”这些确定性、有状态的工程事务；模型则专门负责“Model”阶段那一次性的、非确定性的推理决策。

| 阶段 | 执行主体 | 核心职责 | 为什么由它负责 |
| --- | --- | --- | --- |
| Prepare | Harness (Agent) | 读取权威任务状态，构建模型输入 | 需要访问外部状态存储，是确定性的工程操作 |
| Model | 模型 (Model) | 基于给定上下文进行推理，判断下一步意图 | 这是模型唯一的核心职能：非确定性的认知决策 |
| Act | Harness (Agent) | 将模型意图经由 Action Plane 转化为受控的外部行动 | 涉及权限、审批、沙箱、身份等安全与工程约束 |
| Observe | Harness (Agent) | 将行动结果转换为结构化的 Observation，并更新任务事实 | 需要对原始结果进行清洗、脱敏和状态同步 |
| Verify | 验收器 (Verifier) | 运行与任务匹配的验收程序，基于环境证据判定完成度 | 不接受模型的“自我声明”，需要独立的、确定性的证据校验 |

## 外代码实现

### OpenCode：持久化任务队列的消费循环

```
// OpenCode Agent Loop —— Log-as-Queue[reference:0]
async function agentLoop(sessionID, resume_existing):

    // 1. 恢复或新建会话（事件溯源的聚合）
    aggregate = resume_existing
        ? EventStore.replay(sessionID)   // 重放事件，重建消息日志
        : EventStore.create(sessionID)

    // 2. while(true)：每一轮“消费”队列中的一个任务
    while true:

        // 从持久化日志中流式读取当前全部消息
        msgs = EventStore.stream(sessionID)

        // 【队列消费的核心】：识别日志中待处理的“任务部件”
        // 这些不是控制流分支，而是已经持久化的消息 Part
        tasks = identifyTasks(msgs)
        // 典型任务：
        //   { type: "subtask",    model: ... }    ← 待生成子 Agent
        //   { type: "compaction", auto: ..., overflow: ... } ← 待压缩上下文

        // 消费优先级：子任务 > 压缩 > 正常推理
        if tasks.subtask:
            spawnSubAgent(tasks.subtask)     // 消费一个子 Agent 生成任务
            continue                         // 队列中少了一项，进入下一轮

        if tasks.compaction:
            runCompaction(tasks.compaction)  // 消费一个压缩任务
            continue

        // 3. 队列中无特殊任务时，进行常规模型推理
        result = processor.process({ msgs, tools, model })

        // 4. 根据模型返回的“三态结果”决定循环走向
        if result == "stop":
            break                            // 自然退出：非 tool-calls 且无待处理工具

        if result == "compact":
            enqueueCompaction(sessionID)     // 向日志“入队”一个压缩任务
            continue                         // 下一轮循环会消费它

        // result == "continue" → 有新工具调用被持久化为 Part，继续消费
        // （工具调用的执行本身也是作为持久化事件被循环“消费”的）

    // 5. 退出前清理临时状态（队列本身是持久的，无需“保存”）
    SessionCompaction.prune(sessionID)
    return aggregate.lastAssistantMessage
```

关键特征：循环不维护独立的“任务列表”变量。待办事项就躺在消息日志里——identifyTasks 只是在“读日志”，而不是在“读内存中的调度器”。进程在任意位置崩溃，重启后 EventStore.replay 就能从日志中恢复出完全相同的待消费队列。

### AgentScope：分阶段 ReAct 循环 + 中间件

AgentScope 的 Harness Loop 在 ReActAgent 的 reasoning/acting 递归骨架上，通过 中间件链在五个阶段注入工程能力。

```
// AgentScope Harness Loop —— 五阶段职责分离
function runHarnessLoop(taskState):

    while taskState.status not in [COMPLETED, FAILED, CANCELLED]:

        // ─────────────── 阶段 1：Prepare（Harness 负责） ───────────────
        // 读取权威任务状态，构建模型输入；不是从历史消息中“猜”
        context = Harness.prepare(taskState)
            // ↳ 加载 TaskState（目标/阶段/Todo/事实/预算）
            // ↳ ContextBuilder 组装模型可见的紧凑视图
            // ↳ 必要时触发上下文压缩

        // ─────────────── 阶段 2：Model（模型负责） ───────────────
        decision = Model.reason(context)
            // 模型输出一个“意图”：
            //   ActionIntent | DelegateIntent | AskIntent | WaitIntent | FinishIntent

        // ─────────────── 阶段 3：Act（Harness 负责） ───────────────
        observation = Harness.act(decision)
            // ↳ ActionPlane：权限门控（ALLOW/ASK/DENY）[reference:4]
            // ↳ 沙箱执行 / 工具调用 / 子 Agent 调度
            // ↳ 可能返回 SUSPENDED（等待审批或外部事件）
            if observation is SUSPENDED:
                taskState.status = WAITING_APPROVAL / WAITING_EVENT
                continue

        // ─────────────── 阶段 4：Observe（Harness 负责） ───────────────
        taskState.update( Harness.observe(observation) )
            // ↳ 原始结果 → 结构化 Observation
            // ↳ 更新 TaskState 中的事实与 Todo 状态[reference:5]

        // ─────────────── 阶段 5：Verify（Verifier 负责） ───────────────
        verdict = Verifier.judge(taskState)
            // ↳ 不接受模型的“已完成”声明
            // ↳ 运行确定性验收程序（测试/扫描/哈希比对）[reference:6]
            if verdict == PASSED:
                taskState.status = COMPLETED
            elif verdict == RETRY:
                taskState.addFeedback(verdict.reason)  // 退回，下一轮 Prepare 带上

    return taskState
```

关键特征：模型只占据 Model 这一个阶段。Prepare、Act、Observe 是 Harness 的确定性工程操作，Verify 由独立的 Verifier 执行。这些阶段通过 中间件钩子（onReasoning、onActing、onObserving 等）被装配进循环，ReAct 的 reasoning → acting → iter+1 递归骨架本身保持不变

## 总结

如果回到“Loop 处理”这个焦点，两者的本质区别可以概括为：

OpenCode 的 Loop 是一个“持久化任务队列的消费循环”，它简单、可恢复，其复杂性外化为队列中待处理任务的多样性。AgentScope 的 Loop 是一个“标准化的认知推理循环”，它有着清晰的阶段划分和显式的终止约束，其复杂性内化为通过中间件钩子进行增强的工程化能力。
