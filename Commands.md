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