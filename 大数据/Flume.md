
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
        subgraph Agent["Flume Agent"]
            Source("Source")
            Channel("Channel")
            Sink("Sink")
            Source-->Channel
            Channel-->Sink  
        end
        HDFS("HDFS")
    end
    Web-->Source
    Sink-->HDFS
```