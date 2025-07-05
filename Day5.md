****#Day 05****

https://kubernetes.io/releases/download/
https://community.chocolatey.org/courses/installation/installing?method=installing-chocolatey
Go to docker hub & login 

docker pull hello-world
docker images
docker run hello-world 

Search "busybox" in Docker Hub 

docker pull busybox:1.32.0
docker images 
docker run busybox:latest
https://www.freelancer.in/
docker pull elmsln/haxcms
docker run -p 80:80 elmsln/haxcms

docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 


Loginto Ngrok 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000


docker service create --name redis --network vote redis 

docker service ls 


docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Node 2* last ngrok

 


