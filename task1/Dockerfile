# Start from Ubuntu latest
FROM ubuntu:latest

# Update and upgrade
RUN apt-get update && apt-get upgrade -y

# Install Python3 and pip3
RUN apt-get install -y python3 python3-pip

# Fix for externally managed error (sometimes needed)
RUN rm -f /usr/lib/python*/EXTERNALLY-MANAGED || true

# Install Flask with pip
RUN pip3 install flask

# Set working directory
WORKDIR /app

# Copy the API file into the container
COPY api.py /app/api.py

# Run the Flask app
CMD ["python3", "api.py"]
