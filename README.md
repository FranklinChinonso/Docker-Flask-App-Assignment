Docker Flask App Assignment
Project Overview
This project demonstrates how to containerize a Flask web application using Docker, including port mapping and basic networking concepts.
Project Structure
flask-docker-app/
│
├── app.py              # Flask application with 3 routes
├── Dockerfile          # Docker configuration file
├── requirements.txt    # Python dependencies
└── README.md          # This file

What I Did
1. Created a Flask Application

Built a simple Flask app with 3 endpoints:

/ - Returns "Hello from Dockerized Flask App!"
/about - Returns "This is a simple Flask app running inside Docker"
/status - Returns "App is running fine!"



2. Created a Dockerfile

Used Python 3.9 slim image as base
Set working directory to /app
Installed Flask via requirements.txt
Copied Flask application files
Exposed port 5000
Configured container to run Flask on startup

3. Built and Ran the Docker Container

Built the Docker image with proper tagging
Ran container with port mapping (5000:8080)
Tested all three endpoints
Explored Docker networking

Commands Used
Step 1: Create Project Directory
powershell# Create and navigate to project directory
mkdir flask-docker-app
cd flask-docker-app

# Create necessary files
New-Item app.py
New-Item Dockerfile
New-Item requirements.txt
New-Item README.md

Step 2: Build Docker Image
powershell# Build the Docker image
docker build -t flask-docker:1.0 .

# Verify image was created
docker images

Output:
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
flask-docker    1.0       abc123def456   10 seconds ago   130MB

Step 3: Run Docker Container
powershell# Run container with port mapping
docker run -d -p 8080:5000 --name flask-app flask-docker:1.0

# Verify container is running
docker ps

Output:
CONTAINER ID   IMAGE              COMMAND           CREATED         STATUS         PORTS                    NAMES
f8d9a7b6c5e4   flask-docker:1.0   "python app.py"   5 seconds ago   Up 4 seconds   0.0.0.0:8080->5000/tcp   flask-app

Step 4: Test the Application
powershell# Test in browser at:
# http://localhost:8080/
# http://localhost:8080/about
# http://localhost:8080/status

# Or use curl in PowerShell
curl http://localhost:8080/
curl http://localhost:8080/about
curl http://localhost:8080/status

Test Results:

/ → "Hello from Dockerized Flask App!"
/about → "This is a simple Flask app running inside Docker"
/status → "App is running fine!"

Step 5: Explore Docker Networking
powershell# List all Docker networks
docker network ls

Output:
NETWORK ID     NAME      DRIVER    SCOPE
abc123def456   bridge    bridge    local
def456ghi789   host      host      local
ghi789jkl012   none      null      local
powershell# Inspect container details (including IP address)
docker inspect flask-app

# Get just the IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' flask-app

Output:
172.17.0.2

powershell# View container logs
docker logs flask-app

Step 6: Stop and Remove Container
powershell# Stop the running container
docker stop flask-app

# Remove the container
docker rm flask-app

# Optional: Remove the image
docker rmi flask-docker:1.0

Additional Useful Commands
View Container Logs in Real-time
powershelldocker logs -f flask-app  # Follow logs in real-time (Ctrl+C to exit)

Execute Commands Inside Container
powershelldocker exec -it flask-app /bin/bash

View Container Stats
powershelldocker stats flask-app

View Port Mappings
powershelldocker port flask-app

Output:
5000/tcp -> 0.0.0.0:8080

Screenshots Included
1. Building Docker Image

![alt text](image-1.png)

Shows successful build process
Image layers being created
Final image tagged as flask-docker:1.0

2. Running Container
![alt text](image.png)

Container ID shown
Port mapping 8080:5000 configured
Container status: Up and running

3. Testing Flask Routes

![alt text](image-2.png)

URL: http://localhost:8080/
Output: "Hello from Dockerized Flask App!"

![alt text](image-3.png)

URL: http://localhost:8080/about
Output: "This is a simple Flask app running inside Docker"

![alt text](image-4.png)

URL: http://localhost:8080/status
Output: "App is running fine!"

4. Docker Networking
Show Image

Shows bridge, host, and none networks
Container connected to bridge network by default

![alt text](image-5.png)

Container IP address: 172.17.0.2
Network settings shown
Port bindings visible (5000/tcp -> 0.0.0.0:8080)

Key Concepts Learned
Port Mapping

Container port 5000 mapped to host port 8080
Format: -p HOST_PORT:CONTAINER_PORT
Allows external access to containerized application
The Flask app runs on port 5000 inside the container
We access it via port 8080 on our host machine

Docker Networking

Containers use bridge network by default
Each container gets its own IP address (e.g., 172.17.0.2)
Containers can communicate with each other on same network
The bridge network provides isolation from host network

Docker Image Layers

Each Dockerfile instruction creates a new layer
Layers are cached for faster rebuilds
Efficient use of storage through layer sharing
Changes only rebuild affected layers and onwards

Troubleshooting
Port Already in Use
powershell# If port 8080 is busy, use different port
docker run -d -p 9090:5000 --name flask-app flask-docker:1.0
# Then access at: http://localhost:9090/
Container Won't Start
powershell# Check logs for errors
docker logs flask-app

# Run in foreground to see output
docker run -p 8080:5000 flask-docker:1.0
Can't Access Application
powershell# Verify container is running
docker ps

# Check if port is correctly mapped
docker port flask-app

# Check Docker Desktop is running
Build Fails
powershell# Make sure you're in the correct directory
pwd

# Verify all files exist
ls

# Check Docker is running
docker version
Project File Contents
app.py
pythonfrom flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Dockerized Flask App!"

@app.route('/about')
def about():
    return "This is a simple Flask app running inside Docker"

@app.route('/status')
def status():
    return "App is running fine!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000, debug=True)
Dockerfile
dockerfile# Use Python 3.9 slim image as base
FROM python:3.9-slim

# Set working directory inside container
WORKDIR /app

# Copy requirements file
COPY requirements.txt .

# Install Flask
RUN pip install --no-cache-dir -r requirements.txt

# Copy the Flask app into the container
COPY app.py .

# Expose port 5000
EXPOSE 5000

# Run the Flask app when container starts
CMD ["python", "app.py"]
requirements.txt
Flask==2.3.0
Werkzeug==2.3.0
Git Repository Setup
powershell# Initialize Git repository
git init

# Create .gitignore
@"
__pycache__/
*.pyc
*.pyo
.env
venv/
"@ | Out-File -FilePath .gitignore -Encoding utf8

# Add all files
git add .


git commit -m "Initial commit: Flask Docker application"


git remote add origin https://github.com/FranklinChinonso/Docker-Flask-App-Assignment.git
git branch -M main
git push -u origin main
Summary
This project successfully demonstrates:

Creating a Python Flask web application
Containerizing the application using Docker
Building custom Docker images
Running containers with port mapping
Exploring Docker networking concepts
Managing container lifecycle (start, stop, remove)
Using Git for version control

Technologies Used

Python 3.9
Flask 2.3.0
Docker
Git
PowerShell

Author
Created as part of Docker learning assignment - Assignment 1
Date
September 29, 2025
License
This project is for educational purposes.