# Automated API Testing with Postman CLI

Automated API testing suite powered by **Postman CLI** and **GitHub Actions** to validate API endpoints, status codes, and response payloads continuously.

[![Automated API tests using Postman CLI](https://github.com/sumithpantam/MY-API-Project/actions/workflows/postman.yml/badge.svg)](https://github.com/sumithpantam/MY-API-Project/actions/workflows/postman.yml)

## 📋 Overview
This repository houses Postman collections, environment configurations, and CI/CD workflows designed to automate API regression and integration testing on every push or pull request.

## 🛠 Tech Stack
* **API Testing:** Postman / Postman CLI
* **CI/CD:** GitHub Actions

## 📂 Project Structure
```text
├── .github/
│   └── workflows/
│       └── *.yml               # GitHub Actions workflow for automated test execution
├── collections/                # Postman API test collections (.json)
├── environments/               # Postman environment variables (.json)
└── README.md
```

## 🚀 Getting Started

### Prerequisites
* [Node.js](https://nodejs.org) (v20 or higher)
* [Postman CLI](https://postman.com)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd MY-API-Project
   ```
2. Install Postman CLI (macOS/Linux):
   ```bash
   curl -o- "https://pstmn.io" | sh
   ```
   *(For Windows, follow the [official Postman CLI installation guide](https://postman.com).)*

### Running Tests Locally
Run your Postman collection via the command line:
```bash
postman collection run <path-to-your-collection.json> -e <path-to-your-environment.json>
```

## ⚙️ CI/CD Workflow
The GitHub Actions workflow (`automated-api-tests`) triggers automatically to execute the test suite using Postman CLI. Test results and execution logs can be inspected under the **Actions** tab.
