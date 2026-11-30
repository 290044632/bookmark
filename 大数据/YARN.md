
```mermaid
graph LR
  A(("YARN"))
  A-->|What|B["Hadoop集群资源管理和任务调度框架"]-->|Core Thought|B1>"将资源管理和作业调度/监控的功能拆分成单独的守护进程"]
  A-->C["Concept / 组件"]
  C-->C1{{"RM(Resource Manager，资源管理器)"}}
  C1-->|Responsibility|C11>"集群资源的总调度中：负责资源的分配、应用的队列、权限、调度策略等职责"]
  C-->C2{{"NM(NodeManager，节点管理器)"}}
  C2-->|Responsibility|C21>"节点机器的资源管家：负责本节点上的任务执行和资源管理"]
  C-->C3{{"AM(ApplicationMaster)"}}
  C3-->|Responsibility|C31>"每个应用的主控制进程：负责与RM通信，获取资源，管理容器，监控应用状态"]
  C-.->C4{{"Container(容器)"}}
  C4-->|Responsibility|C41>"YARN中的资源抽象，应用的运行时环境"]
```

```mermaid
%% YARN集群中各组件之间的关系
graph LR
    subgraph YARN Cluster 
        direction LR
        A["RM（Resource Manager）"]
 
            subgraph NM1["Node Manager 1"]
                NMC1{{"Container 1"}}
                NMC2{{"Container 2"}}
                NMCN{{"Container N"}}
                AM("AM")
                JOB1("Task / Executor")
                JOBN("Task / Executor")
                AM -->|1..1 / run within| NMC1
                JOB1 -->|1..1 / run within| NMC2
                JOBN -->|1..1 / run within| NMCN
            end
            subgraph NMN["Node Manager N"]
                NMNC1{{"Container 1"}}
                NMNC2{{"Container 2"}}
                NMNCN{{"Container N"}}
                NMNJOB1("Task / Excutor")
                NMNJOB2("Task / Executor")
                NMNJOBN("Task / Executor")
                NMNJOB1 -->|1..1 / run within| NMNC1
                NMNJOB2 -->|1..1 / run within| NMNC2
                NMNJOBN -->|1..1 / run within| NMNCN
            end
            APP[["Application"]]
            APP -.-|1..1 / contains | AM
            APP -.-|1..* / contains | JOB1
            APP -.-|1..* / contains | JOBN
            APP -.-|1..* / contains | NMNJOB1
            APP -.-|1..* / contains | NMNJOB2
            APP -.-|1..* / contains | NMNJOBN

        NM1 -->|1..* / Heartbeat / Report| A
        NMN -->|1..* / Heartbeat / Report| A
        AM -..->|request| A
        AM --> |Start Container|NMN
        JOB1 -->|Heartbeat / Report| AM
    end

    classDef optional stroke-dasharray: 5 5, color:red
    class APP optional
    
    %% Task / Executor需要向AM报告心跳，状态等
```

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant RM as Resource Manager
    participant NM as Node Manager
    participant Container as Container
    Note right of Container: A container is merely an abstraction. It does not actively invoke AM, Task, or Excutor,<br/> instead, they run within the container
    participant AM as ApplicationMaster
    C->>RM: Submit Application
    RM->>NM: Select NM to run a container to start AM
    NM->>Container: Start Container
    Container->>AM: Run AM
    AM->>RM: Register with RM, Request Resources
    RM->>AM: Allocate container
    AM->>NM: Start Container Command
    NM->>Container: Start Container
    Container->>Container: Run Task / Executor
    Container->>AM: Report Status
    NM->>RM: Report Status
    Note over NM,Container: 10 and 11 run in parallel and start reporting as soon as the corresponding resources are activated

```

```mermaid
graph LR
    A(("RM"))
    A-->|Contains|B["Scheduler \n(调度器)"]
    A-->|Contains|C["ApplicationsManager \n(应用管理器)"]
    B-->|功能|B1("负责根据容量、队列等常见限制，将资源分配给各种正在运行的应用程序")
    B-->|特点|B2("1.纯粹是一个调度器，它不会对应用程序的状态进行任何监控或跟踪。
    2.不保证会重启因应用程序故障或硬件故障而失败的任务。
    3.调度器具有可插拔策略机制。")
    C-->|功能|C1("负责接收作业提交，协商用于执行特定应用程序 AM 的第一个容器，并在 AM 容器发生故障时提供重启服务。")
```