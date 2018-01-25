了解：
一、为什么要用LDAP：
OpenLDAP:
https://zhuanlan.zhihu.com/p/21364666
视频地址：
https://v.qq.com/x/page/h0307xb5d0u.html
百度网盘也有
官方doc：
http://www.openldap.org/doc/

python安装LDAP库：
pip install ldap

http://ldap3.readthedocs.io/tutorial_intro.html#the-ldap3-package

基础安装配置：
https://www.openldap.org/doc/admin24/
https://github.com/judasn/Linux-Tutorial/blob/master/LDAP-Install-And-Settings.md
https://www.ibm.com/developerworks/cn/linux/1406_liulz_pamopenldap/index.html
http://www.linuxidc.com/Linux/2017-10/147562.htm?hmsr=toutiao.io
https://myanbin.github.io/post/openldap-in-centos-7.html

下面这篇文章里面指出了CentOS 6 和CentOS 7中配置文件slapd.conf 模板的区别
https://blog.mallux.me/2017/03/03/openldap/


----------------------------------------------------------------------
采用源码安装：
Libraries have been installed in:
   /usr/local/BDB/lib

If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the `-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the `LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the `LD_RUN_PATH' environment variable
     during linking
   - use the `-Wl,--rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to `/etc/ld.so.conf'

See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
----------------------------------------------------------------------
Installing DB utilities: /usr/local/BDB/bin ...
cp -p .libs/db_archive /usr/local/BDB/bin/db_archive
cp -p .libs/db_checkpoint /usr/local/BDB/bin/db_checkpoint
cp -p .libs/db_codegen /usr/local/BDB/bin/db_codegen
cp -p .libs/db_deadlock /usr/local/BDB/bin/db_deadlock
cp -p .libs/db_dump /usr/local/BDB/bin/db_dump
cp -p .libs/db_hotbackup /usr/local/BDB/bin/db_hotbackup
cp -p .libs/db_load /usr/local/BDB/bin/db_load
cp -p .libs/db_printlog /usr/local/BDB/bin/db_printlog
cp -p .libs/db_recover /usr/local/BDB/bin/db_recover
cp -p .libs/db_stat /usr/local/BDB/bin/db_stat
cp -p .libs/db_upgrade /usr/local/BDB/bin/db_upgrade
cp -p .libs/db_verify /usr/local/BDB/bin/db_verify
Installing documentation: /usr/local/BDB/docs ...

报错解决：
openldap install configure error bdb/hdb berkeleydb not available
export CPPFLAGS="-I/usr/local/BDB/include"
export LDFLAGS="-L/usr/local/BDB/lib"
export LD_LIBRARY_PATH="/usr/local/BDB/lib"


实际配置步骤和遇到的问题：
1.配置数据库：

2.设置OpenLDAP管理员：
执行命令slappasswd,提示输入密码，生成加密的密码，后面回用到。
slappasswd 
New password: 
Re-enter new password: 
{SSHA}s2LI+P3kkwKWVWSWDaaRvZQKGSG8N0gD

3.创建一个临时的配置目录：
mkdir /root/my_ldif ; cd /root/my_ldif
vim  chrootpw.ldif
文件内容：
dn: olcDatabase={0}config,cn=config                                                                                            
changetype: modify
add: olcRootPW
olcRootPW: {SSHA}s2LI+P3kkwKWVWSWDaaRvZQKGSG8N0gD
4.导入配置：
[root@mydocker my_ldif]# ldapadd -Y  EXTERNAL -H ldapi:/// -f chrootpw.ldif 
SASL/EXTERNAL authentication started
SASL username: gidNumber=0+uidNumber=0,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "olcDatabase={0}config,cn=config                                                                                            "

[root@mydocker my_ldif]# PWD
-bash: PWD: 未找到命令
[root@mydocker my_ldif]# pwd
/root/my_ldif
[root@mydocker my_ldif]# ls
basedomain.ldif  chdomain.ldif  chrootpw.ldif
[root@mydocker my_ldif]# 
5.导入默认的基础配置：
for i in /etc/openldap/schema/*.ldif; do ldapadd -Y EXTERNAL -H ldapi:/// -f $i; done

========
遇到问题：
phpLDAPadmin 访问不了，暂停下来。参考下面的文章
https://myanbin.github.io/post/openldap-in-centos-7.html

问题解决：
phpldapadmin配置文件
vim /etc/httpd/conf.d/phpldapadmin.conf

Alias /phpldapadmin /usr/share/phpldapadmin/htdocs
Alias /ldapadmin /usr/share/phpldapadmin/htdocs
#Alias /ldapadmin /var/www/html/phpldapadmin/htdocs
#Alias /ldapadmin /var/www/html/phpldapadmin/htdocs

<Directory /usr/share/phpldapadmin/htdocs>
  <IfModule mod_authz_core.c>
    # Apache 2.4
    Require local
    Require ip 192.168.0.133  #不加子网掩码对单个IP生效，加掩码对整个网段生效。
  </IfModule>
  <IfModule !mod_authz_core.c>
    # Apache 2.2
    Order Deny,Allow
    Deny from all
    Allow from 127.0.0.1
    #Allow from 192.168.0.0/255.255.255.0
    Allow from ::1
  </IfModule>
</Directory>
=================

openLDAP配置文件：
/usr/local/openldap-2.4.45/etc/openldap/slapd.conf

禁止匿名用户登陆：
openLDAP配置文件中添加：
disallow        bind_anon


































参考https://blog.mallux.me/2017/03/03/openldap/#more 文章中的cat <<EOF | ldapadd -Y EXTERNAL -H ldapi:/// 这步不理解，应该是先生成一个