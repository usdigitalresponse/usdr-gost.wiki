"Trashing" the containers from the Docker Desktop didn't work.

Must stop all containers first.

`docker rm $(docker ps -a -f status=exited -q)`  
`docker rmi $(docker images -a -q)`  

Maybe this instead?

`docker-compose down --rmi all`
