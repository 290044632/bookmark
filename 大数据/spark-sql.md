```mermaid
graph LR
    A[Spark SQL]
    A --> DataSet("DataSet / 数据集") -->|What| A_note@{ shape: braces, label: "数据的分布式集合" }
    DataSet -->|" 特点 "| DataSet_features@{ shape: braces, label: "1.可以由 JVM 对象构建，然后使用函数转换（map、flatMap、filter 等）进行操作
    2.是Spark 1.6中新增的一个接口，它兼具RDD强类型、使用强大的 lambda函数的能力）和Spark SQL优化执行引擎的优势" }
    A --> DataFrame{{"DataFrame / 数据帧"}} -->|What| B_note@{ shape: braces, label: "一个按命名列组织的数据集，类似于关系型数据库中的表" }
    DataFrame -->|" 特点 "| DataFrame_features@{ shape: braces, label: "可以从各种来源构建，例如：结构化数据文件、Hive中的表、外部数据库或现有RDD" }
    DataSet -.->|" DataFrame 是它的 Dataset[Row] 特例(DataFrame=DataSet[row]) "| DataFrame
```
