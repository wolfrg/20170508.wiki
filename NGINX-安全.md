参考：
https://geekflare.com/nginx-webserver-security-hardening-guide/ <br>
https://nealpoole.com/blog/2011/04/setting-up-php-fastcgi-and-nginx-dont-trust-the-tutorials-check-your-configuration/
<br>

nginx配置文件里面加 ：
if ($http_user_agent ~* (python-requests)) {
     return 403;
   }

测试命令：
curl -I -A 'python-requests'  http://xx.xxx.cn

add_header X-XSS-Protection“1; mode = block”;
try_files $uri =404;