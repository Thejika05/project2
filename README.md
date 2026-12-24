
# Company Landing Page

A professional and responsive company landing page built using HTML5 and CSS3.

The project uses Docker to containerize the website and Jenkins to automate the CI/CD pipeline with separate build and deployment servers.

## 1. Application Features

- Professional navigation bar
- Hero section with CTA button
- About Us section
- Three service cards
- Why Choose Us section
- Contact section
- Professional footer
- Responsive mobile design
- CSS hover effects

## 2. Project Structure

```text
company-website/
│
├── index.html
├── style.css
├── Dockerfile
├── Jenkinsfile
└── README.md
```

## 3. Technologies Used

- HTML5
- CSS3
- Docker
- Nginx
- Jenkins
- GitHub
- Docker Hub
- Linux / Ubuntu

## 4. Run the Website Locally

Open index.html in your browser.

No build process is required.

## 5. Docker Implementation

### Step 1: Build Docker Image

Run from the project directory:

```bash
docker build -t company-website:local .
```

### Step 2: Check Docker Image

```bash
docker images
```

### Step 3: Run Container

```bash
docker run -d \
  --name company-website-local \
  -p 9090:80 \
  company-website:local
```

### Step 4: Check Running Container

```bash
docker ps
```

### Step 5: Access Website

Open:

http://localhost:9090

### Step 6: Verify Using Curl

```bash
curl -I http://localhost:9090
```

### Step 7: Stop Container

```bash
docker stop company-website-local
```

### Step 8: Remove Container

```bash
docker rm company-website-local
```

## 6. Jenkins CI/CD Architecture

This project uses two separate Jenkins agents.

### Build Server

Agent label: `build-server`

Responsibilities:

1. Fetch source code from GitHub.
2. Build Docker image.
3. Login to Docker Hub using Jenkins credentials.
4. Push Docker image to Docker Hub.

### Deployment Server

Agent label: `deploy-server`

Responsibilities:

1. Pull Docker image from Docker Hub.
2. Stop the previous application container.
3. Remove the previous container.
4. Run the new application container.
5. Verify the application using curl.

The Jenkins controller only orchestrates the pipeline. It does not build or deploy the application.

## 7. Jenkins Agent Requirements

Configure two Jenkins agents with these labels:

- build-server
- deploy-server

Install the following on both agents:

- Docker Engine
- Docker CLI

Additionally, install curl on the deployment server.

The Jenkins agent user must have permission to execute Docker commands.

Ensure the deployment server allows inbound TCP traffic on port 9090.

## 8. Configure Jenkins Credentials

Navigate to:

Manage Jenkins → Credentials → Add Credentials

Select:

Kind: Username with password

Username: Your Docker Hub username

Password: Your Docker Hub access token

ID:

```text
dockerhub-credentials
```

Never hardcode passwords or access tokens.

## 9. Replace Jenkinsfile Placeholders

Edit the environment section in Jenkinsfile.

### Docker Hub Username

```groovy
DOCKERHUB_USERNAME = 'your-dockerhub-username'
```

### Docker Hub Repository

```groovy
DOCKERHUB_REPOSITORY = 'company-website'
```

Create this repository in your Docker Hub account.

### Jenkins Credential ID

```groovy
DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'
```

This must match the credential ID created in Jenkins.

### GitHub Repository URL

```groovy
GITHUB_REPOSITORY_URL = 'https://github.com/your-account/company-website.git'
```

Replace this with your actual GitHub repository URL.

The example assumes a public GitHub repository. For a private repository, configure an appropriate Jenkins SCM credential.

If your GitHub default branch is not main, update the checkout branch in the Jenkinsfile.

## 10. Jenkins Pipeline Execution

1. Push the project files to GitHub.
2. Configure the Jenkins build-server agent.
3. Configure the Jenkins deploy-server agent.
4. Configure Docker Hub credentials in Jenkins.
5. Create a Jenkins Pipeline job.
6. Configure the pipeline to use the repository's Jenkinsfile.
7. Run Build Now.
8. Monitor the Jenkins Console Output.

## 11. Deployment Process

The pipeline creates two Docker image tags:

```text
your-username/company-website:BUILD_NUMBER

your-username/company-website:latest
```

The deployment stage pulls the build-specific image.

It then replaces the existing container and starts the new container.

Port mapping:

```text
Host Port:      9090
Container Port: 80
```

Docker command used:

```bash
docker run -d \
  --name company-website \
  --restart unless-stopped \
  -p 9090:80 \
  your-username/company-website:BUILD_NUMBER
```

## 12. Verify Deployment

On the deployment server:

```bash
docker ps
```

Check the application:

```bash
curl -I http://localhost:9090
```

Open the website from your browser:

```text
http://DEPLOYMENT_SERVER_IP:9090
```

Replace DEPLOYMENT_SERVER_IP with your actual deployment server IP address.

Remember: localhost refers to the machine where the command is executed.

## 13. Important Notes

- Docker image building happens only on build-server.
- Application deployment happens only on deploy-server.
- Jenkins controller does not build Docker images.
- Jenkins controller does not deploy the application.
- Docker Hub credentials are stored securely in Jenkins.
- Deployment uses Docker image tags based on Jenkins build numbers.
- No SSH deployment is used.

## 14. Future Improvements

- Add Docker health checks.
- Add automated rollback.
- Add HTTPS using a reverse proxy.
- Add monitoring using Prometheus and Grafana.
- Add Docker image vulnerability scanning.

## Project Status

Company Landing Page with Docker and Jenkins CI/CD deployment.
