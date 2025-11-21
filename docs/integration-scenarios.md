# Integration Scenarios: GCloud + Firebase

As a Tech Lead, you often need to bridge the gap between "Firebase" (Frontend/Mobile focus) and "Google Cloud" (Backend/Infrastructure focus). They are the same platform, but accessed via different doors.

## 1. The Relationship
- **Firebase Projects ARE Google Cloud Projects.**
- `firebase-tools` manages the "Backend-as-a-Service" layer (Auth, Firestore, Hosting).
- `gcloud` manages the infrastructure layer (Compute, IAM, VPC, Logs).

## 2. Scenario: Advanced IAM for Cloud Functions
Firebase CLI deploys Cloud Functions, but `gcloud` manages their deep security.

**Task:** You want a Cloud Function to access a private GCS bucket, but the default service account is too permissive.

1.  **Create a custom Service Account (SA) via `gcloud`:**
    ```bash
    gcloud iam service-accounts create function-uploader-sa
    ```
2.  **Grant specific permissions:**
    ```bash
    gcloud storage buckets add-iam-policy-binding gs://private-bucket \
        --member="serviceAccount:function-uploader-sa@PROJECT_ID.iam.gserviceaccount.com" \
        --role="roles/storage.objectCreator"
    ```
3.  **Deploy Function using Firebase, but specify the SA:**
    (In your `functions/index.js` v2 code)
    ```javascript
    const { setGlobalOptions } = require("firebase-functions/v2");
    setGlobalOptions({ serviceAccount: "function-uploader-sa@PROJECT_ID.iam.gserviceaccount.com" });
    ```

## 3. Scenario: Cloud Run + Firebase Hosting
You want to host a Next.js SSR app (Cloud Run) behind Firebase Hosting (CDN + Custom Domain).

1.  **Build and Deploy Container via `gcloud`:**
    ```bash
    gcloud run deploy nextjs-app --source . --region us-central1 --allow-unauthenticated
    ```
2.  **Configure Firebase Hosting (`firebase.json`):**
    ```json
    "hosting": {
      "rewrites": [ {
        "source": "**",
        "run": {
          "serviceId": "nextjs-app",
          "region": "us-central1"
        }
      } ]
    }
    ```
3.  **Deploy Hosting Config via `firebase`:**
    ```bash
    firebase deploy --only hosting
    ```

## 4. Scenario: Secret Management
Firebase Functions (2nd Gen) integrates natively with Google Cloud Secret Manager.

1.  **Create Secret via `gcloud`:**
    ```bash
    printf "super-secret-api-key" | gcloud secrets create STRIPE_KEY --data-file=-
    ```
2.  **Access in Firebase Function:**
    ```javascript
    const { defineSecret } = require('firebase-functions/params');
    const stripeKey = defineSecret('STRIPE_KEY');

    exports.pay = onCall({ secrets: [stripeKey] }, (request) => {
        const key = stripeKey.value();
        // ...
    });
    ```

## 5. Scenario: Viewing Logs
Firebase Console logs are basic. Use `gcloud` for advanced filtering.

**Task:** Find all errors in the last hour for a specific function.
```bash
gcloud logging read "resource.type=cloud_function AND severity>=ERROR AND timestamp>=\"$(date -v-1H +%Y-%m-%dT%H:%M:%SZ)\"" --format="json"
```
