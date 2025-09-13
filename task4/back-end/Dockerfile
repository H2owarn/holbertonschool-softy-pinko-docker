# Start from Ubuntu latest
FROM ubuntu:latest

# Update and upgrade packages
RUN apt-get update && apt-get upgrade -y

# Install Python3 and pip3
RUN apt-get install -y python3 python3-pip

# Fix "externally managed environment" issue if it happens
RUN rm -f /usr/lib/python*/EXTERNALLY-MANAGED || true

# Install Flask and Flask-CORS
RUN pip3 install flask flask-cors

# Set working directory
WORKDIR /app

# Copy API file into the container
COPY api.py /app/api.py

# Expose back-end port
EXPOSE 5252

# Run Flask API
CMD ["python3", "api.py"]
