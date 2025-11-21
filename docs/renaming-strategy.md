# Project Renaming Strategy

Google Cloud Project IDs (e.g., `cinefilm-platform`) are **immutable**. You cannot change them.
However, you can change the **Display Name** (what you see in the console).

## Strategy for your 3 Startups

Since you have 3 distinct startups, we should map your existing projects to them or create new ones if the IDs are too confusing.

| Startup | Domain | Current Project ID | Proposed Display Name |
|---------|--------|--------------------|-----------------------|
| **Cinefilm** | `cinefilm.tech` | `cinefilm-platform` | **Cinefilm Tech** |
| **Flutty** | `flutty.store` | `expriment-cli` | **Flutty Store** |
| **Painpointly** | `painpointly.com` | `gen-lang-client...` | **Painpointly** |

*Note: `gen-lang-client-0847021877` is a terrible ID for a real startup. It screams "temporary".*

## Recommendation
1.  **Keep `cinefilm-platform`**: The ID is good. Just update the display name.
2.  **Rename `expriment-cli`**: Update display name to "Flutty Store". The ID is okay-ish, but not great.
3.  **MIGRATE `painpointly`**: Create a **NEW** project called `painpointly-app` (or similar). The current ID (`gen-lang-client...`) is technical debt waiting to happen.

## Action Plan
1.  Update Display Names for the first two.
2.  Create a new project for Painpointly.
3.  Update `.firebaserc` to reflect this clean structure.
