FROM nginx:1.26-alpine

# Remove default Nginx website and configuration files
RUN rm -rf /usr/share/nginx/html/* && \
    rm -rf /etc/nginx/nginx.conf && \
    rm -rf /etc/nginx/conf.d/default.conf

# Create temporary directories and set permissions for non-root user
RUN mkdir -p /var/cache/nginx/client_temp && \
    mkdir -p /var/cache/nginx/proxy_temp && \
    mkdir -p /var/cache/nginx/fastcgi_temp && \
    mkdir -p /var/cache/nginx/uwsgi_temp && \
    mkdir -p /var/cache/nginx/scgi_temp && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /etc/nginx/ && \
    chmod -R 755 /etc/nginx/ && \
    chown -R nginx:nginx /var/log/nginx

# Create SSL directory and set permissions
RUN mkdir -p /etc/nginx/ssl/ && \
    chown -R nginx:nginx /etc/nginx/ssl/ && \
    chmod -R 755 /etc/nginx/ssl/

# Create PID file and set ownership
RUN touch /var/run/nginx.pid && \
    chown -R nginx:nginx /var/run/nginx.pid /run/nginx.pid

# Copy custom Nginx configuration
COPY nginx.conf /etc/nginx/nginx.conf

# Copy frontend application files
COPY src/ /usr/share/nginx/html/

# Run Nginx as a non-root user
USER nginx



# FROM nginx:1.26
# RUN rm -rf /usr/share/nginx/html/*
# RUN rm -rf /etc/nginx/conf.d/default.conf
# RUN rm -rf /etc/nginx/nginx.conf
# COPY nginx.conf  /etc/nginx/nginx.conf
# COPY src/  /usr/share/nginx/html/
