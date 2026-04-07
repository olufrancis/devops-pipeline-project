# End-to-End DevOps Pipeline with Docker, AWS, CI/CD, and Nginx

Built a complete DevOps pipeline to automate deployment of a containerized application on AWS EC2 using GitHub Actions, Docker, and Nginx as a reverse proxy.

## Architecture
GitHub → GitHub Actions → EC2 (Ubuntu)
                               ├── Docker (Flask App)
                               └── Nginx (Reverse Proxy)
## Tech Stack
- AWS EC2 (Ubuntu)
- Docker
- GitHub Actions (CI/CD)
- Nginx (Reverse Proxy)
- Linux
- Bash

## Key Features
- Automated deployment via CI/CD pipeline
- Containerized application using Docker
- Reverse proxy configuration using Nginx
- Linux server configuration and management
- Zero-downtime redeployment strategy


## How it works
1. Code pushed to GitHub
2. GitHub Actions triggers deployment
3. SSH into EC2
4. Docker container rebuilt and restarted
5. Nginx routes traffic to updated app

## Author
olufrancis
```
