软件版本：
* HUE 3.11
* HDP 2.5.0
* Ambari 2.4.1.0

官方文档：http://gethue.com/hadoop-hue-3-on-hdp-installation-tutorial/

1. Custome hdfs-site.xml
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

1. start hbase ThriftServer
``````
./bin/hbase-daemon.sh start thrift
``````
1.
