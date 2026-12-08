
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
    A-->A5-->|explain|A51[["执行编译器创建的执行计划（发送到Hadoop相关组件执行）。"]]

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
    A("Hive")
    subgraph model["Data Model"]
        direction TB
        A1{{"Table"}}
        A2{{"Partition"}}
        A3{{"Bucket"}}
    end
    A --> A1
    A --> A2
    A --> A3
    A1-->A10{{"内部表（Managed Table）"}}
    A1-->|类似快捷方式或软链接|A11{{"外部表（External Table）"}}
    subgraph common[共同点]
    A110[["1.类似于关系型数据库中的表（如：MySQL的Table）;
    2.表可以进行筛选、投影、连接和并集操作；
    3.表的所有数据都存储在HDFS的一个目录中；
    4.表中的行也是以带数据类型的列组成，与关系型数据库中的表类似。"]]
    end
    A10-->common
    A11-->common
    subgraph diff[不同点]
        A101[["Hive既管理元数据又管理数据，如：Drop table时删除元数据的同时删除数据"]]
        A111[["Hive不管理数据（映射到外部已存在的HDFS文件），如：Drop table时只删除元数据，不删除数据"]]
    end
    A10-->A101
    A11-->A111
    A2-->|explain|A21[["1.一个表有一个或多个分区键，他们决定了如何存储数据；
    2.分区键的值决定了数据存储在HDFS中的目录结构（一个分区键对应HDFS中的一个目录）；
    3.分区类似于关系型数据库中表的一个粗粒度索引，分区裁剪（Partition Pruning）让查询速度更快；
    4.分区列是一个虚拟列，不是数据本身的一部分，是在加载时派生出来的。"]]
    A3-->|explain|A31[["1.一个表可以有多个桶，桶是文件；
    2.桶类似于关系型数据库中的细粒度索引（对指定的列计算哈希值，然后按桶数量取模）；
    3.桶可以加快查询速度（如：Join操作）；"]]
```

```mermaid
---
title: Hive Table in HDFS
config:
  treeView:
    showIcons: true
---
treeView-beta
table_dir/
  p_dt=2026-01-01/ ## partition(按日期分区，目录名称规则：分区键名=分区值)
    000000_0 ## 0号桶（文件1）
    000000_1 ## 1号桶（文件2）
    000000_2 ## 2号桶（文件3）
  p_dt=2026-02-01/ ## partition(按日期分区)
    000000_0 ## 0号桶（文件1）
    000000_1 ## 1号桶（文件2）
    000000_2 ## 2号桶（文件3）
```

```mermaid
graph LR
    A("Hive Metastore")
    A-->|What|A1["是一种以数据库（关系型数据库）或文件为后端存储的对象存储"]
    subgraph motivation["Motivation/动机"]
        M1{{"数据抽象/data abstraction"}}
        M2{{"数据发现/data discovery"}}
    end
    A-->motivation
    subgraph objects["Metastore Objects / 元数据对象"]
     direction LR
        O1{{"Database"}}--->O11[["表的命名空间，如果用户未指定表的命名空间，则默认为default"]]
        O2{{"Table"}}
%%        --->O21[["1.表的元数据包含列列表、所有者、存储和 SerDe 信息;
%%        2.可包含任何用户提供的key/value键值对数据；
%%        3.存储信息包括底层数据的位置、文件输入和输出格式以及存储信息；
%%        4.SerDe元数据包括序列化器和反序列化器的实现类以及实现所需的任何支持信息；
%%        5.所有这些信息都可以在创建表期间提供。"]]
        subgraph t_meta["Metadata / 元数据信息"]
            T1[["list of columns / 列列表"]]
            T2[["owner / 所有者"]]
            T3[["storage information / 存储信息"]]-->T31>"存储信息包括底层数据的位置、文件输入和输出格式以及存储信息"]
            T4[["SerDe information / SerDe信息"]]-->T41>"SerDe元数据包括序列化器和反序列化器的实现类以及实现所需的任何支持信息"]
            T5[["key-value / 用户提供的key/value键值对数据"]]
        end
        O2-->T1
        O2-->T2
        O2-->T3
        O2-->T4
        O2-->T5
        O3{{"Partition"}}
        subgraph p_meta["Metadata / 元数据信息"]
            P1[["own columns / 自己拥有的列"]]
            P2[["SerDe information / SerDe信息"]]
            P3[["Storage information / 存储信息"]]
        end
        O3-->P1
        O3-->P2
        O3-->P3
    end
    A-->O1
    A-->O2
    A-->O3
    subgraph U_MODEL["使用模式"]
    direction LR
        embedded["Embedded / 嵌入式模式"]-->enote>"Hive客户端使用JDBC连接"]
        remote["Remote / 远程模式"]-->rnote>"metastore使用Thrift协议提供服务"]
    end
    A-->U_MODEL
```

```mermaid
---
title: Hive Compiler Components
---
stateDiagram
    direction LR
    A:Parser/解析器
    note right of A
        将查询字符串转换为解析树表示。
    end note
    B:Semantic Analyser/语义分析器
    note right of B
        1.将解析树转换为基于块的内部查询表示，而不是操作符树，为后续优化留下空间；
        2.进行语义分析，确保查询语句的正确性和完整性；
        3.类型检查和任何隐式类型转换；
        4.如果有分区则收集分区表达式，为后期分区裁剪做准备；
        5.收集采样信息，作为元数据传递下去，为后续优化做准备；
    end note
    C:Logical Plan Generator/逻辑计划生成器
    note right of C
        1.将内部查询表示转换为逻辑计划，逻辑计划由操作符树组成；
        2.优化器来转换计划以提高性能；
    end note
    D:Query Plan Generator/查询计划生成器
    note right of D
        1.将逻辑计划转换为一系列物理（MapReduce/DAG【Directed Acyclic Graph/有向无环图】）任务；
        2.将分区/采样信息注入物理任务中；
        3.将物理任务以文件的形式落盘，然后Driver交由YARN执行；
    end note
    A-->B
    B-->C: Optimizer/优化器介入
    C-->D: Optimizer/优化器介入

```


[//]: # (```mermaid)

[//]: # (graph LR    )

[//]: # (    A&#40;&#40;"Hive"&#41;&#41;)

[//]: # (    A-->|Component / Combine|A1{{"HCatalog"}}-->|explain|A11[["是 Hadoop 的表和存储管理层，它使用户能够使用不同的数据处理工具（包括 Pig 和 MapReduce）更轻松地在网格上读取和写入数据。"]])

[//]: # (    A-->|Component / Deprecated|A2{{"WebHCat"}}-->|explain|A21[["提供Web服务，可用于运行 Hadoop MapReduce（或 YARN）、Pig 和 Hive 作业。您还可以使用 HTTP（REST 风格）接口执行 Hive 元数据操作。"]])

[//]: # ()
[//]: # (```)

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

```mermaid
ishikawa-beta
Primitive Types（原始类型）
    Numeric Types（数字类型）
         Integers（整数）
             TINYINT（1字节）
             SMALLINT（2字节）
             INT（4字节）
             BIGINT（8字节）
         Floating point numbers（浮点数）
            FLOAT（单精度）
            DOUBLE（双精度）
            DECIMAL（精确数/用户自定义比例和精度的固定点值）
    Boolean Type（布尔类型）
        BOOLEAN（TRUE/FALSE）
    String Type（字符串类型）
        STRING（字符串）
        VARCHAR（可变长度字符串/maximum length）
        CHAR（固定长度字符串/a defined length）
    Date and Time Type（日期和时间类型）
        DATE（日期）
        TIMESTAMP（不带时区的时间）
        TIMESTAMP WITH LOCAL TIME ZONE（带时区的时间）
    Binary Type（二进制类型）
        BINARY（字节序列）
```