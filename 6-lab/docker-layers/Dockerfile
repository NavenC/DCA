FROM ubuntu:latest

RUN apt update

RUN apt install nginx -y

RUN apt install nano -y 

RUN echo "<h1>Regards Naveen Gaddam</h1>" >> /usr/share/nginx/html/index.html

CMD [ "nginx", "-g", "daemon off;" ]