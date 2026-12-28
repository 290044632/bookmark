
```mermaid
graph LR
    subgraph Arch["Spark Cluster architecture"]
    direction LR
        subgraph Driver["Driver program"]
            Context("SparkContext")
        end
        CM["Cluster Manager"]
        subgraph Worker1["Worker Node 1"]
           subgraph Executor1["Executor"]
            direction TB
               Cache1("Cache")
               Task1("Task")
               TaskN("Task")
           end
        end
        subgraph Worker2["Worker Node N"]
            subgraph Executor2["Executor"]
                direction TB
                Cache2("Cache")
                Task2("Task")
                Task2N("Task")
            end
            Executor2-->Executor2_NOTE@{ shape: braces, label: "为保持图形清晰简单此处省略部分实现，其细节与其它节点行为一致" }
        end
    end
    Context <-->|"Step1.申请资源"| CM
    CM <-->|"Step2.分配资源，通知worker启动Executor"|Worker1
    CM <-->|"Step2.分配资源，通知worker启动Executor"| Worker2
    Context<==>|"Step3.调度任务到分配到的Executor1...ExecutorN"|Executor1
    Executor1<-.->|"Broadcast blocks P2P（TorrentBroadcast）"|Executor2
    Executor1 <-.->|"Executor -> Driver Accumulators/Driver -> Executor Broadcast variables"|Driver
    Executor1 -.->|"心跳/状态报告"|Context
```

```mermaid
---
config:
  flowchart:
    curve: basis
---
%% Spark中各个核心名词的解释、关系图
graph LR
    subgraph Application
        direction LR
        Driver("Driver program")
        Driver -.->|解释| Driver_node@{ shape: braces, label: "1.运行应用程序的main()函数并创建SparkContext的进程
        2.构建DAG、划分Stage、生成并调度Task" }
        subgraph Job
            subgraph Stage
                direction LR
                JTask1("Task...1")
                JTaskN("Task...N")
                JTask1 & JTaskN -.->|解释| JTask_note@{ shape: braces, label: "任务是发送给executor执行计算的基本单位" }
                JTask1<-.->|1..1|Partition("Partition")-.->|解释| Partition_note@{ shape: braces, label: "1.分区是RDD的最小划分单位（并行度最基本单位）
                2.一个分区由对应的一个Task执行" }
            end
        end
        Job -.->|解释| Job_note@{ shape: braces, label: "1.由多个任务(Task)组成的并行计算，响应Spark操作（Action，例如 save、collect）而生成
        2.一个Action会触发一个Job的执行，一个Application可以包含多个Job" }
        Stage -.->|解释| Stage_note@{ shape: braces, label: "每个作业(Job)被分解为多个更小的阶段(Stage)，阶段之间相互依赖（类似MapReduce中的map和reduce阶段）" }
        Driver -->|Action触发| Job
        subgraph Executor["Executor[1...N]"]
            Task1("Task...1")
            TaskN("Task...N")
            Cache("Cache")
        end
        Executor -.-> Executor_note@{ shape: braces, label: "1.在工作节点上为应用程序启动的进程，负责运行任务并将数据保存在内存或磁盘存储中
        2.一个应用程序可以有多个执行器
        3.上报Task状态和心跳给Driver
        4.保存广播变量的副本" }
    %%        JTask1-->Executor
        Driver -->|发送任务| Executor
    end
    Application -.->|解释| Application_note@{ shape: braces, label: "基于Spark构建的用户程序，由集群上的驱动程序和执行器组成" }
    Application -->|物理形态| ApplicationJar{{"Application Jar"}} -.->|" 解释 "| ApplicationJar_note@{ shape: braces, label: "包含用户Spark程序的JAR文件，可以理解为Application的物理表现形式" }
    Worker((("Worker Node[1...N]")))
    Worker -.->|解释| Worker_note@{ shape: braces, label: "1.集群中运行应用代码的任意节点
    2.一个集群可以有多个工作节点" }
    Application -->|运行载体（进程或容器，Executor的物理运行节点）| Worker
    Deploy("Deploy mode")-.->|解释|Deploy_note@{ shape: braces, label: "1.部署模式决定了Driver程序运行的位置
    2.“Cluster”模式下Driver运行在Worker节点上（YARN/K8s下为容器/Pod，Standalone下为Worker进程空间）
    3.“Client”模式下Driver运行在提交作业的客户端上" }
    Deploy---|部署模式|Application
```

```mermaid
graph LR
    A("Spark")
    B["RDD"] -->|What| B_NOTE@{ shape: braces, label: "1.  Resilient Distributed Dataset，弹性分布式数据集
    2.RDD是分区存储在集群上、可并行处理的数据集合
    3.它可以从Hadoop文件系统或其他Hadoop支持的文件系统或本地集合创建并转换
    4.可放入内存缓存复用，并在节点故障时自动恢复"}
    B -->|Feature| B1_NOTE@{ shape: braces, label: "1. RDD是不可变的，每次转换都会生成一个新的RDD
    2. RDD是惰性的，只有遇到动作(Action)才会触发计算" }
    B-->B2((("operations/操作类型")))
    B21{{"transformations/转换"}}-.->|解释| B21_NOTE@{ shape: braces, label: "1.从现有数据集创建新的数据集
    2.转换操作是惰性的，只有遇到动作操作才会触发计算" }
    B22{{"actions/动作"}}-.->|解释| B22_NOTE@{ shape: braces, label: "1.对数据集运行计算后向驱动程序返回值
    2.多次动作可能会触发转换操作的重新运行，可通过cache()或persist()方法缓存中间结果" }
    B2--> B21 & B22
    B2-.->B23{{"Shuffle"}}-.->|解释| B23_NOTE@{ shape: braces, label: "1.重新分配数据的机制，它可以将数据以不同的方式分组到不同的分区中
    2.通常涉及在执行器和机器之间复制数据，因此 shuffle 是一项复杂且成本高昂的操作" }
    C["shared variables"]
    A -->|Core abstract| B
    A -->|Second abstract| C
    C --> C1{{"Broadcast Variables/广播变量"}} --> C1_NOTE@{ shape: braces, label: "用于在所有节点上将值缓存到内存中" }
    C --> C2{{"Accumulators/累加器"}} --> C2_NOTE@{ shape: braces, label: "用于计数累加(操作需满足交换律和结合律)" }

    classDef optional_red stroke-dasharray: 5 5 color:red,stroke:red
    class B23,B23_NOTE optional_red
```

```mermaid
block
    columns 1
    block: DList:1
        DL["输入数据"]
        One["Hello World"]
        Two["Hello Spark"]
        Three["Hello Java"]
    end
    blockArrowId1<["&nbsp;&nbsp;&nbsp;"]>(down)
    block: RCList:1
        RC["代码"]
        sc["sc.parallelize(lines, 2)"]
        flatMap["flatMap()"]
        mapToPair["mapToPair()"]
        reduceByKey["reduceByKey()"]
        collect["collect()"]
        sc-->flatMap
        flatMap-->mapToPair
        mapToPair-->reduceByKey
        reduceByKey-->collect
    end
    blockArrowId2<["&nbsp;&nbsp;&nbsp;"]>(down)
    block: StageList:1
        Stage["阶段"]
        Stage0["Stage0(flatMap -> mapToPair -> reduceByKey)"]
        space
        Stage1["Stage1(reduceByKey -> collect)"]
        Stage0--"Stage0的任务在Executor写Shuffle数据，Stage1的任务在Executor读Shuffle数据"-->Stage1
    end
    blockArrowId3<["&nbsp;&nbsp;&nbsp;"]>(down)
    block: TaskList:1
        columns 2
        block:TaskSubList:1
            Task["任务"]
            Task0["Task0(flatMap -> mapToPair -> reduceByKey)"]
            Task1["Task1(flatMap -> mapToPair -> reduceByKey)"]
            Task2["Stage1 Task(reduce端)"]
        end
        Driver["Driver"]:1
    end
    space
    space
    block: DEList:1
        Executor["Executor"]
    end
    Stage0--"根据sc.parallelize(lines, 2)的设置产生2个任务"-->Task0 
    Stage0-->Task1
    Stage1--"Task数等于reduceByKey输出分区数（默认不一定为2）"-->Task2
    Task0-- "将整个Task中的闭包函数+关联变量+部分数据列化打包传输" -->Executor
    Task1-- "同Task0细节一样" -->Executor
    Task2-->Executor
    Stage1-- "动作（collect）留在Driver收集、汇总" -->Driver
    Stage1-- "如果动作也有闭包含数（foreach）也会将其序列化传输" -->Executor
```
```mermaid
graph LR
    subgraph Shuffle["The internal process of shuffle"]
        subgraph MapTasks
            direction LR
            B1("map task") -->|数据有序写入| B1_memory@{ shape: datastore, label: "Memory" } -->|内存不足时| B1_spill@{ shape: doc, label: "Spill to disk" }
            BN("map task") -->|数据有序写入| BN_memory@{ shape: datastore, label: "Memory" } -->|内存不足时| BN_spill@{ shape: doc, label: "Spill to disk" }
        end
        M@{ shape: subproc, label: "Merge to single file and index file for each map task" }
        B1_spill & BN_spill -->|按目标分区排序| M
        subgraph ReduceTasks
            direction LR
            R1("reduce task")
            RN("reduce task")
        end
    %% 由于局限性这里画了双向箭头，实则箭头由reduce task指向file
        M <-->|按分区索引读取数据| R1 & RN
        subgraph F1["Situation 1"]
            direction LR
            Re1[action局部结果] -->|上报，产生全局结果| Driver((("Drvier")))
            Driver-.->|解释|Driver_note@{ shape: braces, label: "1. 此步骤不是必须的，只有当需要汇集全局结果时才进行" }
        end
%%        ReduceTasks --> F1
        subgraph F2["Situation 2"]
            direction LR
            Re2[下游RDD的一个Partition] -->|发送给下游任务| Next[["Next ShuffleMapTask"]]
        end
        ReduceTasks -->|产出结果| F1 & F2
    end

```
