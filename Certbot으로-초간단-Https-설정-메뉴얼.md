## 1. Nginx 설치
```
sudo apt update
sudo apt install nginx
```
설치한 후 해당 ec2의 ip의 80번 port로 접속하면 아래와 같은 화면이 떠야 합니다. 

![image](https://user-images.githubusercontent.com/55445564/184547536-065e3f46-0247-4d78-b7ab-ea69b08ba16b.png)

## 2. Certbot 설치
인증서 발급은 Certbot을 통해 진행합니다. Certbot은 무료 오픈소스 소프트웨어로 Let's Encrypt 인증서를 통해 HTTPS 설정을 가능케합니다.  
다음과 같은 명령어를 입력해 Certbot을 간단히 설치할 수 있습니다.
```
sudo snap install certbot --classic
```

## 3. 도메인 등록
SSL 인증서를 발급받기 전에 DNS에 도메인을 등록해야 합니다. 가장 대중적인 가비아를 통해 도메인을 구입하겠습니다.  
가비아에서 도메인을 구입한 후 DNS 설정으로 가서 아래와 같이 설정해주세요. 값/위치 부분에는 nginx가 설치된 ec2의 ip주소를 기입해주세요.
![Untitled](https://user-images.githubusercontent.com/55445564/184566479-b00907d3-9d8f-4adb-a9c9-c1e4491167cb.png)


## 4. 인증서 발급
Certbot은 도메인에 인증서를 발급하면서 nginx에 관련 설정을 자동으로 세팅해줄 수 있습니다. 
```
sudo certbot --nginx -d {도메인}
```
위의 명령어를 사용하면 성공적으로 인증서를 발급했다는 안내가 나올 것 입니다.

## 5. nginx 설정
```
/etc/nginx/sites-available
```
위의 경로에 가면 `default`라는 파일이 존재합니다. 이 파일에 Certbot이 자동으로 https 관련 설정을 해줍니다.  
하지만, 자동설정 만으로는 저희가 원하는 결과를 얻을 수 없습니다.  
https 설정만 해줄 뿐, 정적 파일을 서빙하거나 프록시 등의 역할은 추가적인 설정이 필요합니다.  
따라서, default 파일을 수정해보겠습니다!

### 프론트엔드
프론트엔드는 정적파일을 서빙하는 역할에 대한 설정이 추가적으로 필요합니다.
```
server {
        # 도메인 네임
	server_name gongcheck.shop;

        # 443 포트를 Listen
	listen [::]:443 ssl ipv6only=on;
	listen 443 ssl;

	location / {
	       root /home/ubuntu/frontend/dist; # 프론트 빌드 파일 위치
               index index.html; # 렌더링 해줄 html 파일 이름 
               try_files $uri $uri/ /index.html; # url로 직접 접근을 가능케 함
	}

        # SSL 인증 관련 설정
	ssl_certificate /etc/letsencrypt/live/gongcheck.shop/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/gongcheck.shop/privkey.pem;
	include /etc/letsencrypt/options-ssl-nginx.conf;
	ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
        server_name gongcheck.shop;

        # 80번 포트 (http 요청)을 Listen
        listen 80;
	listen [::]:80;

        # http로 요청이오면 https로 redirect
	if ($host = gongcheck.shop) {
		return 301 https://$host$request_uri;
	}
		
	return 404;
}
```

### 백엔드
백엔드는 리버스 프록시 역할에 대한 설정이 추가적으로 필요합니다.
```
server {
        # 도메인 네임
	server_name dev.gongcheck.shop;

        # 443 포트를 Listen
	listen [::]:443 ssl ipv6only=on;
	listen 443 ssl;

	location / {
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # 클라이언트가 프록시 처리한 모든 서버의 IP 주소 목록
		proxy_set_header X-Forwarded-Proto $scheme; 프록시 서버의 HTTP 응답이 HTTPS로 변환
		proxy_set_header X-Real-IP $remote_addr; # 실제 방문자의 원격 ip 주소
		proxy_set_header Host $http_host; # 클라이언트가 요청한 원래 호스트 주소

		proxy_pass http://{개발 서버 private IP}:8080; # 프록시 해줄 서버의 IP
	}

        # SSL 인증 관련 설정
	ssl_certificate /etc/letsencrypt/live/dev.gongcheck.shop/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/dev.gongcheck.shop/privkey.pem;
	include /etc/letsencrypt/options-ssl-nginx.conf;
	ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
        server_name dev.gongcheck.shop;

        # 80번 포트 (http 요청)을 Listen
        listen 80;
	listen [::]:80;

        # http로 요청이오면 https로 redirect
	if ($host = dev.gongcheck.shop) {
		return 301 https://$host$request_uri;
	}
		
	return 404;
}
```

## 6. 재시작
```
sudo ln /etc/nginx/sites-available/default /etc/nginx/sites-enabled/
```
위의 명령어를 입력해 sites-available과 sites-enabled 사이에 링크를 걸어줘야 합니다.
sites-available에 nginx의 여러 설정들을 우겨넣은 후 sites-enabled에선 원하는 설정을 뽑아서 사용할 수 있습니다.  
실제 nginx가 실행될 때는 sites-enabled의 설정을 읽어옵니다.  

마지막으로 `sudo systemctl nginx restart` 명령어를 통해 재시작하면 https 설정이 완료됩니다!
