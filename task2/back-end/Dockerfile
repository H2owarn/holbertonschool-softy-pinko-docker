# Use Nginx as the base image
FROM nginx:latest

# Copy front-end files into nginx html folder
COPY . /var/www/html/softy-pinko-front-end

# Copy our custom nginx config
COPY softy-pinko-front-end.conf /etc/nginx/conf.d/default.conf
