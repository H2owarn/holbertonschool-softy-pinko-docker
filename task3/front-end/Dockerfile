# Use Nginx as base image
FROM nginx:latest

# Copy front-end files into Nginx html folder
COPY ./softy-pinko-front-end /var/www/html/softy-pinko-front-end

# Copy custom Nginx config
COPY softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf

# Expose front-end port
EXPOSE 9000
