"Trashing" the containers from the Docker Desktop didn't work.

`docker rm $(docker ps -a -f status=exited -q)`  
`docker rmi $(docker images -a -q)`  
