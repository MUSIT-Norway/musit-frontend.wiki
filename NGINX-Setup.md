1. Install NGINX like described here: 
  ```
  sudo apt-get update
  sudo apt-get install nginx
  sudo update-rc.d nginx enable
  ```

2. As described in the url above, on Ubuntu the NGINX config resides in ```/etc/nginx/nginx.conf```. Open this in a suitable editor, like ```sudo gedit /etc/nginx/nginx.conf```, mark and delete everything, and copy in the configuration settings below in #4. Save the file.

3. Run ```sudo systemctl restart nginx```

```
worker_processes  4; # Mind this number...no more than 2 workers per core.

events {
  worker_connections  19000;
}

worker_rlimit_nofile 20000;

http {
  include       mime.types;
  default_type  application/octet-stream;

  sendfile        on;
  keepalive_timeout  65;

  gzip on;
  gzip_comp_level 1;
  gzip_min_length 1000;
  gzip_types  text/plain application/javascript application/x-javascript text/javascript text/xml text/css ;

  # Add a vary header for downstream proxies to avoid sending cached gzipped files to IE6
  gzip_vary on;

  server {
    listen       8888;
    server_name  localhost;

    # For the geeks: "A man is not dead while his name is still spoken." -Terry Pratchett
    add_header X-Clacks-Overhead "GNU Terry Pratchett";

    client_max_body_size 2048M;

    # Proxy buffering settings...
    proxy_request_buffering off;
    proxy_buffering off;

    location /musit {
      proxy_pass http://localhost/musit;
    }

    location /api {
      proxy_pass http://localhost/api;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
    }

    location /api/auth/rest/ {
      proxy_pass http://localhost:7074/rest/;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
    }

    location /api/auth/service/auth/ {
      proxy_pass http://localhost:7074/service/auth/;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
    }

    location /api/barcode/ {
      proxy_pass http://localhost:7076/service_barcode/;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
    }

    location /service_barcode/ {
      proxy_pass http://localhost:7076/service_barcode/;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
    }

    location / {
      proxy_pass http://localhost:3000;
      proxy_no_cache 1;
      proxy_redirect default; # off;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Host $host;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-NginX-Proxy true;
      proxy_http_version 1.1;
      proxy_read_timeout 1200s;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
    }

    # redirect server error pages to the static page /50x.html
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
      root   html;
    }
  }
}
```