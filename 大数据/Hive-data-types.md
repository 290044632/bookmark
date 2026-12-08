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
