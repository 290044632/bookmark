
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
        Driver -.->|解释| Driver_node@{ shape: braces, label: "1.运行应用程序的main()函数并创建 SparkContext的过程
        2.构建DAG、划分Stage、生成并调度Task" }
        subgraph Job
            subgraph Stage
                direction RL
                JTask1("Task...1")
                JTaskN("Task...N")
                JTask1 & JTaskN -.->|解释| JTask_note@{ shape: braces, label: "任务是发送给executor执行计算的基本单位" }
            end
        end
        Job -.->|解释| Job_note@{ shape: braces, label: "由多个任务(Task)组成的并行计算，响应Spark操作（Action，例如 save、collect）而生成" }
        Stage -.->|解释| Stage_note@{ shape: braces, label: "每个作业(Job)被分解为更小的任务集，称之为阶段，阶段之间相互依赖（类似MapReduce中的map和reduce阶段）" }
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
    Application -->|运行容器（Executor的物理运行节点）| Worker
%%    classDef virtual_node stroke-dasharray: 5 5, color:red,stroke:red
%%    class Job,Stage virtual_node
```

[//]: # (```mermaid)

[//]: # (---)

[//]: # (config:)

[//]: # (  flowchart:)

[//]: # (    curve: basis)

[//]: # (---)

[//]: # (graph LR)

[//]: # (    A&#40;"Spark Application"&#41;)

[//]: # (    B&#40;"Driver program / 驱动程序"&#41;)

[//]: # (    B -->|作用| B_NOTE@{ shape: braces, label: "1.运行用户写的main函数)

[//]: # (2.负责定义Spark应用逻辑、创建RDD、触发行动操作，并把任务调度到集群上)

[//]: # (3.任务的执行是在集群节点上，而不是在Driver单机上执行&#40;单机模式除外&#41;，Driver只是负责任务的调度" })

[//]: # (    C&#40;"Executor / 执行器"&#41;)

[//]: # (    C -->|作用| C_NOTE@{ shape: braces, label: "1.负责以线程池的形式执行Driver分发的任务&#40;Task&#41;)

[//]: # (2.把RDD分区数据缓存在自己的内存/磁盘)

[//]: # (3.上报Task状态和心跳给Driver)

[//]: # (4.保存广播变量的副本" })

[//]: # (    A -->|1 . . 1| B)

[//]: # (    A -->|1 . . *| C)

[//]: # (```)

```mermaid
graph LR
    A("Spark")
    B["RDD"] -->|What| B_NOTE@{ shape: braces, label: "1.  Resilient Distributed Dataset，弹性分布式数据集
    2.RDD是分区存储在集群上、可并行处理的数据集合
    3.它可以从Hadoop文件系统或其他Hadoop支持的文件系统或本地集合创建并转换
    4.可放入内存缓存复用，并在节点故障时自动恢复"}
    B -->|Feature| B1_NOTE@{ shape: braces, label: "1. RDD是不可变的，每次转换都会生成一个新的RDD
    2. RDD是惰性的，只有遇到动作(Action)才会触发计算" }
    C["shared variables"]
    A -->|Core abstract| B
    A -->|Second abstract| C
    C --> C1{{"Broadcast Variables/广播变量"}} --> C1_NOTE@{ shape: braces, label: "用于在所有节点上将值缓存到内存中" }
    C --> C2{{"Accumulators/累加器"}} --> C2_NOTE@{ shape: braces, label: "用于计数累加(操作需满足交换律和结合律)" }
```

