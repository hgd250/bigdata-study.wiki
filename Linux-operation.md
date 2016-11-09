###Linux VPN tunnel
参考文档：http://biancheng.dnbcw.info/linux/375479.html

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
