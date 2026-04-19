# End-to-End Infrastructure Automation & CI/CD Pipeline 🤖⚙️

This project demonstrates a production-grade **DevOps Lifecycle** using **Ansible** for configuration management and **GitHub Actions** for Continuous Integration and Deployment (CI/CD). It automates the entire process of system provisioning and application deployment with zero manual intervention.

## 🏗️ Architecture & Workflow
The pipeline follows a modern DevOps workflow:
1. **Developer Push:** Code is pushed to the GitHub repository.
2. **CI (Continuous Integration):** GitHub Actions triggers a syntax check to validate Ansible playbooks.
3. **CD (Continuous Deployment):** Upon successful validation, a **Self-hosted Runner** on the target machine executes the deployment.
4. **Target State:** The server is configured with the desired users, directories, and applications.

## 🛠️ Tech Stack
* **Orchestration:** Ansible (YAML)
* **CI/CD Platform:** GitHub Actions
* **Runner Type:** Self-hosted (on macOS/Linux)
* **Infrastructure as Code (IaC):** Idempotent system configuration
* **Security:** GitHub Secrets for encrypted credential handling

## ✨ Key Features
- **Automated CI:** Real-time syntax validation on every push.
- **Secure Remote CD:** Bridging cloud CI/CD with local/private infrastructure via Self-hosted runners.
- **System Provisioning:** Automated user creation, permission handling, and directory setup.
- **Idempotency:** Ensures the server stays in the desired state without redundant changes.

## 📁 Project Structure
```plaintext
.
├── .github/workflows
│   ├── ansible-check.yml   # CI: Syntax Validation
│   └── deploy.yml          # CD: Automated Deployment
├── hosts                   # Inventory file
├── setup-system.yml        # Main Provisioning Playbook
├── deploy-monitor.yml      # Monitoring Stack Playbook
├── .gitignore              # Excluding runner binaries & logs
└── README.md               # Documentation
```

## 🚀 How to Use
Configure Runner: Ensure your self-hosted runner is active (./run.sh).

Setup Secrets: Add SUDO_PASSWORD to your GitHub Repository Secrets.

Push Changes: Simply push to the main branch to trigger the automated deployment.

📸 Proof of Automation
GitHub Actions Execution

![Output](cicd.jpeg)


Developed by Hiruka Warnakula - Final-year IT Student