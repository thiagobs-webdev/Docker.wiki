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

* The image is `ubuntu`:
  ```
  docker run ubuntu
  ```

* Remove Container after finishing the process:
  ```
  docker run --rm ubuntu
  ```

* Interacting with `bash`:
  ```
  docker run -it ubuntu bash
  ```

* Start Existing Container by name or ID:
  ```
  docker start ID
  ```

* Stop Existing Container by name or ID:
  ```
  docker stop ID
  ```