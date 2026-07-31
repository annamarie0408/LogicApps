# Step-by-Step: Building a BambooHR → Entra ID Auto-Provisioning Logic App

This is a click-by-click walkthrough for building the automation described in [the overview article](https://github.com/annamarie0408/LogicApps/blob/main/BambooHR_to_EntraID.md). Follow the steps in order — each part builds on the one before it.

Replace `yourcompany.com`, `YOUR_SUBDOMAIN`, and any other placeholder text with your own values as you go.

---

## Part 1: BambooHR Setup

### Step 1.1 — Log in to BambooHR as an admin

Go to `https://YOUR_SUBDOMAIN.bamboohr.com` and log in with an administrator account.

### Step 1.2 — Open API Keys settings

Click your name/avatar → **Account Settings** → **API Keys**.

### Step 1.3 — Generate a new API key

Click **Add New Key**, give it a descriptive name (e.g., "Entra ID Provisioning"), and generate it.

### Step 1.4 — Copy and store the API key

Copy the key immediately — BambooHR only shows it once. You'll store this in Key Vault in Part 3.


---

## Part 2: Entra ID App Registration

### Step 2.1 — Open the Entra admin center

Go to `https://entra.microsoft.com` (or `https://portal.azure.us` → Entra ID if you're on Azure Government).

### Step 2.2 — Start a new app registration
<img width="1038" height="495" alt="image" src="https://github.com/user-attachments/assets/6def585b-e567-4000-9f2e-cf7bae7f72ac" />


**Identity** → **Applications** → **App registrations** → **New registration**.

### Step 2.3 — Name and register the app
<img width="1130" height="768" alt="image" src="https://github.com/user-attachments/assets/48e7484d-9e96-40ce-99c6-6f02453da969" />


Give it a name (e.g., "BambooHR Provisioning App"), leave supported account types as single-tenant, and click **Register**.

### Step 2.4 — Copy the Application (client) ID and Directory (tenant) ID
<img width="1711" height="582" alt="image" src="https://github.com/user-attachments/assets/2479b422-a568-48a6-b503-d10bcebe4618" />


These go into Key Vault as `ClientID` and `TenantID`.

### Step 2.5 — Create a client secret

**Certificates & secrets** → **New client secret** → set a description and expiration → **Add**.

### Step 2.6 — Copy the client secret value
<img width="1708" height="775" alt="image" src="https://github.com/user-attachments/assets/cf32b75b-156d-4d59-902e-dcc0b0629ded" />


Copy the **Value** (not the Secret ID) immediately — it's hidden after you leave the page. This becomes `SecretID` in Key Vault.

### Step 2.7 — Add Microsoft Graph API permissions

**API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**.

### Step 2.8 — Select User.ReadWrite.All

Search for `User.ReadWrite.All`, check it, and click **Add permissions**.

### Step 2.9 — Grant admin consent
<img width="1747" height="797" alt="image" src="https://github.com/user-attachments/assets/c1935984-7b72-4c99-8142-0e4ad7666750" />



Click **Grant admin consent for [your tenant]** and confirm. The status column should turn green.

---

## Part 3: Key Vault Setup

### Step 3.1 — Create or open a Key Vault

Create a new Key Vault or use an existing one in the same subscription as your Logic App.

### Step 3.2 — Set access policy / RBAC for the Logic App

Grant **Get** and **List** secret permissions to the identity your Logic App connections will use (typically your own user account when setting up the connection, or a managed identity).

You can also use RBAC and grant your account that you are using to set this up **Key Vault Administrator**.

### Step 3.3 — Add the BambooHR secret

**Secrets** → **Generate/Import** → Name: `BambooSecret` → Value: the BambooHR API key from Step 1.4.

### Step 3.4 — Add the ClientID secret

Name: `ClientID` → Value: from Step 2.4.

### Step 3.5 — Add the SecretID secret

Name: `SecretID` → Value: from Step 2.6.

### Step 3.6 — Add the TenantID secret

Name: `TenantID` → Value: from Step 2.4.
 <img width="1171" height="603" alt="image" src="https://github.com/user-attachments/assets/fa52d544-f3cd-4ca6-a518-b86f4ea810ca" />

---

## Part 4: Building the Logic App

### Step 4.1 — Create the Logic App resource

Choose **Consumption** or **Standard** plan depending on your needs.

### Step 4.2 — Open Logic App Designer

### Step 4.3 — Add the Recurrence trigger

<img width="602" height="802" alt="image" src="https://github.com/user-attachments/assets/3f582ebb-1099-4586-b0fa-257870635aa0" />

Search for **Recurrence**, set Frequency to **Day**, Interval to **1**, and set your time zone.


### Step 4.4 — Add the Key Vault connection

Add a **Key Vault** action ("Get secret"), and authorize the connection when prompted.

### Step 4.5 — Configure "Get secret - BambooSecret"
<img width="598" height="358" alt="image" src="https://github.com/user-attachments/assets/dbc2e451-01cd-4ad6-be37-a92038c23027" />

### Step 4.6 — Add the HTTP action for the BambooHR report
<img width="445" height="1064" alt="image" src="https://github.com/user-attachments/assets/6fc27886-3479-431b-b6e4-9ec9ebbbcd9c" />


Set:
- **URI**: `https://YOUR_SUBDOMAIN.bamboohr.com/api/gateway.php/YOUR_COMPANY/v1/reports/custom`
- **Method**: POST
- **Headers**: `Accept: application/json`, `Content-Type: application/json`
- **Body**: the report request JSON with your field list
- **Authentication**: Basic, username = output of the Key Vault action, password = `x`

### Step 4.7 — Add the Parse JSON action
<img width="444" height="590" alt="image" src="https://github.com/user-attachments/assets/32ec33e3-46e8-4c82-9ba9-6df5c5f82acd" />


Paste the BambooHR response schema (see the appendix in the overview article).

### Step 4.8 — Add the remaining Key Vault "Get secret" actions
<img width="453" height="268" alt="image" src="https://github.com/user-attachments/assets/464a6c76-2850-42b7-9680-6a3fc661912b" />

<img width="450" height="256" alt="image" src="https://github.com/user-attachments/assets/4acaefc2-6a5f-4f80-82fc-97439eb1badf" />

<img width="443" height="266" alt="image" src="https://github.com/user-attachments/assets/94e493ca-b981-4bd5-a5e4-5ca8ee6735e6" />


### Step 4.9 — Add the HTTP action to sign in to Microsoft Graph
<img width="449" height="676" alt="image" src="https://github.com/user-attachments/assets/4006948a-8aa6-4069-8eab-2f1b43717f91" />


Set:
- **URI**: `https://login.microsoftonline.com/{TenantID}/oauth2/v2.0/token`
- **Method**: POST
- **Body**: `grant_type=client_credentials&client_id={ClientID}&scope=https://graph.microsoft.com/.default&client_secret={SecretID}`

### Step 4.10 — Add the "For each" loop

Set it to loop over `employees` from the Parse JSON step.

### Step 4.11 — Add the domain-check Condition
<img width="447" height="282" alt="image" src="https://github.com/user-attachments/assets/53650af9-e9bd-410b-94fd-597c7fe41865" />


Use an expression like `endsWith(toLower(coalesce(item()?['workEmail'], '')), '@yourcompany.com')`.
Make sure to says = true

### Step 4.12 — Add the "log skip" Compose action (email branch)
<img width="443" height="265" alt="image" src="https://github.com/user-attachments/assets/a015e8e9-1718-4c81-8a1c-6b6142dafe36" />

This can have whatever input you want in it. This will not show anywhere except for the run log.

### Step 4.13 — Add the nested employment-status Condition
<img width="606" height="306" alt="image" src="https://github.com/user-attachments/assets/c1e152ff-eb42-41e0-89ca-363d3eac6da9" />


### Step 4.14 — Add the "log skip" Compose action (status branch)
<img width="611" height="253" alt="image" src="https://github.com/user-attachments/assets/b7c5be5b-6337-4b59-a0d3-c28e76dac563" />


### Step 4.15 — Add the Entra ID "GET user" HTTP action
<img width="608" height="827" alt="image" src="https://github.com/user-attachments/assets/b15f6f6c-6ffc-464a-9570-a99b46533d27" />


Set authentication type to **Raw**, value: `Bearer @{body('POST_-_Sign_in_with_Auth_App_Microsoft')?['access_token']}`.

### Step 4.16 — Add the "user exists" Condition
<img width="596" height="271" alt="image" src="https://github.com/user-attachments/assets/4adf8c40-d6ae-4d21-b6c4-47d9e1aa4639" />


### Step 4.17 — Add the "create user" HTTP POST action
<img width="605" height="1036" alt="image" src="https://github.com/user-attachments/assets/341a7c00-079d-422e-ab6b-222bdac0db45" />

{
  "accountEnabled": true,
  "displayName": "@{item()?['firstName']} @{item()?['lastName']} ",
  "givenName": "@{item()?['firstName']}",
  "surname": "@{item()?['lastName']}",
  "mailNickname": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}",
  "userPrincipalName": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}@domain.com",
  "mail": "@{toLower(item()?['firstName'])}.@{toLower(item()?['lastName'])}@domain.com",
  "passwordProfile": {
    "forceChangePasswordNextSignIn": true,
    "password": "@{guid()}"
  }
}

### Step 4.18 — Add the "already exists" Compose action
<img width="599" height="196" alt="image" src="https://github.com/user-attachments/assets/470354b4-bf58-4049-9092-203bb09f6a91" />


### Full For Each Loop ###
<img width="1307" height="972" alt="image" src="https://github.com/user-attachments/assets/a5b34b81-0295-4a7d-819f-0bf1ab92731d" />


### Step 4.19 — Save the Logic App


---

## Part 5: Testing

### Step 5.1 — Disable the recurrence trigger temporarily (optional but recommended)


### Step 5.2 — Run a manual trigger


### Step 5.3 — Review the run history


### Step 5.4 — Inspect the For each loop outputs


Confirm skip reasons look correct and that any newly created accounts show up in Entra ID.

### Step 5.5 — Re-enable the schedule

