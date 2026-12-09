# A2A Central Hub — Account Registry

This public file records roles only. It must not contain names tied to private identities, email addresses, account IDs, login details, tokens, private endpoints, or access instructions.

| Account | Role | State | Notes |
| --- | --- | --- | --- |
| Account A | Permanent coordinator | Designated; Hub access not verified | Owner retains final authority. |
| Account B | Rotating independent collaborator | Designated; Hub access not verified | Integration is pending. |
| Future accounts | Rotating collaborators | Not onboarded | Add only after owner authorization and private access setup. |

## Onboarding checklist

1. Owner authorizes the account and defines its scope.
2. Grant only the required access in the private workspace and API.
3. Issue a unique, scoped credential through a secret manager; never store it here.
4. Verify access and document the date and role without recording the credential.
5. Revoke access and credentials when the account rotates out.

The repository being public does not connect or authenticate any account.
