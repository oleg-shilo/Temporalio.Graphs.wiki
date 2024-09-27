The major aspects of this project are covered by the [project home page](https://github.com/oleg-shilo/Temporalio.Graphs).
This page is a repository for architectural decisions and considerations.

---

## The Goal

The ultimate goal of `Temporaio.Graphs` is to allow generating WF graph from a plain-vanilla WF definition without (or with minimal) changes to the actual definition and without introducing too much graph-specific syntax. But rather modifying the initialization of the WF worker. 

## Architectural Considerations

### Mocking

When it comes to generating a graph (e.g. DAG) from the Temporal workflow definition there are two logical choices:
- Parsing WF definition code.
- Run the WF with mocked activities and record all "visits" (logging) in a complete graph.

Parsing, while possible, is a challenging task that is hard to implement reliably.
This project opted for a mocked-run approach as more accurate concerning the graph generation outcome.  

Mocking also has a few possible approaches. The traditional interface-based mocking that works well in unit testing is not so great with temporal WFs. This is because it would mean losing that fantastic level of flexibility that makes Temporal so great. IE Activities are not objects of the certain interface but behaviour, the methods (even static methods). Another drawback is that interface-based mocking would require "intrusion" in the WF definition. And this will go against the goal of this project. 

Mocking is implemented via `ActivityInterceptor` concepts available with temporal SDK. Thus if a workflow is executed in the graph-generation mode the interceptor records the activity execution request and instead of executing the requested activity simply passes the flow to the next activity in the workflow. And if running in normal mode, all activities are executes ad normal.

### Activity Nodes

This activity interception technique works perfectly with any linear WF definition like this:

```mermaid
flowchart LR
Start --> Step1 --> Step2 --> StepN --> End
```

Basically, all activities are executed and recorded in the mocked mode from the start to the end.

### Decision Nodes

However, the raw interception approach is insufficient if the WF contains a decision node. This is because Temporal does not recognize decisions as WF entities and relies on a programming language _condition_ expression to encode decisions. Thus decisions are not reflected in the Temporal dashboard(e.g. TimeLine view). Similarly, such decisions cannot be easily mocked/intercepted without deviating from the goal of this project.

The solution to this problem is implementing Decisions as ordinary Temporal activities that return boolean and are marked with a special attribute `[DecisionAttribute]`. This allows recording decisions during the graph generation the same way as other graph nodes (activities).

```mermaid
flowchart LR
Start --> step1 --> a{decision1} --> step2 --> stepN --> End
a{decision1} --> stepN
```

Temporalio.Graphs API allows achieving this with very little adjustment to the normal workflow definition.

Converting normal out-of-the-box Temporal decision/condition syntax into graph-compatible activity-based definition:
  
```C#
// normal non-graph syntax
if (needToConvert)
{
    var result = await ExecuteActivityAsync(
         () => BankingActivities.NeedToConvert(details));
} 

// graph-compatible syntax

bool needToConvert = await WF.Decision(() => BankingActivities.NeedToConvert(details));
// or
bool needToConvert = await (details?.Currency != "AUD").ToDecision();
. . .
if (needToConvert )
{
    await ExecuteActivityAsync(
        () => BankingActivities.ConvertCurrencyAsync(details), options);
}
```

The WF definition above simply evaluates the condition at runtime by executing it as a Temporal activity in normal mode. However, if the workflow is executed in the graph-building mode then the graph-building engine mocks the Decision Activity execution and records it as a node with two possible flow branches `true` and `false`.

### WaitConditions Nodes

_Temporalio.Graphs_ also allows you to integrate a WaitCondition into your Workflow graph. It is harder to achieve because Temporal offers no way for mocking WaitConditions with interceptors. The solution to this problem is to encode WaitCondition as a Decision Activity that returns `true` if the condition signals and `false` if it times out. This way the the graph generation algorithm can handle WaitCondition the same way as any other graph compatible Temporal entities. 

Fortunately _Temporalio.Graphs_ does the heavy lifting and you don't need to do much to make WaitCondition graph-compatible. Even your WaitCondition syntax does not need to change. You only need to use an identical method signature but from a different class `Temporalio.Graphs.WF`:

```c#
// normal non-grapth syntax
var isApproved = await Workflow.WaitConditionAsync(
    () => _readyToPublish,
    TimeSpan.FromDays(1));
```
In normal mode, WaitCondition will be executed as usual. But in the graph-generation mode, a corresponding Decision Activity will be created on-fly and it will be handled (mocked/recorded) the same way as any other Decision Activity. And since Decision Activity is going to be mocked there will be no waiting for a signal as in normal mode. The execution will just fall through instead. 

```c#
// graph-compatible syntax

// in graph node will emit "Ready To Publish" graph node 
var isApproved = await WF.WaitConditionAsync(
    () => _readyToPublish, 
    TimeSpan.FromDays(1));

// or 

// with an alternative name for the graph node
var isApproved = await WF.WaitConditionAsync(
       () => _readyToPublish, 
       TimeSpan.FromDays(1), 
       conditionName: "Is Approved");
```
In normal mode, WaitCondition will be executed as usual. But in the graph-generation mode, a corresponding Decision Activity will be created on-fly and it will be handled (mocked/recorded) the same way as any other Decision Activity. And since Decision Activity is going to be mocked there will be no waiting for a signal as in normal mode. The execution will just fall through instead. 
