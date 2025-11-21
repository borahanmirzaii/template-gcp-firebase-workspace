# Firebase CLI Mastery for Tech Leads

Firebase CLI is the control center for the Firebase platform. For a Tech Lead, the focus is on **local emulation**, **safe deployment pipelines**, and **multi-environment management**.

## 1. Project Aliases & Environments
Manage Dev, Staging, and Prod environments within the same codebase using `.firebaserc`.

### Setting up Aliases
```bash
# Add a project alias
firebase use --add

# Select 'prod' project and alias it as 'production'
# Select 'dev' project and alias it as 'development'
```

### Switching Environments
```bash
firebase use development
firebase use production
```

**Best Practice:** Commit `.firebaserc` to git so the team shares these aliases.

## 2. The Local Emulator Suite (Critical)
Never develop against production. The Emulator Suite mimics Firebase services locally.

### Initialization
```bash
firebase init emulators
```
Select Firestore, Functions, Auth, and Hosting.

### Running Emulators
```bash
# Run emulators and export data on exit
firebase emulators:start --import=./firebase-data --export-on-exit=./firebase-data
```

### Scripting with Emulators
Run your test suite against the emulators automatically.
```bash
firebase emulators:exec "npm test"
```
This command starts the emulators, runs the script, and shuts them down.

## 3. Cloud Functions Management

### Shell
Debug functions interactively.
```bash
firebase functions:shell
```

### Config Variables (Gen 2 uses Secrets Manager, Gen 1 uses config)
```bash
# Set config (Gen 1)
firebase functions:config:set stripe.key="sk_test_..."

# Get config
firebase functions:config:get > .runtimeconfig.json # Needed for local emulation
```

### Deploying Specific Functions
Don't deploy everything if you only changed one function.
```bash
firebase deploy --only functions:onUserCreated,functions:processPayment
```

## 4. Hosting & Preview Channels
Create temporary URLs for PR reviews without affecting production.

```bash
# Deploy to a preview channel (expires in 7 days)
firebase hosting:channel:deploy pr-123

# Deploy to live
firebase deploy --only hosting
```

## 5. Database Management (Firestore)

### Indexes
Firestore requires indexes for complex queries. These are defined in `firestore.indexes.json`.
If a query fails locally, the error message provides a link to create the index.
**Workflow:**
1. Run app against Emulators.
2. Trigger queries.
3. `firestore.indexes.json` is automatically updated (if configured) or you manually add them.
4. Deploy indexes: `firebase deploy --only firestore:indexes`

### Security Rules
Always test rules locally.
```bash
firebase deploy --only firestore:rules
```

## 6. CI/CD Integration

### Authentication
Never store user credentials in CI. Use a Service Account or a CI token.

**Option A: CI Token (Legacy but common)**
```bash
firebase login:ci
# Returns a token. Set as FIREBASE_TOKEN env var in CI.
```

**Option B: Google Cloud Service Account (Recommended)**
1. Create a Service Account with "Firebase Admin" roles.
2. Download key file.
3. Set `GOOGLE_APPLICATION_CREDENTIALS` in CI.

## 7. Extensions
Install pre-packaged solutions via CLI.
```bash
firebase ext:install firebase/stripe-firestore-stripe-payments --project=my-project
```

## 8. Cheatsheet for Tech Leads

| Task | Command |
|------|---------|
| **Start Dev Env** | `firebase emulators:start` |
| **Deploy All** | `firebase deploy` |
| **Deploy Rules** | `firebase deploy --only firestore:rules` |
| **List Projects** | `firebase projects:list` |
| **Log Output** | `firebase functions:log` |
