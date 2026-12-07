
# 快速搭建Hadoop基本运行环境

> *本文以Ubuntu Linux为操作环境*

- 安装JDK，配置JAVA_HOME环境变量；
> *说明：Hadoop与JDK版本对应关系可参考[HadoopJavaVersions](https://cwiki.apache.org/confluence/display/HADOOP/Hadoop+Java+Versions)*

- 安装ssh和pdsh；
> *说明：如果要使用可选的启动和停止脚本，则必须安装ssh并运行sshd以使用管理远程Hadoop守护进程的Hadoop脚本。此外，为了更好地管理ssh资源，建议还安装pdsh。*

```shell
 sudo apt-get install ssh
 sudo apt-get install pdsh
```

- 下载并解压Hadoop；
> *下载地址：[https://www.apache.org/dyn/closer.cgi/hadoop/common/](https://www.apache.org/dyn/closer.cgi/hadoop/common/)*

 *解压命令：*
 ```shell
 tar -zxvf hadoop-x.x.x.tar.gz
 ```
 *配置环境变量：*
 ```shell
 cd hadoop-x.x.x
 export HADOOP_HOME=$(pwd)  # $(pwd)为Hadoop安装目录
 export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
 ```

> *说明：由于配置了环境变量，后续操作可以省略HADOOP_HOME/bin前缀。*

- 以**伪分布式模式**运行，修改核心配置文件；
> etc/hadoop/core-site.xml
```xml
<configuration>
       <property>
           <name>fs.defaultFS</name>
           <value>hdfs://localhost:9000</value>
      </property>
</configuration>
```

> etc/hadoop/hdfs-site.xml
```xml
<configuration>
       <property>
           <name>dfs.replication</name>
           <value>1</value>
      </property>
</configuration>
```

- 设置ssh无密码登录；
> *说明：设置ssh无密码登录，需要生成ssh密钥对并分发给其他节点。*

```shell
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys

ssh localhost # 验证ssh无密码登录
```

- 启动Hadoop集群；
> *说明：首次启动Hadoop集群，需要先格式化HDFS。*
```shell
hdfs namenode -format
```

> *说明：以下两个命令等价。*
```shell
 start-dfs.sh
 
 $HADOOP_HOME/sbin/start-dfs.sh
```

- 验证Hadoop集群是否正常运行；  
> *说明：可以通过查看Hadoop Web界面来验证集群是否正常运行。*

> *Hadoop Web界面地址：http://localhost:9870/*
 
> *Hadoop日志目录：$HADOOP_HOME/logs*

- 以**本地模式**运行MapReduce Job示例；
> *说明：默认情况下，Hadoop以本地模式运行MapReduce Job。*

```shell
$HADOOP_HOME/bin/hdfs dfs -mkdir -p /user/<username> #创建运行MapReduce Job所需的目录，<username>替换为你的用户名
```
```shell
$HADOOP_HOME/bin/hdfs dfs -mkdir input # 创建数据输入目录

$HADOOP_HOME/bin/hdfs dfs -put etc/hadoop/*.xml  # 将etc/hadoop/*.xml复制到input目录下
```

```shell
$HADOOP_HOME/bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-3.5.0.jar grep input output 'dfs[a-z.]+' # 运行示例任务
```

```shell
 $HADOOP_HOME/bin/hdfs dfs -get output output # 从HDFS获取输出结果到本地

 cat output/* # 查看输出结果
``` 

- 停止Hadoop集群；
```shell
stop-dfs.sh

$HADOOP_HOME/sbin/stop-dfs.sh
```
