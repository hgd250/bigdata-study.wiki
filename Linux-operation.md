###Linux VPN tunnel
参考文档：http://biancheng.dnbcw.info/linux/375479.html

###非Root用户ssh免登录权限问题
sshd为了安全，对属主的目录和文件权限有所要求。如果权限不对，则ssh的免密码登陆不生效。
用户目录权限为 755 或者 700，就是不能是77x。
.ssh目录权限一般为755或者700。
rsa_id.pub 及authorized_keys权限一般为644
rsa_id权限必须为600
