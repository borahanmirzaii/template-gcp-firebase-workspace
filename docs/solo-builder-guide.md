# 🛡️ The Solo Builder's Guide to Google Cloud

This guide is tailored for you: a solo developer/indie hacker building on GCP. You don't have an IT department, so you need to be your own Platform Engineer.

## 1. Your Current Infrastructure Audit
*Based on live analysis of your account.*

### 🏛️ Organization Structure
*   **Organization:** `None` (You are using a personal `@gmail.com` account).
*   **Implication:** You cannot use "Folders" or "Org Policies". Everything is flat.
*   **Action:** This is fine for now. If you incorporate, create a Google Workspace account to get an Organization resource.

### 💳 Billing & Cost Control
*   **Status:** You have 2 active billing accounts.
*   **Risk:** Without an Org, if you lose access to your Gmail, you lose everything.
*   **Best Practice:**
    1.  **Set Budgets:** Go to Billing > Budgets & Alerts. Set a budget of $10 (or your comfort limit) with email alerts at 50%, 90%, and 100%.
    2.  **Export Billing:** Set up BigQuery export for billing data (even if you don't use it yet, you'll thank yourself later).

### 🔐 IAM & Security (The "Bus Factor")
*   **Current State:** You are the sole `Owner` of your projects.
*   **Critical Risk:** If you get locked out of your Google Account (e.g., bot flagging), your entire business dies.
*   **Fix Immediately:**
    1.  Create a **secondary** Gmail account (e.g., `borahan.backup@gmail.com`).
    2.  Grant it `Owner` access to your critical projects (`cinefilm-platform`, etc.).
    3.  Print the backup codes for both accounts and put them in a physical safe.

## 2. The "Indie Stack" on GCP
Don't over-engineer. Use services that scale to zero and require zero maintenance.

| Component | Recommended Service | Why? |
|-----------|---------------------|------|
| **Compute** | **Cloud Run** | Scales to zero. No OS to patch. Pay only for requests. |
| **Frontend** | **Firebase Hosting** | Global CDN, free SSL, easy deploy. |
| **Database** | **Firestore** (or Supabase) | Firestore is native, serverless, and has a generous free tier. |
| **Auth** | **Firebase Auth** | Don't roll your own auth. Ever. |
| **Cron Jobs** | **Cloud Scheduler** | Triggers your Cloud Run endpoints. |
| **Secrets** | **Secret Manager** | Never commit `.env` files. |

**❌ Avoid (Unless you have $1000/mo and a DevOps team):**
*   **GKE (Kubernetes):** Too complex and expensive for solo devs.
*   **Cloud SQL:** Minimum cost is ~$10-50/mo even if idle. Use Firestore or a managed Postgres like Supabase/Neon if you need SQL.
*   **Compute Engine (VMs):** You have to patch the OS. Only use for specific workloads (e.g., scraping scripts).

## 3. Workflow for One
How to move fast without breaking things.

### Environment Strategy
You don't need complex "Dev/Test/Staging/Prod" pipelines.
*   **Local:** Use Firebase Emulators.
*   **Prod:** Your live project.
*   **Preview:** Use Firebase Hosting Preview Channels for testing changes before merging.

### CI/CD (GitHub Actions)
Automate deployment.
1.  **Push to `main`** -> Deploys to Prod.
2.  **Pull Request** -> Deploys to Preview Channel.

## 4. Immediate Action Plan
1.  [ ] **Backup Admin:** Add a secondary Gmail as Owner to `cinefilm-platform`.
2.  [ ] **Budget Alert:** Set a $50 budget alert on your billing account.
3.  [ ] **Cleanup:** You deleted 17 junk projects. Great start. Keep it clean.
