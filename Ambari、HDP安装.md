官方文档：http://docs.hortonworks.com/HDPDocuments/Ambari-2.4.1.0/bk_ambari-installation/content/ch_Installing_Ambari.html

##注意hosts文件
去掉无用的绑定项，尤其注意localhost等。

##Ambari配置文件
```vi /etc/ambari-server/conf/ambari.properties```
修改访问端口
```
client.api.port=80
```