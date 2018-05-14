Welcome to the nginx wiki!

# Reverse Proxy 설정
- 손쉽게 reverse proxy 설정이 가능함
- ELK 앞단에 두고 인증하는 기능을 둘수 있음, auth_basic 와 auth_basic_user_file 을 설정하면 됨
~~~
    location / {
	auth_basic "Restricted";
	auth_basic_user_file /etc/nginx/security/.htpasswd;
~~~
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
- NGINX reverseProxy 설정 추가 : https://discuss.elastic.co/t/reverse-proxy-with-nginx/80244/2

## .htpasswd 설정 방법
- 사용자 aaa의 암호를 추가하거나 수정한다
- 명령행의 암호(Pwd4Steve)를 MD5 알고리즘으로 암호화하여 지정한 파일에 저장한다.
- 아래 등록한 계정/패스워드로 해당 서비스에 nginx 로그인을 통해 접속이 가능하다
~~~
cd /etc/nginx/security
htpasswd -c .htpasswd aaa
~~~
* 참조 : https://httpd.apache.org/docs/current/ko/programs/htpasswd.html


## nginx 설정 파일
- yum 으로 설치시
~~~
vi /etc/nginx/conf.d/default.conf
~~~

## 하나의 Port 로 2개의 서비스 운영시 다음과 같이 설정함(제대로 된 방법은 아님)
- 단, uri path 가 서로 달라야 함(아직 더 좋은 방법을 찾지 못해 임시처리한 방법임)
- 다음 예재는 1.123.123.123:5602 와 2.123.123.123:8081 를 분기한 예제임
- http://2.123.123.123:8081/main~, http://2.123.123.123:8081/server~, http://2.123.123.123:8081/resources~, http://2.123.123.123:8081/rest~ 인 경우와 명백히 URI 가 분리되어 있어 가능함
~~~
    location / {
	auth_basic "Restricted";
	auth_basic_user_file /etc/nginx/security/.htpasswd;
    	proxy_pass              http://1.123.123.123:5602;
    	proxy_set_header        Host 1.123.123.123;
	proxy_set_header        Referer "";
    	proxy_set_header        X-Real-IP $remote_addr;
    	proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location ~ ^/(main|server|resources|rest) {
	auth_basic "Restricted";
	auth_basic_user_file /etc/nginx/security/.htpasswd;
    	proxy_pass              http://2.123.123.123:8081;
    	proxy_set_header        Host 2.123.123.123;
        proxy_set_header        X-Real-IP $remote_addr;
        proxy_set_header        X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_redirect 		off;
    }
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
- https://www.joinc.co.kr/w/man/12/proxy