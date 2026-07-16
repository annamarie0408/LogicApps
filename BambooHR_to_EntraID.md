# Automated User Provisioning: BambooHR → Microsoft Entra ID (Azure Logic App)

This article walks through an Azure Logic App that automates new-hire account creation. Every day, it pulls a custom employee report from **BambooHR**, filters it down to active employees at your company domain, checks whether each one already has a **Microsoft Entra ID** (Azure AD) account, and creates one if it doesn't exist yet.

It's a lightweight, no-code/low-code alternative to a full HR-to-IT provisioning pipeline — useful for small-to-mid-size IT teams that don't want to stand up a full identity governance product just to keep Entra ID in sync with BambooHR.

## What it does

1. **Runs on a daily schedule** (Logic App `Recurrence` trigger).
2. **Retrieves a BambooHR API key** from Azure Key Vault (never hardcoded).
3. **Calls the BambooHR "custom report" API** to pull first name, last name, work email, and employment status for every employee.
4. **Parses the JSON response** into a structured list.
5. **Loops through each employee** and:
   - Skips anyone whose work email doesn't match your company domain.
   - Skips anyone marked `Terminated` in BambooHR.
   - For everyone else, queries Microsoft Graph to see if a matching Entra ID account already exists.
   - If no account exists, creates one via Microsoft Graph, with a forced password reset on first sign-in.
6. **Logs a reason for every skip** (wrong domain, terminated, or already provisioned) so runs are auditable.

## Architecture

```mermaid
flowchart TD
    A[Daily Recurrence Trigger] --> B[Get BambooHR API Key from Key Vault]
    B --> C[POST: BambooHR Custom Report]
    C --> D[Parse JSON: employees array]
    D --> E[Get Entra ID app credentials from Key Vault]
    E --> F[Sign in to Microsoft Graph<br/>client_credentials flow]
    F --> G{For each employee}
    G --> H{Email ends with<br/>company domain?}
    H -- No --> H1[Log: skipped, wrong domain]
    H -- Yes --> I{Employment status<br/>≠ Terminated?}
    I -- No --> I1[Log: skipped, inactive]
    I -- Yes --> J[GET user from Entra ID<br/>by mail/UPN]
    J --> K{User exists?}
    K -- Yes --> K1[Log: already exists]
    K -- No --> L[POST: create user in Entra ID<br/>force password reset]
```

## Prerequisites

- An Azure subscription (Azure Commercial or Azure Government — see note below on endpoints)
- A BambooHR account with API access and a generated API key
- An Entra ID **app registration** with:
  - `User.ReadWrite.All` (application permission, admin-consented)
  - A client secret
- Azure Key Vault with the following secrets stored:
  | Secret name | Value |
  |---|---|
  | `BambooSecret` | Your BambooHR API key |
  | `ClientID` | Entra ID app registration client ID |
  | `SecretID` | Entra ID app registration client secret |
  | `TenantID` | Your Entra ID tenant ID |
- A Logic App (Consumption or Standard) with API connections to Key Vault

> **Azure Government note:** This workflow was originally built against Azure Government endpoints (`login.microsoftonline.us`, `graph.microsoft.us`). If you're on commercial Azure, swap these for `login.microsoftonline.com` and `graph.microsoft.com` respectively.

## Step-by-step breakdown

### 1. Get the BambooHR API key
A Key Vault connector retrieves the API key as a secret at runtime — it's marked as `secureData` in the workflow so it never appears in run history logs.

### 2. Pull the employee report
BambooHR's [custom reports API](https://documentation.bamboohr.com/reference) is called with basic auth (API key as username, literal `x` as password — this is BambooHR's documented convention). The request asks for four fields: first name, last name, work email, and field ID `16` (in most BambooHR instances, this maps to employment status — check your own custom report field mapping, since field IDs can vary by account).

### 3. Parse the response
A `Parse JSON` action defines the schema for the `employees` array so downstream actions can reference fields like `firstName` and `workEmail` directly instead of doing manual string parsing.

### 4. Authenticate to Microsoft Graph
While the employee report is being fetched, the workflow separately retrieves the Entra ID app's client ID, client secret, and tenant ID from Key Vault, then performs an OAuth2 client-credentials token request against the Microsoft identity platform.

### 5. Loop and filter
For each employee:
- **Domain check** — `endsWith(toLower(workEmail), '@yourcompany.com')`. This keeps the automation from acting on contractors, vendors, or other non-company addresses that might appear in the same BambooHR instance.
- **Status check** — skips anyone whose status equals `Terminated`.

### 6. Check for an existing Entra ID account
A Graph `GET /users` call filters by `mail` or `userPrincipalName` matching the BambooHR work email.

### 7. Create the account if missing
If the Graph query returns no results, a `POST /users` call creates the account with:
- `displayName`, `givenName`, `surname` populated from BambooHR
- A generated `userPrincipalName` / `mail` in `firstname.lastname@yourcompany.com` format
- `forceChangePasswordNextSignIn: true`
- A randomly generated temporary password (via `guid()`)

If the account already exists, a `Compose` action just logs that fact for the run history.

## Sanitized workflow JSON

<details>
<summary>Click to expand full Logic App definition (placeholders in ALL_CAPS)</summary>

```json
{
  "definition": {
    "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
    "contentVersion": "1.0.0.0",
    "triggers": {
      "Recurrence": {
        "type": "Recurrence",
        "recurrence": {
          "interval": 1,
          "frequency": "Day",
          "timeZone": "YOUR_TIME_ZONE"
        }
      }
    },
    "actions": {
      "Get_secret_-_BambooSecret": {
        "type": "ApiConnection",
        "inputs": {
          "host": { "connection": { "name": "@parameters('$connections')['keyvault']['connectionId']" } },
          "method": "get",
          "path": "/secrets/@{encodeURIComponent('BambooSecret')}/value"
        },
        "runAfter": {},
        "runtimeConfiguration": { "secureData": { "properties": ["inputs", "outputs"] } }
      },
      "POST_-_Get_Employee_Info": {
        "type": "Http",
        "inputs": {
          "uri": "https://YOUR_SUBDOMAIN.bamboohr.com/api/gateway.php/YOUR_COMPANY/v1/reports/custom",
          "method": "POST",
          "headers": { "Accept": "application/json", "Content-Type": "application/json" },
          "body": {
            "title": "Status Report",
            "fields": ["firstName", "lastName", "workEmail", "16"]
          },
          "authentication": {
            "type": "Basic",
            "username": "@{body('Get_secret_-_BambooSecret')?['value']}",
            "password": "x"
          }
        },
        "runAfter": { "Get_secret_-_BambooSecret": ["Succeeded"] },
        "runtimeConfiguration": { "contentTransfer": { "transferMode": "Chunked" } }
      },
      "Parse_JSON": {
        "type": "ParseJson",
        "inputs": {
          "content": "@body('POST_-_Get_Employee_Info')",
          "schema": {
            "type": "object",
            "properties": {
              "employees": {
                "type": "array",
                "items": {
                  "type": "object",
                  "properties": {
                    "firstName": { "type": "string" },
                    "lastName": { "type": "string" },
                    "workEmail": { "type": ["string", "null"] },
                    "employmentHistoryStatus": { "type": ["string", "null"] }
                  }
                }
              }
            }
          }
        },
        "runAfter": { "POST_-_Get_Employee_Info": ["Succeeded"] }
      },
      "For_each": {
        "type": "Foreach",
        "foreach": "@body('Parse_JSON')?['employees']",
        "actions": {
          "Condition_-_Has_Company_Email": {
            "type": "If",
            "expression": {
              "and": [
                { "equals": ["@endsWith(toLower(coalesce(items('For_each')?['workEmail'], '')), '@yourcompany.com')", true] }
              ]
            },
            "actions": {
              "Condition_-_Employment_is_Active": {
                "type": "If",
                "expression": {
                  "and": [
                    { "not": { "equals": ["@item()?['employmentHistoryStatus']", "Terminated"] } }
                  ]
                },
                "actions": {
                  "GET_-_Entra_ID_User_Info": {
                    "type": "Http",
                    "inputs": {
                      "uri": "https://graph.microsoft.com/v1.0/users?$filter=mail eq '@{items('For_each')?['workEmail']}' or userPrincipalName eq '@{items('For_each')?['workEmail']}'&$select=id,mail,accountEnabled",
                      "method": "GET",
                      "authentication": {
                        "type": "Raw",
                        "value": "Bearer @{body('POST_-_Sign_in_with_Auth_App_Microsoft')?['access_token']}"
                      }
                    },
                    "runtimeConfiguration": { "contentTransfer": { "transferMode": "Chunked" } }
                  },
                  "Condition_-_Check_if_we_need_to_create_the_user": {
                    "type": "If",
                    "expression": {
                      "and": [
                        { "equals": ["@empty(body('GET_-_Entra_ID_User_Info')?['value'])", true] }
                      ]
                    },
                    "actions": {
                      "POST_-_Add_user_to_Entra_ID": {
                        "type": "Http",
                        "inputs": {
                          "uri": "https://graph.microsoft.com/v1.0/users",
                          "method": "POST",
                          "headers": { "Content-Type": "application/json" },
                          "body": {
                            "accountEnabled": true,
                            "displayName": "@{item()?['firstName']} @{item()?['lastName']}",
                            "givenName": "@{item()?['firstName']}",
                            "surname": "@{item()?['lastName']}",
                            "mailNickname": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}",
                            "userPrincipalName": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}@yourcompany.com",
                            "mail": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}@yourcompany.com",
                            "passwordProfile": {
                              "forceChangePasswordNextSignIn": true,
                              "password": "TempPass@{guid()}"
                            }
                          },
                          "authentication": {
                            "type": "Raw",
                            "value": "Bearer @{body('POST_-_Sign_in_with_Auth_App_Microsoft')?['access_token']}"
                          }
                        },
                        "runtimeConfiguration": { "contentTransfer": { "transferMode": "Chunked" } }
                      }
                    },
                    "else": {
                      "actions": {
                        "SKIPPING_Message_(Entra_ID_Account)": {
                          "type": "Compose",
                          "inputs": "The user: @{item()?['firstName']} @{item()?['lastName']} already exists in Entra ID"
                        }
                      }
                    },
                    "runAfter": { "GET_-_Entra_ID_User_Info": ["Succeeded"] }
                  }
                },
                "else": {
                  "actions": {
                    "SKIPPING_Message_(Status)": {
                      "type": "Compose",
                      "inputs": "SKIPPING @{items('For_each')?['firstName']} @{items('For_each')?['lastName']}\n@{coalesce(items('For_each')?['workEmail'], '(no email)')}\n\nREASON: Their Status was @{item()?['employmentHistoryStatus']}\n"
                    }
                  }
                }
              }
            },
            "else": {
              "actions": {
                "SKIPPING_Message_(Email)": {
                  "type": "Compose",
                  "inputs": "SKIPPING: @{items('For_each')?['firstName']} @{items('For_each')?['lastName']}, \n@{coalesce(items('For_each')?['workEmail'], '(no email)')}\n\nREASON: workEmail did not end in @yourcompany.com\n"
                }
              }
            }
          }
        },
        "runAfter": { "POST_-_Sign_in_with_Auth_App_Microsoft": ["Succeeded"] }
      },
      "Get_secret_ClientID": {
        "type": "ApiConnection",
        "inputs": {
          "host": { "connection": { "name": "@parameters('$connections')['keyvault-1']['connectionId']" } },
          "method": "get",
          "path": "/secrets/@{encodeURIComponent('ClientID')}/value"
        },
        "runAfter": { "Parse_JSON": ["Succeeded"] },
        "runtimeConfiguration": { "secureData": { "properties": ["inputs", "outputs"] } }
      },
      "Get_secret_SecretID": {
        "type": "ApiConnection",
        "inputs": {
          "host": { "connection": { "name": "@parameters('$connections')['keyvault-1']['connectionId']" } },
          "method": "get",
          "path": "/secrets/@{encodeURIComponent('SecretID')}/value"
        },
        "runAfter": { "Get_secret_ClientID": ["Succeeded"] },
        "runtimeConfiguration": { "secureData": { "properties": ["inputs", "outputs"] } }
      },
      "Get_secret_TenantID": {
        "type": "ApiConnection",
        "inputs": {
          "host": { "connection": { "name": "@parameters('$connections')['keyvault-1']['connectionId']" } },
          "method": "get",
          "path": "/secrets/@{encodeURIComponent('TenantID')}/value"
        },
        "runAfter": { "Get_secret_SecretID": ["Succeeded"] },
        "runtimeConfiguration": { "secureData": { "properties": ["inputs", "outputs"] } }
      },
      "POST_-_Sign_in_with_Auth_App_Microsoft": {
        "type": "Http",
        "inputs": {
          "uri": "https://login.microsoftonline.com/@{body('Get_secret_TenantID')?['value']}/oauth2/v2.0/token",
          "method": "POST",
          "headers": { "Content-Type": "application/x-www-form-urlencoded" },
          "body": "grant_type=client_credentials&client_id=@{body('Get_secret_ClientID')?['value']}&scope=https://graph.microsoft.com/.default&client_secret=@{body('Get_secret_SecretID')?['value']}"
        },
        "runAfter": { "Get_secret_TenantID": ["Succeeded"] },
        "runtimeConfiguration": { "contentTransfer": { "transferMode": "Chunked" } }
      }
    },
    "outputs": {},
    "parameters": {
      "$connections": { "type": "Object", "defaultValue": {} }
    }
  },
  "parameters": {
    "$connections": {
      "type": "Object",
      "value": {
        "keyvault": {
          "id": "/subscriptions/YOUR_SUBSCRIPTION_ID/providers/Microsoft.Web/locations/YOUR_REGION/managedApis/keyvault",
          "connectionId": "/subscriptions/YOUR_SUBSCRIPTION_ID/resourceGroups/YOUR_RESOURCE_GROUP/providers/Microsoft.Web/connections/keyvault-1",
          "connectionName": "keyvault-1",
          "connectionProperties": {}
        },
        "keyvault-1": {
          "id": "/subscriptions/YOUR_SUBSCRIPTION_ID/providers/Microsoft.Web/locations/YOUR_REGION/managedApis/keyvault",
          "connectionId": "/subscriptions/YOUR_SUBSCRIPTION_ID/resourceGroups/YOUR_RESOURCE_GROUP/providers/Microsoft.Web/connections/keyvault-1",
          "connectionName": "keyvault-1",
          "connectionProperties": {}
        }
      }
    }
  }
}
```

</details>

## Setup checklist

1. Replace every `YOUR_*` / `yourcompany.com` placeholder above with your own values.
2. Deploy two Key Vault API connections (or reuse one connection twice, as this example does) and grant the Logic App's managed identity **Get** permission on secrets.
3. Populate the four secrets (`BambooSecret`, `ClientID`, `SecretID`, `TenantID`) in Key Vault.
4. Confirm your BambooHR custom report field ID for employment status — it isn't always `16`; check your BambooHR account's report field mappings.
5. Grant admin consent for `User.ReadWrite.All` on the Entra ID app registration.
6. Test with the recurrence trigger disabled first, and review the `Compose` (skip/log) actions in run history before enabling the schedule.

## Security notes

- API keys and client secrets are pulled from Key Vault at runtime and never stored in the workflow definition itself.
- The Key Vault connector actions are flagged with `secureData` so their inputs/outputs are redacted from Logic App run history.
- The Entra ID app registration should be scoped to the **minimum permission needed** (`User.ReadWrite.All` at the application level) — avoid broader Graph scopes.
- Generated temporary passwords use `guid()` for randomness and force a reset on first sign-in, so the temporary password is never actually usable long-term.
- Consider adding an approval step (e.g., a Teams/email adaptive card) before account creation if you want a human in the loop rather than fully automated provisioning.

## Possible extensions

- Add a corresponding **offboarding** flow that disables Entra ID accounts when BambooHR marks someone `Terminated`.
- Assign default license SKUs or group memberships at creation time via additional Graph calls.
- Post a daily summary (created / skipped counts) to a Teams channel or via email instead of relying solely on `Compose` logging.
- Swap the domain-suffix filter for a BambooHR custom field (e.g., a "company" or "entity" field) if you're managing multiple domains from one BambooHR instance.
