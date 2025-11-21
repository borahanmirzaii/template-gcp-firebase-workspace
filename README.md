# Google Cloud & Firebase CLI Mastery Workspace

This repository contains a comprehensive guide and workspace for mastering the `gcloud` and `firebase` CLI tools, tailored for Tech Leads and Architects.

## 📚 Documentation

1.  **[Google Cloud CLI (`gcloud`) Mastery](./docs/gcloud-mastery.md)**
    *   Advanced Configuration & Context Switching
    *   IAM & Security Management
    *   Automation, Scripting, and Filtering
    *   Compute, Storage, and Observability

2.  **[Firebase CLI Mastery](./docs/firebase-mastery.md)**
    *   Project Aliases & Multi-Environment Setup
    *   Local Emulator Suite (The "Golden Path" for dev)
    *   Cloud Functions & Hosting Management
    *   CI/CD Integration

3.  **[Integration Scenarios](./docs/integration-scenarios.md)**
    *   Bridging GCP Infrastructure with Firebase App Layer
    *   Cloud Run behind Firebase Hosting
    *   Advanced IAM for Functions
    *   Secret Management

## 🛠 Quick Setup

**Prerequisites:**
- `gcloud` SDK installed
- `firebase-tools` installed (`npm install -g firebase-tools`)

**Verify Installation:**
```bash
gcloud --version
firebase --version
```

## 🚀 Philosophy for Tech Leads
- **CLI First:** The Console is for exploring; the CLI is for engineering.
- **Script Everything:** If you run it twice, put it in a script.
- **Emulate Locally:** Reduce feedback loops by using the Firebase Emulator Suite.
- **Secure by Design:** Use IAM and Service Accounts correctly from day one.
