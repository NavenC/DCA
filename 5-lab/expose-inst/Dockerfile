FROM ubuntu:latest

RUN apt update 

RUN apt install -y nginx 

EXPOSE 80/tcp 
EXPOSE 80/udp 
EXPOSE 81/tcp 
EXPOSE 81/udp
EXPOSE 82/tcp 
EXPOSE 82/udp
EXPOSE 80/tcp 
EXPOSE 80/udp

CMD [ "nginx", "-g", "daemon off;" ]
