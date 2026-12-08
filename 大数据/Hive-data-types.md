```mermaid
graph TD
    A[Hive Data Types]
    B[Primitive Types]
    C[Complex Types]
    D[Special types]
    NUM[Number]
    INT[Integer]
    FPN[Float]
    FLT[FLOAT]
    DOUBLE[DOUBLE]
    DEC[DECIMAL]
    NUMERIC[NUMERIC]
    BOOL[Boolean]
    STR[String]
    STRING[STRING]
    VARCHAR[VARCHAR]
    CHAR[CHAR]
    DATETIME[Date/Time]
    TIMESTAMP[TIMESTAMP]
    DATE[DATE]
    INTERVAL[INTERVAL]
    BINARY[BINARY]
    ARRAY[ARRAY]
    MAP[MAP]
    STRUCT[STRUCT]
    UNION[UNIONTYPE]
    VOID[VOID]
    
    A-->B
    A-->C
    A-->D
    B-->NUM
    NUM-->INT
    INT-->|1byte|TINYINT-->NOTE1A@{ shape: braces, label: "后缀Y标识，100Y" }
    INT-->|2byte|SMALLINT-->NOTE1C@{ shape: braces, label: "后缀S标识，100S" }
    INT-->|4byte|INTS[INT / INTEGER]
    INT-->|8byte|BIGINT-->NOTE1D@{ shape: braces, label: "后缀L标识，100L" }
    NUM-->FPN
    FPN-->|4byte|FLT
    FPN-->|8byte|DOUBLE
    NUM-->DEC
    DEC<-->|alias|NUMERIC-->NUMERICNOTE@{ shape: braces, label: "1.Hive 0.11-0.12版本精度固定为38位
    2.Hive 0.13+ 版本精度可配置，scale默认为0，precision默认为10
    3.后缀BD标识" }
    B-->BOOL
    B-->STR
    STR-->STRING
    STR-->|maximum length|VARCHAR-->VARCHARNOTE@{ shape: braces, label: "1.长度为最大字符个数（1-65535）
    2.末尾空格会影响比较结果" }
    STR-->|fixed length|CHAR-->CHARNOTE@{ shape: braces, label: "1.长度为固定字符个数（1-255）
    2.末尾自动空格填充，故末尾空格会不影响比较结果" }
    B-->DATETIME
    DATETIME-->|"[WITH LOCAL TIME ZONE]"|TIMESTAMP
    DATETIME-->DATE
    DATETIME-->INTERVAL
    B-->BINARY
    C-->ARRAY
    C-->MAP
    C-->STRUCT
    C-->UNION
    D-->VOID
    VOID-.->|special value|NULL[NULL]
```

```mermaid
sequenceDiagram
   participant BINARY
   Note left of BINARY: 实现箭头线代表方向所经过的节点都支持起始节点到它的隐式转换<br/><br/>虚线X箭头代表方向所经过的节点不支持起始节点到它的隐式转换
   participant  VOID
   participant  BOOLEAN
   participant  TINYINT
   participant  SMALLINT
   participant  INT
   participant  BIGINT
   participant  FLOAT
   participant  DOUBLE
   participant  DECIMAL
   participant  BOOLEAN
   participant  STRING
   participant  VARCHAR
   participant  TIMESTAMP
   participant DATE
  
   BINARY--xVARCHAR: NOT Allowed Implicit Conversions
   VOID->>VARCHAR: Allowed Implicit Conversions
   BOOLEAN--xVARCHAR: NOT Allowed Implicit Conversions
   TINYINT->>VARCHAR: Allowed Implicit Conversions
   SMALLINT->>VARCHAR: Allowed Implicit Conversions
   INT->>VARCHAR: Allowed Implicit Conversions
   BIGINT->>VARCHAR: Allowed Implicit Conversions
   FLOAT->>VARCHAR: Allowed Implicit Conversions
   DOUBLE->>VARCHAR: Allowed Implicit Conversions
   DECIMAL->>VARCHAR: Allowed Implicit Conversions
   VARCHAR->>DOUBLE: Allowed Implicit Conversions
   STRING->>DOUBLE: Allowed Implicit Conversions
   DATE->>STRING: Allowed Implicit Conversions
   TIMESTAMP->>STRING: Allowed Implicit Conversions
    Note over DATE,TIMESTAMP: 支持转换，但精度会丢失
```