Temporal (out of the box) only offers the workflow visualization for the already executed steps - Timeline View. This creates a capability gap for the UI scenarios when it is beneficial to see the whole workflow scene regardless of how far the execution progressed. Temporalio.Graphs project is an attempt to fill this gap. 

This .NET package (Temoralio .NET extension) allows executing a normal workflow offline in mocked mode (e.g. during the CI build), generating a complete end-to-end graph based on the activities being visited/touched. The graph is encoded as Mermaid Diagrams syntax, which makes it easy to integrate into both product documentation and production live visualization (e.g. Dashboard).

Apart from simple straight workflows, the supported scenarios include decision nodes and loops. The product comes with graph generation samples and a concept dashboard that demonstrates how to use the generated diagram on the web page to indicate the workflow progress based on the data retrieved from the live (demo) system.  

![temporal](https://github.com/user-attachments/assets/da7937e7-d672-40ae-b63d-a9103ab5f0d9)
