## MoneyTransfer
[Samples/MoneyTransferWorker](https://github.com/oleg-shilo/Temporalio.Graphs/tree/main/Samples/MoneyTransferWorker)

This Temporal workflow sample is taken practically without any changes from this [.NET project template sample](https://github.com/temporalio/money-transfer-project-template-dotnet/tree/main) created by the Temporal team.

`MoneyTransferWorker` project implements the actual workflow and the worker initialization routine. 

The only changes to the original code are:
- Minor workflow definition changes to accommodate workflow graph nodes, which have no direct equivalent in Temporal (e.g.decisions).
- Project post-build event that emits a workflow definition file during Release build.

## Mermaid Visualization Sample

[Samples/wf.mermaid.sim.html](https://github.com/oleg-shilo/Temporalio.Graphs/blob/main/Samples/wf.mermaid.sim.html)

This is a deliberately minimalist static page with no runtime dependencies except the Mermaid rendering library.
This sample demonstrates how to integrate Mermaid diagrams in the HTML content and implement interactive behavior (e.g. clickable nodes)

This page is a great way to verify the accuracy of the graph generated with Temporalio.Graphs. See the [live interactive demo](https://www.cs-script.net/Temporalio.Graphs/Samples/wf.mermaid.sim.html)). 


## MoneyTransfer.Graph.Client

![image](https://github.com/user-attachments/assets/05e20234-4719-4aa7-8538-266da14ff921)



