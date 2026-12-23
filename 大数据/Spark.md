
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
graph LR
    A("Spark Application")
    B("Driver program / 驱动程序")
    B -->|作用| B_NOTE@{ shape: braces, label: "1.运行用户写的main函数
2.负责定义Spark应用逻辑、创建RDD、触发行动操作，并把任务调度到集群上
3.任务的执行是在集群节点上，而不是在Driver单机上执行(单机模式除外)，Driver只是负责任务的调度" }
    C("Executor / 执行器")
    C -->|作用| C_NOTE@{ shape: braces, label: "1.负责以线程池的形式执行Driver分发的任务(Task)
2.把RDD分区数据缓存在自己的内存/磁盘
3.上报Task状态和心跳给Driver
4.保存广播变量的副本" }
    A -->|1 . . 1| B
    A -->|1 . . *| C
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
    C["shared variables"]
    A -->|Core abstract| B
    A -->|Second abstract| C
    C --> C1{{"Broadcast Variables/广播变量"}} --> C1_NOTE@{ shape: braces, label: "用于在所有节点上将值缓存到内存中" }
    C --> C2{{"Accumulators/累加器"}} --> C2_NOTE@{ shape: braces, label: "用于计数累加(操作需满足交换律和结合律)" }
```

