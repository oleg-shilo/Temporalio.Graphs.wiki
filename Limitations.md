The concept of recording steps and encoding them as nods of the mermaid diagram is robust and can even handle scenarios that are not compatible with DAG. Thus while DAG does not support reentrance in an activity within a given workflow, the Temporal graph builder will diligently record all activity visits as long as the WF engine can orchestrate them. IE if the WF executes steps 1, 2, 3 and then repeats it again before exiting, it will be nicely captured like this:

````markdown
```mermaid
flowchart LR
s((Start)) --> Step-1
Step-1 --> Step-2
Step-2 --> Step-3
Step-3 --> Step-1
Step-1 --> Step-2
Step-2 --> Step-3
Step-3 --> e((End))
```
````  

```mermaid
flowchart LR
s((Start)) --> Step-1
Step-1 --> Step-2
Step-2 --> Step-3
Step-3 --> Step-1
Step-1 --> Step-2
Step-2 --> Step-3
Step-3 --> e((End))
```  
Meaning that Temporalio.Graphs can happily handle reentrance or even recursion.

However, things become more complicated if the recursion involves the decision-making nodes. 
Imagine the WF that implements a retry if the activity fails. 
Recording the executed (un-mocked) is not a problem. IE if there is no error then we have:
```mermaid
flowchart LR
s((Start)) --> Calculate
Calculate --> err{Error Detected?} 
err{Error Detected?}  -- no --> e((End))
```
If the error is detected once and we immediately recover, then:
```mermaid
flowchart LR
s((Start)) --> Calculate
Calculate --> err{Error Detected?} 
err{Error Detected?}  -- yes --> Calculate
Calculate --> err{Error Detected?} 
err{Error Detected?}  -- no --> e((End))
```

However, because we are building a graph that captures all possible decision branches (e.g. CI) we need to run the mocked workflow with the decision outcome being a pure permutation of statistically possible outcomes. Thus the scenario above will be translated into two mocked workflow executions (paths): one with the error being detected and another one with no error. 

If the mocking outcome is `true` we may stuck in the infinite loop (e.g. error is always detected). 

Technically speaking it's not a problem but a correct depiction of the possible runtime scenario. If your code is not resilient you can stuck in the infinite loop in the production and in CI (e.g. building the graph). On a practical level, you may need to put very pragmatic safeguards to avoid such situations (e.g. do not retry more than once if we are in the graph-building/mocking mode).






