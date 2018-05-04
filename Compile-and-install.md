# compile 
Update /pom.xml for your cluster component version:
```
                <hadoop2.version>2.6.0-cdh5.5.1</hadoop2.version>
                <yarn.version>2.6.0-cdh5.5.1</yarn.version>
                <hive.version>1.1.0-cdh5.5.1</hive.version>
                <hive-hcatalog.version>1.1.0-cdh5.5.1</hive-hcatalog.version>
                <hbase-hadoop2.version>1.4.3</hbase-hadoop2.version>
                <zookeeper.version>3.4.5-cdh5.5.1</zookeeper.version>
```

`mvn -DskipTests=true clean package install -P cdh5.7`

windows 下编译需要wget等命令 [gitBash_windows.md](https://gist.github.com/evanwill/0207876c3243bbb6863e65ec5dc3f058)
