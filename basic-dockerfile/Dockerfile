FROM nginx:alpine

LABEL Created-by="Naveen Gaddam"

RUN echo "<h1>Hi \n, This is basic dockerfile lab</h1>" > /usr/share/nginx/html/index.html

EXPOSE 80

CMD [ "nginx", "-g", "daemon off;" ]