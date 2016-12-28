###Linux VPN tunnel
参考文档：http://biancheng.dnbcw.info/linux/375479.html

### Permission denied (publickey).
```shell
#启用PasswordAuthentication
>vi /etc/ssh/sshd_config
PasswordAuthentication no
#重启SSHD服务
>systemctl  restart sshd.service

```


###非Root用户ssh免登录权限问题
sshd为了安全，对属主的目录和文件权限有所要求。如果权限不对，则ssh的免密码登陆不生效。
用户目录权限为 755 或者 700，就是不能是77x。
.ssh目录权限一般为755或者700。
rsa_id.pub 及authorized_keys权限一般为644
rsa_id权限必


###NTP
```shell
#安装
yum -y install ntp ntpdate
systemctl enable ntpd
systemctl start ntpd

#配置
vi /etc/ntp.conf
server 1.cn.pool.ntp.org iburst
server 1.asia.pool.ntp.org iburst
server 3.asia.pool.ntp.org iburst

#查看
ntpstat 
ntpq -p
```


###修改时间 
```shell
#关闭自动更新才可修改时间 
timedatectl set-ntp 0
timedatectl set-time "2016-11-09 11:09:30"
#重新启动
timedatectl set-ntp 1

```