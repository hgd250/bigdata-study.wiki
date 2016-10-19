软件版本：
* HUE 3.11
* HDP 2.5.0
* Ambari 2.4.1.0

官方文档：http://gethue.com/hadoop-hue-3-on-hdp-installation-tutorial/

### * Custome hdfs-site.xml
``````
 <property>
      <name>hadoop.proxyuser.hue.hosts</name>
      <value>*</value>
 </property>
 <property>
      <name>hadoop.proxyuser.hue.groups</name>
      <value>*</value>
 </property>
``````

###* start hbase ThriftServer
`````
./bin/hbase-daemon.sh start thrift
`````

###* 修改文件权限 

```chown -R hue.hue hue```

###* SQLITE_NOT_FOR_PRODUCTION_USE> 	

```
mysql> create database hue;
Query OK, 1 row affected (0.01 sec)
mysql> grant all on hue.* to 'hue'@'%' identified by 'huepassword';
Query OK, 0 rows affected (0.00 sec)
```
download mysql compatible sql file [hue.mysql.sql](https://github.com/hgd250/bigdata-study/blob/master/hue.mysql.sql)

import to mysql database
```
mysql -uhue -h192.168.0.1(mysqlserver) -p huepassword < hue.mysql.sql
```

