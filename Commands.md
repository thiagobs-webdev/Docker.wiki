\# General
-

* List active containers:
  ```
  docker ps
  ```

* List all containers:
  ```
  docker ps -a
  ```

\# Container **Run**
-

* The image is `nginx`:
  ```
  docker run nginx
  ```

* `Naming` the Container:
  ```
  docker run --name mycontainername nginx
  ```

* Remove Container after finishing the process, `--rm`:
  ```
  docker run --rm nginx
  ```

* Interacting with `bash`, `-i` and `-t`:
  ```
  docker run -it nginx bash
  ```

* Start Existing Container by name or ID:
  ```
  docker start ID
  ```

* Stop Existing Container by name or ID:
  ```
  docker stop ID
  ```

* Publishing port, `-p`. _Local Port =>_ `8080`, _Container Port =>_ `80`:
  ```
  docker run -p 8080:80 nginx
  ```

* Detaching local bash from Container process, `-d`:
  ```
  docker run -d -p 8080:80 nginx
  ```

* Joining `--name`, `-d` and `-p`:
  ```
  docker run --name nginx -d -p 8080:80 nginx
  ```

* Running commands inside container -- `nginx => name`, `ls => command`:
  ```
  docker exec nginx ls
  ```

* Running `bash` inside container:
  ```
  docker exec -it nginx bash
  ```

\# Container **Remove**
-

* By `name` or `ID`:
  ```
  docker rm nginx
  ```

* By `name` or `ID`, force:
  ```
  docker rm nginx -f
  ```

\# Container **Access**
-

* By `name` or `ID`:
  ```
  docker rm nginx
  ```

\# Bind mounts
-

* Volume (`-v`) in the local directory to `/usr/share/nignx/html` of container:
  ```
  docker run -d --name nginx -p 8080:80 nginx -v ~/LocalDirectory/Projects/Web/Apps:/usr/share/nignx/html nginx
  ```
> Or
```
  docker run -d --name nginx -p 8080:80 nginx --mount type=bind,source=~/LocalDirectory/Projects/Web/Apps,target=/usr/share/nignx/html nginx
  ```