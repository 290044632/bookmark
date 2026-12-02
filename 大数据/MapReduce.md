
```mermaid
graph LR
  A["MapReduce"]
  A-->|What|B>"是一个软件框架：使用户能够轻松编写应用程序，以可靠且容错的方式在大型集群（数千个节点）的通用硬件上并行处理海量数据（数 TB 级数据集）。"]
```

```mermaid
%% MapReduce工作流程图
sequenceDiagram
    autonumber
    actor A as Client
    participant M1 as MapReduce
    participant Map as Map Task
    participant Reduce as Reduce Task
    note over Map,Reduce: Map and Reduce task also run in parallel
    participant O as Output
    A->>M1: Submit Job
    activate M1
    M1->>M1: splits the input data-set into independent chunks
    par Map Task
        M1->>Map: Map Task process chunk 1
        Map->>Map: output
        note right of Map: shuffle / sort (sorts the intermediate data by key)<br/>The output is written to the local disk file
        M1->>Map: ... ...
        Map->>Map: output
    end
    par Reduce Task
        Reduce->>Map: Reduce Task pull and process input data
        Reduce->>O: output
        Reduce->>Map: ... ...
        Reduce->>O: output
    end
    note right of O: The output is the abstract file system HDFS, database, etc
    deactivate M1
    
```

```mermaid
graph LR
    subgraph name["Input and Output types of a MapReduce job:  key-value pairs"]
    direction LR
        A((input)) -->|"&lt;k1,v1>"| B((map)) -->|"&lt;k2,v2>"| C((combine)) --> |"&lt;k2,v2>"|D((reduce)) -->|"&lt;k3,v3>"| E((output))
    end

```

