# Google Cloud & Firebase: The Missing Manual for Tech Leads

Since you are new to this ecosystem, this guide breaks down the mental model you need. It is different from AWS or Azure.

## 1. The Hierarchy of Power
Everything in Google Cloud exists in a strict hierarchy.

```mermaid
graph TD
    O[Organization (Your Company)] --> F1[Folder: Engineering]
    O --> F2[Folder: Marketing]
    F1 --> P1[Project: App-Dev]
    F1 --> P2[Project: App-Prod]
    P1 --> R1[Resources (VMs, Databases, Functions)]
    P2 --> R2[Resources (VMs, Databases, Functions)]
```

### 🏢 Organization (The Root)
*   Top-level node. Usually your company domain (e.g., `company.com`).
*   Centralized control for policies (e.g., "No one can create public buckets").

### 📁 Folders (Optional)
*   Used to group projects (e.g., by Department or Environment).
*   Policies applied here trickle down.

### 📦 Projects (The Atom)
*   **CRITICAL:** The Project is the fundamental unit of billing, permission, and enabling APIs.
*   **Everything lives in a project.** You cannot have a "floating" database.
*   **Firebase:** A "Firebase Project" **IS** a Google Cloud Project. It just has specific Firebase configurations enabled.
    *   *Analogy:* GCP is the house. Firebase is the living room furniture. It's still the same house.

## 2. How Billing Works 💸
Billing is separate from the Project hierarchy but linked to it.

*   **Billing Account:** This holds your Credit Card or Invoice details.
*   **Linkage:** A Project is "linked" to exactly one Billing Account.
*   **Many-to-One:** One Billing Account can pay for 50 different Projects.

**The Danger Zone:**
*   If a Billing Account is closed (card expired), **ALL** linked projects stop working.
*   **Budgets & Alerts:** You set these on the *Billing Account*, not just the project.

## 3. Identity & Access (IAM)
Google uses a unified identity system.

*   **Principals:** Users (`you@gmail.com`), Groups (`devs@company.com`), or Service Accounts (`app@project.iam...`).
*   **Roles:** Collections of permissions (e.g., `roles/editor`, `roles/viewer`).
*   **Bindings:** Connecting a Principal to a Role on a specific Resource (or Project).

## 4. Your Current State (Hypothesis)
Based on your project list, you have a mix of:
1.  **"Studio" Projects:** Likely auto-created by tools like Vertex AI or Firebase.
2.  **Explicit Projects:** `coffee-spark-ai-barista`, `cinefilm-platform`.
3.  **State:** Most seem to be "Free Tier" or "Development" as they didn't show active heavy resources in the quick scan.

## 5. Next Steps to "Own" Your Infra
1.  **Consolidate:** Identify which projects are junk and delete them.
2.  **Billing Check:** Ensure your main projects are linked to a valid Billing Account.
3.  **Security:** Ensure you are the `Owner` of all projects.
