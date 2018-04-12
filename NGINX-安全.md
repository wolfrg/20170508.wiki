参考：
https://geekflare.com/nginx-webserver-security-hardening-guide/ <br>
https://nealpoole.com/blog/2011/04/setting-up-php-fastcgi-and-nginx-dont-trust-the-tutorials-check-your-configuration/
<br>
https://hack0nair.me/2014-08-10-security-configuration-of-nginx-and-php/ <br>
nginx配置文件里面加 ：
if ($http_user_agent ~* (python-requests)) {
     return 403;
   }
<br>
测试命令：
curl -I -A 'python-requests'  http://xx.xxx.cn
<br>
add_header X-XSS-Protection“1; mode = block”;<br>
try_files $uri =404;