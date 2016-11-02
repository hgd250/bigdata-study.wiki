官方文档：http://docs.hortonworks.com/HDPDocuments/Ambari-2.4.1.0/bk_ambari-installation/content/ch_Installing_Ambari.html

##注意hosts文件
去掉无用的绑定项，尤其注意localhost等。

##Ambari配置文件
```
修改访问端口
vi /etc/ambari-server/conf/ambari.properties
client.api.port=80
```

##免密码登录
``` shell
ssh-keygent -t rsa
```

##NTP配置
``` shell
yum -y install ntp ntpdate
systemctl enable ntpd
systemctl start ntpd
```
###NTP server node
``` shell
vi /etc/ntp.conf 

# Hosts on local network are less restricted. Note: the ip is depend on you real local network.
restrict 192.168.1.0 mask 255.255.255.0 nomodify notrap

# Undisciplined Local Clock. This is a fake driver intended for backup
# and when no outside source of synchronized time is available. 
server  127.127.1.0     # local clock
fudge   127.127.1.0 stratum 10

```

###NTP client node
``` shell
vi /etc/ntp.conf
server n1.c1.bdc
```
使用ntpstat 测试运行状态
``` shell
ntpstat 
ntpq -p
```

##配置Repository
``` shell
wget -nv http://public-repo-1.hortonworks.com/ambari/centos7/2.x/updates/2.4.1.0/ambari.repo -O /etc/yum.repos.d/ambari.repo
yum install -y ambari-server
```

##Ambari安装
```shell
ambari-server setup
ambari-server start
```
登录http://localhost:8080/  
confirm host
```shell
#输入ambari-server节点的private key 
#修改文件权限
chmod 777 /var/lib/ambari-agent/data
```


