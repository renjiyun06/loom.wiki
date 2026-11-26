# Codex 任务交付与中断恢复

Loom 将 Codex 调用封装在统一调用层。任何业务都可以通过这套机制把任务交给 Codex。桌面对话、邮件和微信是目前的使用示例。

想了解 Loom 如何承接持续工作、业务程序如何调用 Codex，以及 Codex 怎样按需查找跨入口的前文，可以先读 [Loom 设计理念与业务调用](Loom-设计理念与业务调用)。

[设计原理](#设计原理) · [结果交付](#1-结果何时交回) · [长时间没有进展](#2-长时间没有进展时) · [更换会话](#3-何时换一个-codex-会话) · [恢复方式与代码](#4-两种恢复方式) · [活动面板](#5-在活动面板看什么)

## 设计原理

- **业务方负责发起调用和接收结果。** 业务方说明要完成的任务，提供业务上下文，并按原约定接收结果或明确的失败信息。
- **Loom 统一处理调用过程。** 等待、进展检查、网络探测、异常处理、重试、中断、会话切换和恢复都由调用层负责。增加新的业务场景时，可以直接沿用这套处理规则。
- **一次业务调用可以经过多个 Codex 轮次。** Codex 会话保留执行时用到的上下文。需要换会话时，Loom 保留原始任务和交付约定，交给新会话接着做，结果仍交回原调用方。

### 让代码表达调用意图

方法名说明要做什么，实参提供本次工作的对象和上下文，调用方的源码和注释说明交付要求。下面用“查看一项任务和已有进展”举例。示例中的会话名和实参由业务方给定。

```smalltalk
"返回含 summary 和 pendingChecks 的 Dictionary。"
result := (LoomCodex session: #taskReview)
 reviewTask: task usingContext: context.
```

- `reviewTask:usingContext:` 表达“查看这项任务，并参考给定上下文”。`task` 是工作对象，`context` 可以提供业务约束、已有线索和相关记录的查询指引。
- Codex 启动后收到「Loom 调用了你。」。它可以在 `runtime_eval` 中查看 `loomMessage selector`、`loomMessage arguments`，以及 `loomCaller method sourceCode`，理解实际入参和调用方约定的结果。这里的实参保留为 Loom 中的对象。
- 恢复轮次使用 `recover:after:` 表达继续一项已经开始的工作。它同时带上原调用和上一轮回执，Codex 因而能沿原调用找到任务，并按回执追查已经发生的活动。

## 1. 结果何时交回

Loom 根据结果是否已经保存，以及 Codex 当前这一轮是否已经结束，决定交付还是继续处理。

| 任务到了哪一步 | Loom 怎样处理 |
| --- | --- |
| Codex 正常结束，结果已保存 | 把结果交回原调用方。 |
| Codex 明确失败，结果已保存 | 仍交回已保存的结果，并在活动中记录这次异常。 |
| Codex 正常结束或明确失败，结果还没保存 | 在原 Codex 会话里继续处理同一任务。 |
| 连续 30 分钟没有新进展，结果已保存 | 请求中断当前轮次，立即交回结果，并保留原会话。下一项需提交给 Codex 的工作等旧轮次结束。 |
| 连续 30 分钟没有新进展，结果还没保存 | 开始检查网络，同时继续观察原轮次。 |

Loom 退出造成的中断会结束本次等待。下图中的绿色表示结果交付，蓝色表示正在运行或观察，橙色表示判断或等待，紫色表示恢复。

```mermaid
flowchart TD
    START["业务发起一次 Codex 调用"] --> WORK["Loom 交给 Codex 处理并观察进展"]
    WORK -->|正常结束或明确失败| RESULT{"结果已保存？"}
    RESULT -->|是| DELIVER["把结果交回原调用方"]
    RESULT -->|否| RETRY["在原会话继续同一任务"]
    RETRY --> WORK
    WORK -->|连续 30 分钟没有新进展| QUIET{"结果已保存？"}
    QUIET -->|是| EARLY["请求中断，立即交回结果"]
    QUIET -->|否| NETWORK["后台检查网络，继续观察原轮次"]
    WORK -->|Loom 退出造成中断| STOP["结束本次等待"]

    classDef observe fill:#DBEAFE,stroke:#1D4ED8,color:#172554
    classDef decide fill:#FEF3C7,stroke:#B45309,color:#451A03
    classDef deliver fill:#DCFCE7,stroke:#15803D,color:#052E16
    classDef recover fill:#F3E8FF,stroke:#7E22CE,color:#3B0764
    classDef ended fill:#F1F5F9,stroke:#475569,color:#0F172A
    class START,WORK observe
    class RESULT,QUIET,NETWORK decide
    class DELIVER,EARLY deliver
    class RETRY recover
    class STOP ended
```

## 2. 长时间没有进展时

Loom 从最近一次进展起算 30 分钟。收到新文字、工具开始或结束、思考或上下文压缩状态变化，以及保存结果，都可以刷新计时。只要进展持续出现，任务就继续执行。

达到 30 分钟静默门槛后，Loom 会写一条活动，说明最后看到的进展。如果结果还没有保存，Loom 会检查能否通过 HTTPS 访问 Google。每次检查最多等 5 秒，失败后每 15 秒再查一次，并显示「正在等待网络恢复」。Loom 会继续观察原轮次的进展。

- **本次检查一开始就可达。** Loom 再看原轮次是否还在运行、有没有新活动、结果是否仍未保存。仍然卡住且缺少结果时，Loom 请求中断并接手。
- **网络从不可达恢复为可达。** Loom 从恢复时刻再观察原任务 30 分钟。期间有新活动就按原流程处理。再满 30 分钟仍无进展，才发起下一次检查。
- **原任务在检查期间有了新活动、保存了结果或已经结束。** Loom 结束这次网络等待，继续按原轮次处理。晚到的检查结果也不会触发接手。

例如，10:30 检查发现网络不可达，10:36 确认可达。如果之后始终没有新进展，最早在 11:06 重新检查。

## 3. 何时换一个 Codex 会话

网络可达且原轮次持续静默、仍未保存结果时，Loom 可以自动请求接手。你也可以在「会话管理」里对当前运行中的任务选择「新开 Codex 会话继续」。

中断请求发出后，Loom 会等旧轮次确认结束，再看一次结果状态。

- **结果已经保存**就交回原调用方，并保留原 Codex 会话。如果旧轮次以中断或失败告终，活动中也会记录这次异常。
- **结果仍未保存**就给同一项任务新开一个 Codex 会话，交给它接着做。
- **旧轮次还没有确认结束**时，接手和后续模型工作保持等待。第 1 节所述的提前交付已经完成时，原调用方可以继续使用该结果。

```mermaid
flowchart TD
    CHECK["未保存结果，开始一次网络检查"] -->|暂时不可达| WAITNET["等待网络恢复，每 15 秒检查"]
    WAITNET -->|恢复可达| WATCH["从恢复时刻再观察 30 分钟"]
    WATCH -->|仍然静默且缺结果| CHECK
    WAITNET -->|原轮次恢复活动或结束| LIVE["按原轮次的进展或结果处理"]
    WATCH -->|原轮次有新进展或结束| LIVE
    CHECK -->|首次检查可达| RECHECK{"原轮次仍静默且缺结果？"}
    RECHECK -->|否| LIVE
    RECHECK -->|是| STOP["请求中断旧轮次"]
    MANUAL["在会话管理中手动请求接手"] --> STOP
    STOP --> WAITEND["等待旧轮次确认结束"]
    WAITEND --> RESULT{"结果已保存？"}
    RESULT -->|是| DELIVER["交回结果，保留原会话"]
    RESULT -->|否| TAKEOVER["新 Codex 会话接手原任务"]

    classDef observe fill:#DBEAFE,stroke:#1D4ED8,color:#172554
    classDef decide fill:#FEF3C7,stroke:#B45309,color:#451A03
    classDef deliver fill:#DCFCE7,stroke:#15803D,color:#052E16
    classDef recover fill:#F3E8FF,stroke:#7E22CE,color:#3B0764
    class CHECK,WATCH,LIVE observe
    class WAITNET,RECHECK,WAITEND,RESULT decide
    class DELIVER deliver
    class MANUAL,STOP,TAKEOVER recover
```

## 4. 两种恢复方式

两条路径都沿用原来的业务调用和交付约定。是否新开 Codex 会话，由上一轮的回执决定。

### 在原 Codex 会话内恢复

Codex 明确报告这一轮失败并已结束时，Loom 先核对业务结果。如果结果已保存，就交回已有结果并记录异常。如果仍缺结果、也没有接手请求，Loom 为这次尝试标记 `needsRecovery`，保留现有 Codex 会话，在其中启动新的轮次。正常结束却缺结果也沿用这一恢复路径。

下面截取调用层等待结果的循环。`original` 是保存了原业务消息与调用现场的对象。

```smalltalk
outcome := self objectAttempt: original for: original.
receipt := outcome first.
[ self shouldContinueAfter: receipt ] whileTrue: [
 outcome := self recover: original after: receipt.
 receipt := outcome first ].
(receipt at: 'ok') ifFalse: [ self error: (receipt at: 'error') ].
outcome second result
```

1. `objectAttempt:for:` 发起一次尝试，把回执记到原调用上。`outcome first` 是本轮回执，第二项保存本轮实际提交的结果对象。
2. `shouldContinueAfter:` 检查回执是否要求恢复，以及 Loom 是否仍可继续处理。符合条件时，`recover:after:` 带上**同一个原始调用**和**刚刚结束的那一轮回执**继续处理。原调用在原处等待，恢复过程持有同一个 Loom 会话锁。
3. 当前回执没有要求再恢复时，成功就交回提交的业务对象，失败就把错误交给同一个调用方。一次恢复可能经过多轮，每轮都有独立请求 ID，可回查各自的活动和结果。

### 新开 Codex 会话接手

Loom 已请求接手、旧轮次已确认结束且结果仍未保存时，回执同时标记 `needsRecovery` 和 `replaceCodexSession`。旧轮次若在结束前已保存了结果，Loom 会交回该结果并保留原会话。具体的等待与交付分支见[何时换一个 Codex 会话](#3-何时换一个-codex-会话)。

两条路径共用下面的 `recover:after:` 方法。

```smalltalk
recover: originalInvocation after: failedAttempt
 | retry request |
 request := Message selector: #recover:after:
  arguments: { originalInvocation. failedAttempt }.
 retry := LMInvocation new message: request caller: thisContext;
  originalRequestId: originalInvocation originalRequestId; yourself.
 (failedAttempt at: 'replaceCodexSession' ifAbsent: [ false ]) ifTrue: [
  retry replacesRequestId: (failedAttempt at: 'id') ].
 ^ self objectAttempt: retry for: originalInvocation
```

- `Message selector: #recover:after: arguments: …` 为恢复轮次组织任务。第一个实参是原业务调用，第二个实参是上一轮回执。`originalRequestId` 将这次尝试关联到同一个业务调用。
- 回执要求替换会话时，`replacesRequestId` 指向待替换的那次尝试。Loom 用它核对旧轮次回执和当前绑定。核对通过后，Loom 清除旧绑定，为同一个 Loom 会话新建 Codex 会话，保存新绑定，再启动恢复轮次。回执只要求普通恢复时，沿用原 Codex 会话。
- `self objectAttempt: retry for: originalInvocation` 执行新一轮，并将回执写回原调用的尝试历史。新会话接手时，任务描述和交付要求来自原调用，实际进展来自已有记录。

### 恢复轮次怎样找回上下文

**先定位原任务。** 在 `runtime_eval` 里，当前消息是 `recover:after:`。第一个实参可以还原原来的选择器、实参和业务调用位置。

```smalltalk
| originalInvocation originalMessage previous |
originalInvocation := loomMessage arguments first.
originalMessage := originalInvocation message.
previous := loomMessage arguments second.
{ originalMessage selector asString.
  originalMessage arguments size.
  originalInvocation caller method sourceCode.
  previous at: 'id' }
```

这段代码给出原业务方法的选择器、实参数量、调用方源码和上一轮请求 ID。接手时，可以继续在工具中检查 `originalMessage arguments` 里的实际业务输入，按原调用方的注释和代码确认结果应该是什么。

**再核对上次做到哪里。** 在原会话恢复时，Codex 可以沿用已有的会话上下文。新会话从自己的上下文开始，需要按上一轮的请求 ID 查回已有进展。以下查询先取最近 20 条活动摘要，再取这一页末条活动的详细记录作为示例。

```smalltalk
| previous registry page detail |
previous := loomMessage arguments second.
registry := LoomNativeCodexHost registry.
page := registry
 activitySummariesForCall: (previous at: 'id')
 before: nil limit: 20.
detail := (page at: 'items') ifEmpty: [ nil ] ifNotEmpty: [ :items |
 registry activityDetailAt: (items last at: 'seq') ].
{ page. detail }
```

- `activitySummariesForCall:before:limit:` 按上一轮请求 ID 查找活动。需要更早的记录时，把本页首条活动的 `seq` 传给 `before:`；`older` 表示还有更早的页。
- `activityDetailAt:` 可按活动序号查看详情和已有工具结果。恢复时选取与任务相关的条目。若要追溯更早的尝试，可以从 `originalInvocation attempts` 取各轮回执，再用相应的请求 ID 查询。
- 如果某个动作可能已经发生，但活动里还没有确认结果，先核对业务状态。例如，上一次尝试可能已经发送通知，先查是否送达，再决定是否重试。

**按需补查业务记录，再完成交付。** 原实参中的业务上下文可以指出还要查哪些记录。已有回复场景可通过 `historyLookupInstructions` 和 `historySources` 指出查阅方式，其他业务可以通过自己的实参表达可用线索。确认剩余工作和原返回约定后，通过 `loomReturn` 提交结果，原业务调用方在原等待点接收。

## 5. 在活动面板看什么

- **长时间无进展**会显示最后观察到的阶段。之后恢复活动，原来的静默记录仍可查看。
- **等待网络恢复**表示 Loom 正在定期检查网络，原轮次也可能恢复运行。
- **等待旧轮次结束后接手**表示中断已请求，Loom 还在等旧轮次结束。结束后，有已保存结果就交付，仍缺结果才换会话。
- **Codex 轮次异常，结果已交回**表示原调用方已经拿到可用结果。后续可以继续查看这次轮次的异常记录。
- **思考和上下文压缩**也是当前任务的进展。没收到思考摘要时，仍会看到思考状态。Codex 开始或完成上下文压缩时，同一条活动会更新状态。
