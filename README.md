# Flask Python Application

A simple Python Flask application deployed on an **AWS EC2 instance** using both a Python virtual environment and Docker.

## Technologies Used

- Python 3
- Flask
- Git & GitHub
- AWS EC2
- Docker
- Linux

## Project Setup

### 1. Check Python

```bash
python3 --version
```

### 2. Install Flask

```bash
sudo yum install python3-pip -y
sudo pip3 install flask
python3 -m flask --version
```

### 3. Create Project Directory

```bash
mkdir myflaskapp
cd myflaskapp
```

### 4. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 5. Install Git

```bash
sudo yum install git -y
```

### 6. Configure Git

```bash
git config --global user.name "Tanvi Waghmare"
git config --global user.email "tanviwaghmare49@gmail.com"
```

### 8. Install Requirements

```bash
pip install -r requirements.txt
```

### 9. Run Flask Application

```bash
python3 app.py
```

The Flask application runs on:

```text
http://44.222.207.117:5000
```

## AWS Security Group

Add an inbound rule to the EC2 Security Group:

```text
Type: Custom TCP
Port: 5000
Source: 0.0.0.0/0
```

Then open:

```text
http://44.222.207.117:5000
```

## Docker Deployment

### Build Docker Image

From the project directory:

```bash
sudo su
docker build -t myimg .
```

### Run Docker Container

```bash
docker run -d -p 5000:5000 --name myflaskcontainer myimg
```

### Check Running Container

```bash
docker ps
```

The application can then be accessed using:

```text
http://EC2-PUBLIC-IP:5000
```

## Project Flow

```text
GitHub
   ↓
AWS EC2
   ↓
Python Flask
   ↓
Docker Image
   ↓
Docker Container
   ↓
Port 5000
   ↓
Browser
```

## Author

**Tanvi Waghmare**


