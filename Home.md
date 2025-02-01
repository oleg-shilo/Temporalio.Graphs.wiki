## Overview

_Note: this project specifically targets .NET binding for Temporal. However, the concept used in this solution is simple to implement in any other Temporal SDK (language)._

_Temporalio.Graphs_ is a library (NuGet package) that can be used to generate a complete WF graph by running the WF in the mocked-run mode when WF activities are mocked and instead of being executed the activities simply  trigger logging WF steps that become the specification of the complete WF graph.

To achieve that you will need to add `Temporalio.Graphs` NuGet package to your worker project and then add a special graph-building interceptor and register the special activity defined in the `Temporalio.Graphs.GenericActivities` class.

These are the step-by-step instructions:

- Add `GraphBuilder` to your worker as an interceptor and GenericActivities in the Program.cs file:
  
  ```c#
  var workerOptions = new TemporalWorkerOptions(taskQueue: "MONEY_TRANSFER_TASK_QUEUE")
  {
      Interceptors = [new Temporalio.Graphs.GraphBuilder()]
  };
  
  workerOptions
    .AddAllActivities<Temporalio.Graphs.GenericActivities>() // Register graph "assistance" activity 
    .AddAllActivities(activities)                            // Register your activities
    .AddWorkflow<MoneyTransferWorkflow>();                   // Register your workflow

  . . .
  
  using var worker = new TemporalWorker(client, workerOptions);
  ```
  
    That's it. Now your solution is compatible with WF graph generation. Your WF worker is still as normal as it was before the change. The only change is that it is now capable of building the graph of your WF if it is executed in the graph-building mode. Thus in the graph-generation mode, the WF actions are mocked at runtime and instead the graph definition with the action names as graph nodes is generated. 

- This is how you can switch between normal and graph-generation modes based on CLI arguments of your worker process.

  ```c#
  bool isBuildingGraph = args.Contains("-graph");

  if (isBuildingGraph)
  {
      interceptor.Context = new (
          IsBuildingGraph: true,
          ExitAfterBuildingGraph: true,
          GraphOutputFile: typeof(MoneyTransferWorkflow).Assembly.Location.ChangeExtension(".graph"));

      await workerOptions.ExecuteWorkerInMemory(
          (MoneyTransferWorkflow wf) => wf.RunAsync(null));
  }
  else
  {
      // normal execution
      . . .
  ```

  When the graph is generated its definition (see code above) is written in the `*.graph` file next to the worker assembly file.

Note, that you can also generate the graph when you run your worker in the normal mode. You only need to supply `Temporalio.Graphs.GraphBuilingContext` as input for your workflow when you start it. The result of such a workflow will be the graph definition. See the [samples page](https://github.com/oleg-shilo/Temporalio.Graphs/wiki/Samples#moneytransfer-graph-client) for that.

When it comes to the way the WF grap is defined it needs to be simple and easy to work with format/syntax. In _Temporalio.Graph_ the primary syntax for graphs is Mermaid. Below is an example of the graph built for a sample WF:

WF graph definition:

   ````markdown
   ```mermaid
   flowchart LR
   s((Start)) --> Withdraw --> 0{NeedToConvert} -- yes --> CurrencyConvert --> 1{IsTFN_Known} -- yes --> NotifyAto --> Deposit --> e((End))
   1{IsTFN_Known} -- no --> TakeNonResidentTax --> Deposit
   0{NeedToConvert} -- no --> 1{IsTFN_Known}
   ```
   ````

As you can see _Temporalio.Graphs_ can even handle WF Decision nodes that are not natively supported by Temporal. _Temporalio.Graphs_ can also integrate Temporal signals (WaitCondition) even though it is not naturally present in a typical WF graph. See [Architectural Considerations page](https://github.com/oleg-shilo/Temporalio.Graphs/wiki/Architectural-Considerations#decision-nodes).

The same WF graph definition visualization with Mermaid rendered:

   ```mermaid
   flowchart LR
   s((Start)) --> Withdraw --> 0{NeedToConvert} -- yes --> CurrencyConvert --> 1{IsTFN_Known} -- yes --> NotifyAto --> Deposit --> e((End))
   1{IsTFN_Known} -- no --> TakeNonResidentTax --> Deposit
   0{NeedToConvert} -- no --> 1{IsTFN_Known}
   ```  

This repository contains the complete graph generation output [MoneyTransferWorkflow.grap](https://github.com/oleg-shilo/Temporalio.Graphs/blob/main/Samples/MoneyTransferWorker/MoneyTransferWorkflow.graph) that is produced by building the worker project in release mode. This is the same way you may want to integrate the generation of the static WF graph/diagram in your CI. 

Note, that the complete graph generation output contains, unless some of these outputs are disabled: 
- Mermaid definition of the graph
- The list of all graph unique execution paths
- The graph validation warnings (e.g. activities defined in the WF but not executed during the run)

You can control what content should be included in the graph output (e.g. limit output to Mermaid content only, enable validation).

### How much mocking do you need

The whole graph-building approach is based on the idea of mocking. You run your WF in a special mode where instead of executing your business logic the the WF actions are not executed but visited/touched. Thus the interceptor receives the request to execute the action, checks if the mode is building a graph but not a normal execution, records which action was requested and returns immediately without executing the action. This is how the default mocking works. Effectively it is the interceptor who does the mocking.

This approach is simple and works very well. However, it will not work if one WF action (action-A) invokes another action (action-B). Simply because action-B will never be requested since action-A was not executed but mocked. If you are facing such a situation then you can shift mocking to the WF actions themselves. In this mode, all actions **will be** executed, but since you do not want your business logic (e.g. reading files from the folder) to be executed you will need to mock the action implementation. 

```c#
[Activity]
public async Task<string> SampleActivityAsync(string dir)
{
    if (GraphBuilder.IsBuildingGraph)
    {
        // mock the business logic
        return "";
    }

    // your normal business logic
    . . .
}
```

## Graph generation compatible Workflow Definition 

Note, that a WF decision is a special type of WF action (step) that requires a special way of declaring it. This is because Temporal does not recognise Decision as a first-class citizen but instead lets the user encode WS decision nodes as simple programming language conditional statements. This works quite well as Temporal is not concerned about the graphs but only logs. 

However, if you are building the graph and want to capture the decision node then you need to encode it as an Activity that returns either `"True"` or `"False"` strings. You will also need to mark this activity with a new attribute `DecisionAttribute`:

```c#
[Activity]
[Decision]
public static string NeedToConvert(PaymentDetails details)
{
    return (details.Currency != "AUD").ToString();
}
```

And this is how you can use this DecisionActvity:

```c#
bool needToConvert = await WF.Decision(() => BankingActivities.NeedToConvert(details));

if (needToConvert)
{
    await ExecuteActivityAsync(
        () => BankingActivities.CurrencyConvertAsync(details), options);
}
```

Some other syntactical alternatives as well as support for Temporal WaitContioions are described in the [Architectural Considerations page](https://github.com/oleg-shilo/Temporalio.Graphs/wiki/Architectural-Considerations).

### Graphs Output

When the graph output is a text that consists of three sections as in the [graph file](https://github.com/oleg-shilo/Temporalio.Graphs/blob/main/Samples/MoneyTransferWorker/MoneyTransferWorkflow.graph) captured in this repository.

1. The first section is the actual WF graph. This is the primary graph generation result. In the section text, each line represents a graph's unique path. If there is no decision node in the WF graph then there is only one path possible. The path definition is captured in this simple format:

   ```
   Start > step1_name > ... > stepN_name > End
   ```

   The decision nodes are just as ordinary nodes (steps) but since decisions have richer execution context their names include the decision id and the result (yes or no):
   
   ```
   id{Name}:result
   ```

   The decision result defines the execution outcome - a single graph path. The amount of possible WF paths is the amount of all permutations of the decisions in the WF. Thus if there are two decisions to be made at runtime then there are four possible execution paths (graph paths). Thus the graph section will have four lines in total. 

   ```txt
   Start > Withdraw > 0{NeedToConvert}:yes > CurrencyConvert > 1{IsTFN_Known}:yes > NotifyAto > Deposit > End
   Start > Withdraw > 0{NeedToConvert}:yes > CurrencyConvert > 1{IsTFN_Known}:no > TakeNonResidentTax > Deposit > End
   Start > Withdraw > 0{NeedToConvert}:no > 1{IsTFN_Known}:yes > NotifyAto > Deposit > End
   Start > Withdraw > 0{NeedToConvert}:no > 1{IsTFN_Known}:no > TakeNonResidentTax > Deposit > End
   ```

   You can use the graph definition to visualize WF in the front-end app. Parsing/interpreting the definition is quite easy due to the very simple syntax.

2. The second section contains the primary syntax of the WF definition - Mermaid syntax. It is a great way to verify the accuracy of the generated graph. It can also be used as a foundation for visualization of the live workflow (see interactive [visualization sample](https://www.cs-script.net/Temporalio.Graphs/Samples/wf.mermaid.sim.html)). 

If you only want to verify the accuracy of the graph then paste the section content in any Mermaid rendering host. IE GitHub markdown document renders Mermaid diagrams natively. Below is the Mermaid specification from the screenshot above that is rendered by Github: 

   ````markdown
   ```mermaid
   flowchart LR
   s((Start)) --> Withdraw --> 0{NeedToConvert} -- yes --> CurrencyConvert --> 1{IsTFN_Known} -- yes --> NotifyAto --> Deposit --> e((End))
   1{IsTFN_Known} -- no --> TakeNonResidentTax --> Deposit
   0{NeedToConvert} -- no --> 1{IsTFN_Known}
   ```
   ````

   ```mermaid
   flowchart LR
   s((Start)) --> Withdraw --> 0{NeedToConvert} -- yes --> CurrencyConvert --> 1{IsTFN_Known} -- yes --> NotifyAto --> Deposit --> e((End))
   1{IsTFN_Known} -- no --> TakeNonResidentTax --> Deposit
   0{NeedToConvert} -- no --> 1{IsTFN_Known}
   ```

3. The third section contains validation results. The validation is performed at the end of the graph generation. The validation is a simple technique of verifying that all the Temporal Actions defined in the assembly are captured in the graph. If not, then it may mean that you made a mistake in your WF definition or just have some not needed WF actions defined.

   ```
   WARNING: the following activities are not present in the full WF graph:
   Temporalio.MoneyTransferProject.MoneyTransferWorker.BankingActivities.RefundAsync,
   Temporalio.MoneyTransferProject.MoneyTransferWorker.BankingActivities.DeliberatelyAbandonedActivityAsync
   ```

## How it works under the hood

The idea behind WF graph generation is quite simple. All WF actions are the nodes (steps) in the WF graph. Thus if you execute the WF from the start to the end and record the names of teh actions being executes, you have a complete accurate graph path. The only thing that you need to take care of is to avoid executing the WF action business logic during the graph building execution.

```mermaid
%%{init: {"sequence": {"mirrorActors": false}} }%%

sequenceDiagram
   actor client as WF Client
   participant worker as Worker
   participant wf-int as WF Interceptor
   participant wf as WF
   participant act-int as Activity Interceptor
   participant act as Activities
   participant graph as Graph Generator

   %% ---------------------------------

   worker ->>+ worker: Setup Interceptor
   
   Note over worker,graph: Production  execution
   client ->> worker: Start WF 
   
   worker ->> wf-int: WF entry-point 
   activate wf-int
   wf-int ->> wf: Run WF
   activate wf
   loop Every WF activity
      wf ->> act-int: Activity 
      activate act-int
      act-int ->> act: Activity 
   end
   deactivate act-int
   deactivate wf
   deactivate wf-int

   %% ---------------------------------

   Note over worker,graph: Building a graph
   client ->> worker: Start WF (IsBuildingGraph: true)

   worker ->> wf-int: WF entry-point 
   activate wf-int
   wf-int ->> wf: Run WF
   activate wf
   loop Every WF activity
      wf ->> act-int: Activity 
      activate act-int
      act-int ->> graph: Add graph step 
   end
   deactivate act-int
   deactivate wf
   deactivate wf-int
```
