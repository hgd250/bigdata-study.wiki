官方文档：http://gethue.com/hadoop-hue-3-on-hdp-installation-tutorial/

1. Custome hdfs-site.xml
````````
 <property>
      <name>hadoop.proxyuser.hue.hosts</name>
      <value>*</value>
 </property>
 <property>
      <name>hadoop.proxyuser.hue.groups</name>
      <value>*</value>
 </property>