# Codex 对象调用、静默检测与会话恢复

本文说明 Loom 如何发起 Codex 对象调用、确认并交付 GT 对象，以及异常时怎样恢复原来的工作。桌面对话、邮件和微信都通过这个调用层取得业务结果。本文以当前 Loom 实现为依据，相关本地源码提交尚未同步到仓库默认分支。

[调用与交付](#2-发起调用与保存结果) · [静默与网络探测](#3-静默检测与网络等待) · [会话接手](#4-中断确认与会话切换) · [恢复上下文](#5-恢复轮次如何接着做) · [排查与验证](#6-活动记录持久化和排查)

## 1. 会话、轮次与业务调用

| 名称 | 含义 |
| --- | --- |
| Loom 会话 | Loom 用持久标识管理业务入口、Codex 会话绑定和客户端锁。桌面对话、邮件和微信使用 `main`。 |
| Codex 会话 | App Server 中持有模型上下文的会话，由 `threadId` 标识。接手可以为同一个 Loom 会话换一个 `threadId`。 |
| Codex 轮次 | App Server 一次执行的模型轮次，由 `turnId` 标识。一个轮次可以包含多条思考、文字和工具活动。 |
| 业务调用 | 等待一个实际 GT 对象的原始 Smalltalk 调用。可经过多次 Codex 尝试，等待方一直是原业务调用方。 |
| 请求 ID | 每次尝试在发送前登记自己的请求 ID，回执中的字段为 `id`。`originalRequestId` 指向第一次尝试，`replacesRequestId` 指向获准替换的旧尝试。 |

共享的 `LMCodexClient` 在整个对象调用和恢复过程中持有同一个 Loom 会话锁。该 Loom 会话的其他业务调用在锁上排队。GT 到 App Server 的请求队列按轮次串行提交，工具回调和事件读取在独立 GT 进程执行。

## 2. 发起调用与保存结果

1. 业务入口发送 Smalltalk 消息。Loom 保留选择器、实际入参和原调用栈帧，在发起模型尝试前保存检查点并登记请求。
2. 模型轮次收到的初始文本是「Loom 调用了你。」。Codex 使用 `runtime_eval` 中的 `loomSessionId`、`loomCaller` 和 `loomMessage` 查看调用位置、业务输入和返回约定。
3. Codex 调用 `loomReturn value: anObject` 提交结果。GT 保存包含该活对象的检查点；检查点确认后，这个结果才进入“已保存”分支。显式提交 `nil` 也可以是有效业务结果。
4. Loom 按轮次终态或静默处理规则生成回执，等待方取得已保存的原对象。文本输出、工具回显和最终回复仍可用于观察轮次进度。

下图的“收到终态”分支展示普通轮次。已进入会话接手流程的旧轮次按第 4 节处理。绿色代表交付，蓝色代表运行或观察，橙色代表判定或等待，紫色代表恢复。

```mermaid
flowchart TD
    START["业务入口发起一次对象调用"] --> WATCH["启动 Codex 轮次并观察进展"]
    WATCH -->|收到终态| ENDSTATE{"按终态和已保存结果处理"}
    WATCH -->|连续 30 分钟无进展| QUIET{"业务结果已保存？"}
    ENDSTATE -->|轮次完成或失败，且有结果| DELIVER["交回已保存对象"]
    ENDSTATE -->|轮次完成或失败，且缺结果| RETRY["在原 Codex 会话恢复"]
    ENDSTATE -->|退出中断等其他终态| STOP["按终态结束本次等待"]
    QUIET -->|是| EARLY["请求中断并立即交付<br/>保留会话绑定，记录部分异常"]
    QUIET -->|否| PROBE["后台探测网络"]
    RETRY --> WATCH

    classDef observe fill:#DBEAFE,stroke:#1D4ED8,color:#172554
    classDef decide fill:#FEF3C7,stroke:#B45309,color:#451A03
    classDef deliver fill:#DCFCE7,stroke:#15803D,color:#052E16
    classDef recover fill:#F3E8FF,stroke:#7E22CE,color:#3B0764
    classDef ended fill:#F1F5F9,stroke:#475569,color:#0F172A
    class START,WATCH observe
    class ENDSTATE,QUIET decide
    class DELIVER,EARLY deliver
    class RETRY,PROBE recover
    class STOP ended
```

### 轮次结果与交付规则

| 观察到的情况 | Loom 的处理 | 会话绑定 |
| --- | --- | --- |
| 正常结束，结果已保存 | 交回原对象。 | 保留 |
| 明确失败，结果已保存 | 交回原对象。回执记录 `partialFailure: true` 和轮次的 `turnStatus`。 | 保留 |
| 正常结束但缺结果，或明确失败且缺结果 | 记录 `needsRecovery`，在原业务调用内发起下一次尝试。 | 通常保留 |
| 静默达标时结果已保存 | 请求中断并立即交回原对象。回执带 `ok: true`、`partialFailure: true` 和 `releasedAfterSilence: true`。 | 保留 |
| 退出等流程造成普通中断 | 按中断终态结束本次等待。 | 由对应生命周期处理 |

提前交付时，轮次最终状态尚未确认，回执没有 `turnStatus`。`completedAt` 在这个分支记录回执生成时间。业务调用已经可以继续，后续模型请求要等旧轮次的 `turn/completed` 才提交。

## 3. 静默检测与网络等待

### 最近一次进展

Loom 从 App Server 确认轮次启动时开始计时。以下进展会刷新本轮的计时起点。

- 同一个轮次内的活动条目开始或结束，包括思考、工具活动和上下文压缩。
- 非空的文字或思考增量，以及计划更新。
- `loomReturn` 结果通过检查点确认。

连续 30 分钟没有进展时，Loom 记录一次静默活动，保留最后观察到的阶段。一段静默只写一次。后续有新进展时，已有静默记录保留为历史。静默计时所用的进展按当前 `threadId` 和 `turnId` 匹配。

### 后台探测

只有仍缺已保存结果的静默对象调用进入这个分支。Loom 后台探测 Google HTTPS，单次最多 5 秒。失败时，活动显示「Google 探测失败，正在等待网络恢复」，每 15 秒重试。这个探测只验证到目标端点的连通性，接手判断还会核对原轮次的进展和结果状态。

| 探测期间发生的事 | 状态变化 |
| --- | --- |
| 探测仍失败 | 原轮次继续运行，Loom 维持等待活动并定期重试。 |
| 探测从失败转为成功 | 结束网络等待。从恢复时刻起再观察原轮次 30 分钟，活动仍保留最后一次实际进展。 |
| 原轮次出现进展或保存结果 | 取消本次等待，以新进展为计时起点，旧探测结果随之失效。 |
| 原轮次自行结束 | 按原轮次终态处理。下一轮独立计时。 |
| 一次静默检查的首次探测成功 | 复查仍是同一轮次、仍无新进展、结果仍未保存。条件满足时请求接手。 |

从网络恢复时刻再静默 30 分钟，才启动一次新的探测。如果可达且旧轮次仍无结果，就进入接手分支。如果网络再次不可达，就再次等待恢复。

## 4. 中断确认与会话切换

自动接手和「会话管理」中的手动接手都绑定到当时的请求 ID。Loom 先登记接手请求，再向匹配的 `threadId` 和 `turnId` 发送 `turn/interrupt`。命令行也可使用 `manage-sessions.mjs recover <session-id> <request-id>` 请求手动接手。

```mermaid
flowchart TD
    PROBE["本次静默检查的首次探测"] -->|失败| OFFLINE["显示等待网络恢复<br/>每 15 秒重试"]
    OFFLINE -->|仍不可达| OFFLINE
    OFFLINE -->|探测恢复| OBSERVE["从恢复时刻观察原轮次 30 分钟"]
    OBSERVE -->|再次静默且未保存结果| PROBE
    OFFLINE -->|原轮次有进展或结束| LIVE["回到原轮次处理"]
    OBSERVE -->|原轮次有进展或结束| LIVE
    PROBE -->|可达| CHECK{"原轮次仍静默且无结果？"}
    CHECK -->|否| LIVE
    CHECK -->|是| INTERRUPT["请求中断旧轮次"]
    MANUAL["手动请求接手"] --> INTERRUPT
    INTERRUPT --> WAIT["等待对应的 turn/completed"]
    WAIT -->|收到结束事件| SAVED{"旧轮次有已保存结果？"}
    SAVED -->|有| REUSE["交付原对象并保留会话绑定"]
    SAVED -->|无| SWITCH["同一 Loom 会话新开 Codex 会话"]
    SWITCH --> RECOVER["用 recover:after: 恢复原业务调用"]

    classDef observe fill:#DBEAFE,stroke:#1D4ED8,color:#172554
    classDef decide fill:#FEF3C7,stroke:#B45309,color:#451A03
    classDef deliver fill:#DCFCE7,stroke:#15803D,color:#052E16
    classDef recover fill:#F3E8FF,stroke:#7E22CE,color:#3B0764
    class PROBE,OBSERVE,LIVE observe
    class OFFLINE,CHECK,WAIT,SAVED decide
    class REUSE deliver
    class MANUAL,INTERRUPT,SWITCH,RECOVER recover
```

- **中断请求回执**表示 App Server 已收到请求。**轮次结束事件**是匹配旧轮次的 `turn/completed`。接手流程等到结束事件，并保存轮次回执，再判断是否切换。
- **旧轮次已保存结果**时，Loom 交回该对象并保留原 Codex 会话。旧轮次若以中断或失败告终，交付记为部分异常。
- **旧轮次明确结束且仍缺结果**时，回执带 `needsRecovery` 和 `replaceCodexSession`。Loom 核对原业务请求、旧回执和当前绑定，在登记恢复请求时清除旧绑定并递增绑定代次。新会话创建通过 `creating` 状态登记，取得新 `threadId` 后保存绑定，再启动恢复轮次。
- **旧轮次尚无结束事件**时，接手和后续模型轮次保持等待。已有提前交付的业务结果依持久回执读取。

已结束的普通失败在原 Codex 会话恢复。只有已确认接手且旧轮次仍缺结果的恢复请求走会话替换。两条恢复路径都保留原业务调用。

## 5. 恢复轮次如何接着做

恢复通过 `recover:after:` 发起。轮次仍以「Loom 调用了你。」开始，实际任务通过活对象提供。两个实参分别是原业务调用和上一次尝试的回执。返回对象和交付方式仍由原调用方定义。

1. **先确认原任务。** 从 `originalInvocation message` 取选择器和实参，从 `originalInvocation caller` 查看原始入口、调用现场及返回约定。桌面对话、邮件和微信的回复上下文提供 `source` 与 `messageId`。
2. **接着核对上一轮做到哪里。** 以失败回执里的请求 ID 分页读取 `loom_activities`。必要时展开具体活动，查看工具参数、结果和状态。`originalInvocation attempts` 可取得其他尝试的回执。对已经发起写入或投递、但结果仍未确认的动作，先查实际业务状态，再决定是否重试。
3. **按需补足入口记录。** 通过原调用的 `historyLookupInstructions` 和 `historySources` 读取相关桌面对话、邮件线程或微信记录。
4. **沿原调用约定交付。** 完成剩余工作后，用 `loomReturn` 提交原调用方所需的 GT 对象。该次业务调用仍在原等待点取得结果。

在 `runtime_eval` 中读取最近一次失败的活动摘要和其中一条详情。

```smalltalk
| failedAttempt registry page selected |
failedAttempt := loomMessage arguments second.
registry := LoomNativeCodexHost registry.
page := registry activitySummariesForCall: (failedAttempt at: 'id') before: nil limit: 20.
selected := (page at: 'items') ifEmpty: [ nil ] ifNotEmpty: [ :items |
 registry activityDetailAt: (items last at: 'seq') ].
{ page. selected }
```

查更早的活动时，将当前页第一条的 `seq` 作为 `before:` 传入。若当前页为空，先核对请求 ID 和回执。原任务入口可直接通过 `loomMessage arguments first` 取得。

## 6. 活动记录、持久化和排查

| 记录或界面 | 用途 |
| --- | --- |
| `loom_activities` | 按请求 ID 保存可观察到的轮次活动。空正文思考仍显示状态。上下文压缩开始入库，完成后更新同一条活动。 |
| `calls` 和请求回执 | 关联原业务调用和多次尝试，保存请求 ID、轮次 ID、会话 ID、异常分类和恢复决定。 |
| 持久会话绑定 | 保存当前 Loom 会话所用的 Codex 会话及绑定代次。替换依据确认结束的旧回执进行核对。 |
| GT 执行检查点 | 保存等待中的业务调用和已提交的同一活对象。重启后可结合持久回执恢复结果。 |

活动面板显示静默、等待网络恢复、等待旧轮次结束、正在接手和恢复结果。排查某次恢复时，先以请求 ID 对照活动记录、旧会话和新会话，再辨别是同会话恢复、已保存结果提前交付，还是换会话接手。镜像恢复时，已完成调用复用原回执。结果不确定的调用报告不确定状态，重试外部动作前核对业务结果。

## 7. 实现与验证

| 实现位置 | 职责 |
| --- | --- |
| `src/runtime/codex-client.st` 和 `src/runtime/object-invocation.st` | 客户端锁、活对象调用、请求回执、恢复入口和返回约定。 |
| `src/runtime/codex-stdio.st` | App Server 事件、静默时钟、网络探测、中断、轮次终态和提前交付。 |
| `src/runtime/session-registry.st` | 持久回执、绑定和替换请求的核对与登记。 |
| `src/runtime/codex-activity.st` | 活动入库、恢复状态投影和按请求读取。 |
| `tests/desktop/check-application-isolation.mjs --mock-codex` | 用 App Server 替身验证明确失败后续跑、提前交付、网络恢复重新计时、迟到探测失效、结束确认后接手，以及新会话读到原入口和上一轮工具结果。 |
| `tests/gt-codex-contract.st` | 核对回执、活动按请求隔离、分页与可见性变化，以及历史记录迁移。 |

后续核对时，可以从“某次轮次为什么换会话”和“恢复轮次如何判断一个旧动作已经完成”两条线追查同一请求 ID 的记录。

[Codex App Server 协议参考](https://learn.chatgpt.com/docs/app-server#interrupt-a-turn)
