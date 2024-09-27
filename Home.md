The major aspects of this project are covered by the [project home page](https://github.com/oleg-shilo/Temporalio.Graphs).
This page is a repository for architectural decisions and considerations.

---

## The Goal

The ultimate goal of `Temporaio.Graphs` is to allow generating WF graph from a plain-vanilla WF definition without (or with minimal) changes to the actual definition and without introducing too much graph-specific syntax. But rather modifying the initialization of the WF worker. 

## Architectural Considerations

When it comes to generating a graph (e.g. DAG) from the Temporal workflow definition there are two logical choices:
- Parsing WF definition code.
- Running the WF with mocked activities and recording all "visits" (logging) in a complete graph.

Parsing, while possible, is a challenging task that is hard to implement reliably.
This project opted for a mocked-run approach as more accurate concerning the graph generation outcome.  

Mocking also has a few possible approaches. The traditional interface-based mocking that works well in unit testing is not so great with temporal WFs. This is because it would mean losing that fantastic level of flexibility that makes Temporal so great. IE Activities are not objects of the certain interface but behaviour, the methods (even static methods). Another drawback is that interface-based mocking would require "intrusion" in the WF definition. And this will go against the goal of this project. 

Mocking is implemented via `ActivityInterceptor` concepts available with temporal SDK. Thus if a workflow is executed in the graph-generation mode the interceptor records the activity execution request and instead of executing the requested activity simply passes the flow to the next activity in the workflow.

### Activity Nodes

This simple mocking technique works perfectly with any linear WF definition like this:

```mermaid
flowchart LR
Start --> Step1 --> Step2 --> StepN --> End
```
The graph definition above can be produced for a straightforward WF definition without any special syntax.

### Decision Nodes

However, the described approach is insufficient if the WF contains a decision node. This is because Temporal does not recognize decisions as WF entities and relies on a programming language _condition_ expression to encode decisions. Thus decisions are not reflected in the Temporal dashboard(e.g. TimeLine view). Similarly, such decisions cannot be easily mocked/intercepted without deviating from the goal of this project.

The solution to this problem is implementing Decisions as ordinary Tempral activities that return boolean and are marked with a special attribute `[DecisionAttribute]`. This allows recording decisions during the graph generation in the same way as other graph nodes (activities).

```mermaid
flowchart LR
Start --> step1 --> a{decision1} --> step2 --> stepN --> End
a{decision1} --> stepN
```

And this is how you can convert normal out-of-the-box Temporal decision/condition expression syntax into graph-compatible activity-based definition:
  
```C#
// normal non-graph syntax
bool needToConvert = (payment?.Currency != "AUD");

// graph-compatible syntax

bool needToConvert = await (payment?.Currency != "AUD").ToDecision();

// or

// NeedToConvert may do even more complicated logic
bool needToConvert = await WF.Decision(() => BankingActivities.NeedToConvert(payment)); 

. . .

if (needToConvert)
{
    await ExecuteActivityAsync(
        () => BankingActivities.ConvertCurrencyAsync(payment), options);
}
```

### Waiting-for-signal node

If you want to integrate in your Workflow graph some WaitConditions it is a bit harder to achieve because Temporal offers no way for mocking WaitConditions with interceptors. The solution to this problem is to encode WaitCondition as a Decition Action that returns `true` if the condition signals and `false` if it times out. This way the ...   

```c#
var isApproved = await Workflow.WaitConditionAsync(
    () => _readyToPublish,
    TimeSpan.FromDays(1)
);
```

Waiting for a day as in the code above when generating a graph is not an option. So some syntax for that is also needed.

Possible approaches:

```c#
var isApproved = await Workflow.WaitConditionAsync(() => _readyToPublish, TimeSpan.FromDays(1))
                               .AsWaitAction("IsApproved");

```

```c#
var isApproved = await this.WaitAction("IsApproved",
                            Workflow.WaitConditionAsync(() => _readyToPublish, TimeSpan.FromDays(1));

```

```c#
var isApproved = await Execute.WaitConditionAsync("IsApproved", 
                                                  () => _readyToPublish, TimeSpan.FromDays(1));

```

```c#
var isApproved = await Execute.WaitConditionAsync(nameof(isApproved), 
                                                  () => _readyToPublish, TimeSpan.FromDays(1));

```
