
```mermaid
graph LR
  A["Hive"]
  A-->|What|B>"数据仓库软件：便于读取、写入和管理分布式存储中的大型数据集，并使用 SQL 语法进行查询。"]
  A-->|特点|C{{"没有Hive专属的文件存储格式；
  通过扩展 Connector 支持各种存储文件格式"}}
  A-->|适用场景|D{{"适用于传统的数据仓库任务，非在线事务处理（OLTP）工作"}}
  A-->|设计目标|E{{"旨在最大限度地提高可扩展性（通过动态地向 Hadoop 集群添加更多机器来横向扩展）、性能、可扩展性、容错性以及与其输入格式的松耦合性。"}}

```

```mermaid
graph LR
    A("Hive")
    subgraph Component
        A1{{"UI / CLI"}}
        A2{{"Driver"}}
        A3{{"Compiler"}}
        A4{{"Metastore"}}
        A5{{"Execution Engine"}}
    end
    A-->A1-->|explain|A11[["用户可通过用户界面向系统提交查询和其他操作。"]]
    A1-.->|"Deprecated / Replaced by UI/CLI + HiveServer2 (HS2)"|A12("WebHCat")
    A12-.->|explain|A121[["提供Web服务，可用于运行 Hadoop MapReduce（或 YARN）、Pig 和 Hive 作业。您还可以使用 HTTP（REST 风格）接口执行 Hive 元数据操作。"]]
    A-->A2-->|explain|A21[["接收查询的组件。该组件实现了会话句柄的概念，并提供基于 JDBC/ODBC 接口的执行和获取 API。"]]
    A-->A3-->|explain|A31[["负责解析查询并生成执行计划（对不同的查询块和查询表达式进行语义分析，并最终借助从元数据存储中查找的表和分区元数据生成执行计划）"]]
    A-->A4-->|explain|A41[["负责存储和管理元数据（存储仓库中各种表和分区的所有结构信息，包括列和列类型信息、读写数据所需的序列化器和反序列化器以及存储数据的相应HDFS文件）"]]
    A4-.->|Merged into the Metastore|A42("HCatalog")
    A42-.->|explain|A421[["是 Hadoop 的表和存储管理层，它使用户能够使用不同的数据处理工具（包括 Pig 和 MapReduce）更轻松地在网格上读取和写入数据。"]]
    A-->A5-->|explain|A51[["执行编译器创建的执行计划。"]]

```

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI
    participant Driver
    participant Compiler
    participant Metastore
    participant ExecutionEngine
    participant Hadoop
    User->>UI: Submit Query
    UI->>Driver: executeQuery / Calls the execute interface （JDBC/ODBC)
    Driver->>Compiler: getPlan / Creates a session handle for the query and sends the query to the compiler
    Compiler->>Metastore: Get Metadata
    Metastore-->>Compiler: Return Metadata
    Compiler-->>Compiler: Generate Execution Plan
    Compiler->>Driver: sendPlan / Send execution plan
    Driver->>ExecutionEngine: executePlan / Executes the query plan
    ExecutionEngine->>Metastore: Get Metadata / metaDataOps for DDLs
    Metastore-->>ExecutionEngine: Return Metadata
    ExecutionEngine->>Hadoop: Execute Job
    Hadoop-->>ExecutionEngine: Job Completion
    UI->>Driver: fetchResults / Retrieves query results
    Driver->>ExecutionEngine: fetchResults / Retrieves query results
    ExecutionEngine->>Hadoop: fetchResults / Retrieves query results
    Hadoop-->>ExecutionEngine: Return Results
    ExecutionEngine-->>Driver: Return Results
    Driver-->>UI: Return Results
```

```mermaid
graph LR    
    A(("Hive"))
    A-->|Component / Combine|A1{{"HCatalog"}}-->|explain|A11[["是 Hadoop 的表和存储管理层，它使用户能够使用不同的数据处理工具（包括 Pig 和 MapReduce）更轻松地在网格上读取和写入数据。"]]
    A-->|Component / Deprecated|A2{{"WebHCat"}}-->|explain|A21[["提供Web服务，可用于运行 Hadoop MapReduce（或 YARN）、Pig 和 Hive 作业。您还可以使用 HTTP（REST 风格）接口执行 Hive 元数据操作。"]]

```

```mermaid
graph LR
  A["Hive SQL"]
  A-->|Support|A1{{Standard SQL}}
  A1-->|Include|A11[[SQL:2003]]
  A1-->|Include|A12[[SQL:2011]]
  A1-->|Include|A13[[SQL:2016]]
  A-->|Extend|A2("Defined Functions")
  A2-->|Include|A21[["UDFs（user defined functions）"]]
  A2-->|Include|A22[["UDAFs（user defined aggregate ）"]]
  A2-->|Include|A23[["UDTFs（user defined table functions）"]]
```