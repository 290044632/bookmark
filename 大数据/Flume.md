
```mermaid
graph  LR
    A("Flume")
    A-->|What|What[["一个分布式的、可靠的、可用的系统"]]
    A-->|Purpose|Purpose[["将不同来源的大量日志数据收集、聚合到一个集中的数据存储"]]-->PurposeNote@{ shape: braces, label: "不仅仅是日志数据哦，由于数据源可定制，可以理解为支持任何数据" }
```

```mermaid
graph  TB
    subgraph A["Flume Architecture"]
        Web("WebServer")
        Web-.->WebNote@{ shape: braces, label: "外部数据源，可称之为Event Publisher" }
        subgraph Agent["Flume Agent"]
            Source("Source")
            Source-.->SourceNote@{ shape: braces, label: "1.数据输入组件，可称之为Event Subscriber; 
            2.可定制，需与外部数据源保持相同的数据协议" }
            Interceptor("Interceptor")
            Interceptor-.->InterceptorNote@{ shape: braces, label: "拦截器，可对事件进行修改、丢弃，链式调用" }
            Selector("Selector")
            Selector-.->SelectorNote@{ shape: braces, label: "Channel选择器，决定事件发送到那一个channel，可实现负载均衡等" }
            Channel("Channel")
            Channel-.->ChannelNote@{ shape: braces, label: "数据通道，负责数据队列" }
            Processor("Sink Processor")
            Processor-.->ProcessorNote@{ shape: braces, label: "将多个sink打包成一个组，实现负载均衡、故障恢复等" }
            Sink("Sink")
            Sink-.->SinkNote@{ shape: braces, label: "可定制化的数据输出组件，负责将数据发送到目的地" }
            Source-->|"Tx Commit/Rollback(事务保证可靠性)"|Channel
            Source-.->Interceptor
            Interceptor-.->Selector
            Selector-.->|1..*|Channel
            Channel-.->Processor
            Processor-.->Sink
            Channel-->|"Tx Commit/Rollback(事务保证可靠性)"|Sink  
        end
        HDFS("HDFS")
        HDFS-.->HDFSNote@{ shape: braces, label: "1.外部数据存储，存储类型决定了Sink的类型；
        2.也可以是Flume Agent，以此循环多次，构成一个复杂流程" }
    end
    Web-->|Flume Event|Source
    Sink-->HDFS
    
    classDef subcomponent stroke-dasharray: 5 5,stroke-width:4px;
    class Interceptor,Selector,Processor subcomponent
```