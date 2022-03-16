\# General
-

* Download image - `php`, version - `latest`:
  ```
  docker pull php:latest
  ```

* List images:
  ```
  docker images
  ```

* Remove image:
  ```
  docker rmi php:latest
  ```

\# Dockerfile
-

* Source image - `FROM` - `nginx`, version - `latest`:
  ```
  FROM nginx:latest
  ```


* Run commands - `RUN`:
  ```
  FROM nginx:latest

  RUN apt-get update && \
      apt-get install vim -y
  ```

* Build image, `-t` - tag, `.` - Dockerfile in current directory:
  ```
  docker build -t thiagobs-webdev/nginx:latest .
  ```

* Access the image:
  ```
  docker run -it thiagobs-webdev/nginx bash
  ```

* Work Directory in image - `WORKDIR`:
  ```
  FROM nginx:latest

  WORKDIR /app

  RUN apt-get update && \
      apt-get install vim -y
  ```

* Copy file local to the image - `COPY`. Local - `hmtl`:
  ```
  FROM nginx:latest

  WORKDIR /app

  RUN apt-get update && \
      apt-get install vim -y

  COPY html/ /usr/share/nginx/html
  ```

* Command to execute in image process - `CMD`:
  ```
  FROM ubuntu:latest

  CMD ["echo", "Hello World"]
  ```
  
  ** `CMD` _can be replaced by the parameter passed in bash._

    ```
    docker run -rm thiagobs-webdev/nginx echo "New Hello"
    ```
   
* Command to execute in image process fixedly - `ENTRYPOINT`:
  ```
  FROM ubuntu:latest

  ENTRYPOINT ["echo", "Hello "]

  CMD ["World"]
  ```

* Publishing the image on DockerHub:
  ```
  docker push thiagobs-webdev/nginx
  ```

* Download the image from DockerHub:
  ```
  docker pull thiagobs-webdev/nginx
  ```

* Run production Dockerfile:
  ```
  docker build -t thiagobs-webdev/nginx -f Dockerfile.prod
  ```