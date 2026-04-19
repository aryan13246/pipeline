# pipeline


FROM ubuntu:latest
LABEL MAINTAINER "Shree Jaswal"
RUN apt update -y
RUN apt install nginx -y
EXPOSE 80
COPY index.html /usr/share/nginx/html/index.html
COPY index.html /var/www/html/index.html
CMD ["nginx","-g","daemon off;"]


Step 2: Build Image
docker build -t mynginx .

Step 3: Run Container
docker run -d -p 8080:80 mynginx
