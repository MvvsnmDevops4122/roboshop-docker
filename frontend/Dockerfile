FROM nginx:1.26
RUN rm -rf /usr/share/nginx/html/*
RUN rm -rf /etc/nginx/default.d/default.conf
RUN rm -rf /etc/nginx/nginx.conf
COPY nginx.conf  /etc/nginx/nginx.conf
COPY src/  /usr/share/nginx/html/
