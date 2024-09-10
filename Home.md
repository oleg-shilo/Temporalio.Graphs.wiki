The major aspects of this project are covered by the [project home page](https://github.com/oleg-shilo/Temporalio.Graphs).
This page is a repository for architectural decisions and considerations.

---

## The Goal

The ultimate goal of `Temporaio.Graphs` is to allow generating WF graph from a plain-vanilla WF definition without (or with minimal) changes to the actual definition. But rather modifying the initialization of the WF worker. 

## Architectural Considerations

When it comes to generating a graph (e.g. DAG) from the Temporal workflow definition there are two logical choices:
- Parsing WF definition code.
- Running the WF with mocked activities and recording all "visits" (logging) in a complete graph.

Parsing, while possible, is a challenging task that is hard to implement reliably.
This project opted for a mocked-run approach as more accurate concerning the graph generation outcome.  

Mocking also has a few possible approaches. The traditional interface-based mocking that works well in unit testing is not so great with temporal WFs. This is because it would mean losing that fantastic level of flexibility that makes Temporal so great. IE Activities are not objects of the certain interface but behaviour, the methods (even static methods). Another drawback is that interface-based mocking would require "intrusion" in the WF definition. And this will go against the goal of this project. 

Mocking is implemented via `ActivityInterceptor` concepts available with temporal SDK. Thus if a workflow is executed in the graph-generation mode the interceptor records the activity execution request and instead of executing the requested activity simply passes the flow to the next activity in the workflow.

This simple technique works perfectly with any linear WF definition like this:

```mermaid
flowchart LR
Start --> Step1 --> Step2 --> StepN --> End
```

However, this approach is inefficient if the WF contains a decision node. This is because Temporal does not recognize decisions as WF entities and relies on a programming language _condition_ expression to encode decisions. Thus decisions are not reflected in the Temporal dashboard(e.g. TimeLine view). Similarly, such decisions cannot be easily mocked/intercepted without deviating from the goal of this project.

The solution to this problem is implementing Decisions as ordinary Tempral activities that return boolean and are marked with a special attribute `[DecisionAttribute]`. Note, that some alternative architectural approaches without using `DecisionAttribute` are being considered as of 10 Sep 2024. 


