\# Multi stage builder
-

* Production Dockerfile:
  ```
   FROM php:7.4-cli AS Builder1

   WORKDIR /var/www

   RUN apt-get update && \
       apt-get install libzip-dev -y && \
       docker-php-ext-install zip

   RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');" && \
       php composer-setup.php && \
       php -r "unlink('composer-setup.php');"


   RUN php composer.phar create-project laravel/laravel project

   FROM php:7.4-fpm-alpine
   WORKDIR /var/www
   RUN rm -rf /var/www/html 
   COPY --from=Builder1 /var/www/project .
   RN ln -s public html
   RUN chown -R www-data:www-data /var/www
   EXPOSE 9000
   CMD [ "php-fpm" ]
  
  ```

* Production Dockerfile:
  ```
   docker build -t thiagobs.webdev/laravel:prod . -f Dockerfile.prod
  ```


\# Nginx Proxy reverse
-

* Conf file - `nginx.conf`:
  ```
   server {
    listen 80;
    index index.php index.html;
    root /var/www/html;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-XSS-Protection "1; mode=block";
    add_header X-Content-Type-Options "nosniff";

    charset utf-8;

    location ~ \.php$ {
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass laravel:9000;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ /\.(?!well-known).* {
        deny all;
    }
   }
  ```


* Dockerfile production:
  ```
   FROM nginx:1.15.0-alpine

   RUN rm /etc/nginx/conf.d/default.conf
   COPY nginx.conf /etc/nginx/conf.d

   RUN mkdir /var/www/html -p && touch /var/www/html/index.php
  ```

* Builder nginx image:
  ```
   docker build -t thiagobs-webdev/nginx:prod . -f Dockerfile.prod
  ```

* Create network:
  ```
   docker network create netlaranginx
  ```

* Container run:
  ```
   docker run -d --network netlaranginx --name laravel thiagobs-webdev/laravel:prod
  ```

  ```
   docker run -d --network netlaranginx --name nginx -p 8080:80 thiagobs-webdev/nginx:prod
  ```
