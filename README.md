# Jenkins-CI-CD-pipeline-deployment-on-AWS
This is a semester project for a DevOps course. The core objective is to give students practical, end-to-end experience in establishing a modern CI/CD (Continuous Integration and Continuous Delivery) pipeline.The team automates the process of building, testing, and deploying a web application every time a code change is pushed to a Git repository.
The project follows a classic DevOps workflow:

Code Change: A developer pushes code to a GitHub repository.

Automated Trigger: A webhook notifies the Jenkins server of the change.

CI/CD Pipeline Execution: Jenkins automatically runs a predefined pipeline (defined in a Jenkinsfile) that:

Clones the new code.

Installs dependencies.

Builds the application.

Deploys it to a production server (AWS EC2).

Deployment: The updated application is live and accessible via a web browser.

Detailed Breakdown of Technologies Used
1. Cloud Infrastructure & Compute
Amazon Web Services (AWS): The entire backend infrastructure is hosted on AWS.

EC2 (Elastic Compute Cloud): The primary service used. It provides a virtual server (instance) that hosts both the Jenkins automation server and the production Node.js application. The team used a t2.micro instance, which is part of the AWS Free Tier.

Security Groups: Act as virtual firewalls for the EC2 instance. The team configured inbound rules to allow public traffic on specific ports (22 for SSH, 8080 for Jenkins, 3000 for the app).

Key Pairs: Used for secure SSH authentication to the EC2 instance. The .pem key file is crucial for both manual access and for Jenkins to automate deployments.

2. Automation & Orchestration (CI/CD)
Jenkins: The central orchestration tool, an open-source automation server. It is installed directly on the EC2 instance and configured to:

Listen for webhook events from GitHub.

Execute the pipeline defined in the Jenkinsfile.

Manage credentials (SSH keys) securely.

Provide a web dashboard for monitoring builds.

Jenkins Pipeline (Declarative): The automation process is codified using a Jenkinsfile. This file defines the entire CI/CD process as code, which is version-controlled alongside the application code. The pipeline includes stages for:

Clone Repository

Install Dependencies (using Yarn)

Build

Deploy to EC2

Jenkins Plugins: Extend Jenkins' functionality.

NodeJS Plugin: Allows Jenkins to automatically install and manage specific Node.js versions for the build environment.

Git Plugin & GitHub Integration: Enables Jenkins to clone from Git and respond to webhooks.

SSH Agent Plugin: Allows the pipeline to securely use the SSH key to deploy to the EC2 instance.

3. Version Control & Collaboration
Git & GitHub: Used for source code management.

The application code (todos-app) and the pipeline definition (Jenkinsfile) are stored in a GitHub repository.

GitHub Webhooks are configured to trigger the Jenkins pipeline automatically on every push event to the main branch, enabling true continuous integration.

4. Application Development & Runtime
Node.js: The JavaScript runtime environment used to execute the backend application.

Express.js: A minimalist web application framework for Node.js, used to build the todos-app API.

Yarn: The package manager used to install the application's JavaScript dependencies (listed in package.json). It is installed both on the EC2 server and configured within Jenkins.

Babel: A JavaScript compiler/transpiler. The project uses babel-node to run modern JavaScript (ES6+) on the server. The team had to install Babel dev dependencies (@babel/core, @babel/cli) to fix a build error.

PM2: A production-grade process manager for Node.js. It is used on the EC2 instance to:

Keep the application running permanently (pm2 start).

Restart the application automatically after a new deployment (pm2 restart all).

5. Operating System & Shell
Ubuntu Server: The chosen Amazon Machine Image (AMI). It's a popular, stable, and well-documented Linux distribution for servers.

Bash Shell: All server setup, installation commands, and the Jenkins pipeline steps are executed via Bash commands (e.g., sudo apt update, ssh, yarn install).

6. Networking & Access
SSH (Secure Shell): The protocol used for all secure command-line access and file transfer.

Used to connect from the students' local machines (via Windows CMD/WSL) to the EC2 instance for setup.

Used by Jenkins in the deployment stage to run commands on the EC2 instance and deploy the new code.

HTTP/HTTPS: The application (:3000) and Jenkins dashboard (:8080) are exposed via HTTP on their respective ports.

Project Flow Summary
Provisioning: An AWS EC2 Ubuntu server is launched and secured.

Jenkins Setup: Jenkins is installed, configured, and secured on the EC2 instance. Its necessary plugins (NodeJS, Git, SSH) are installed.

Environment Setup: Node.js, Yarn, and the application's dependencies (including Babel and PM2) are installed on the EC2 server.

Credential & Tool Configuration: The EC2 SSH key is stored securely in Jenkins. The Node.js version is configured in Jenkins' Global Tools.

Pipeline as Code: A Jenkinsfile is created in the application's GitHub repo, defining the CI/CD stages.

Jenkins Job Creation: A Jenkins "Pipeline" job is created, linked to the GitHub repo and the Jenkinsfile.

Automation Hook: A GitHub webhook is set up to notify Jenkins on every code push.

Execution: A code push triggers the pipeline automatically. Jenkins clones the repo, installs dependencies, and uses SSH to log into the same EC2 instance, pull the latest code, install dependencies, and restart the app via PM2.

Delivery: The updated application is live at http://<EC2_IP>:3000.

Key Learning Outcome: This project demonstrates a foundational, real-world DevOps loop: Infrastructure as Code (manual, but documented) + CI/CD Pipeline as Code + Application Deployment Automation. The students dealt with practical issues like SSH key permissions, firewall (security group) configuration, environment dependencies (Babel), and pipeline debugging.

