\# General
-

* View network commands:
  ```
  docker network
  ```

* List networks:
  ```
  docker network ls
  ```

* Remove all unused networks:
  ```
  docker network prune
  ```

* Inspect network - type => `bridge`:
  ```
  docker network inspect bridge
  ```

\# Bridge
-

* Create:
  ```
  docker network create --driver bridge namemynetwork
  ```

* Insert container on network:
  ```
  docker run -dit --name nginx --network namemynetwork bash
  ```

* Connect container on network:
  ```
  docker network connect namemynetwork nginx
  ```

* Inspect the network created:
  ```
  docker network inspect namemynetwork
  ```