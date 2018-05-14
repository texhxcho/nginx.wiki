Welcome to the nginx wiki!

# Reverse Proxy 설정
- 손쉽게 reverse proxy 설정이 가능함
- ELK 앞단에 두고 인증하는 기능을 둘수 있음, auth_basic 와 auth_basic_user_file 을 설정하면 됨
- 기존 KIBANA Port 를 5602로 바꾸고 다음과 같이 proxy_pass 를 설정하면 됨
~~~
    location / {
	auth_basic "Restricted";
	auth_basic_user_file /etc/nginx/security/.htpasswd;
    	proxy_pass              http://xxx.xxx.xxx.xxx:5602;
    	proxy_set_header        Host xxx.xxx.xxx.xx;
	proxy_set_header        Referer "";
    	proxy_set_header        X-Real-IP $remote_addr;
    	proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    	proxy_http_version      1.1;
    	proxy_connect_timeout   150;
    	proxy_send_timeout      100;
    	proxy_read_timeout      100;
    	proxy_buffers           16 64k;
    	proxy_busy_buffers_size 64k;
    	client_max_body_size    256k;
    	client_body_buffer_size 128k;
    }
~~~

## nginx 설정 파일
- yum 으로 설치시
~~~
vi /etc/nginx/conf.d/default.conf
~~~

## nginx 설정 파일내 변수 및 사용 방법 예시
~~~
http://opentutorials.org:80/production/module/index.php?type=module&id=12

$host : opentutorials.org
$uri : /production/module/index.php
$args : type=module&id=12
server_addr : 115.68.24.88
server_name : localhost
server_port : 80
server_protocol : HTTP/1.1
$arg_type : module
$request_uri : /production/module/index.php?type=module&id=12
$request_filename : /usr/local/nginx/html/production/module/index.php
~~~



# 참조
- https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/
- https://serverfault.com/questions/775958/reverse-proxy-for-nginx-configuration-for-subpath
- https://raymii.org/s/tutorials/NGINX_proxy_folder_to_different_root.html
- https://stackoverflow.com/questions/35320674/how-can-i-have-same-rule-for-two-locations-in-nginx-config
- https://opentutorials.org/module/384/4508