# Zoho Sprints + GitHub: Automatic "Done" Status After a Pull Request Is Merged

**Project:** `P2 - Lockandopen Services Landing Page`\
**Zoho Sprints work item:** `LSL-I1` --- Landing Page Structure\
**GitHub repository:** `arunkumarthangam22/Resume_Analyzer_HR`\
**Example branch:** `LSL-I1-landing-page`\
**Goal:** When a pull request from a work-item branch is merged into
`main`, automatically change the corresponding Zoho Sprints work item to
**Done**, without manually changing the status.

> **Important:** This guide adds a custom GitHub Actions automation
> using the Zoho Sprints API. The native Zoho Sprints GitHub integration
> already displays/attaches commits and pull requests, but that alone
> does not guarantee a status transition on merge. The API endpoint,
> required headers, IDs, and permissions must be validated in your own
> Zoho data centre before enabling it for real work.

------------------------------------------------------------------------

## 1. What the finished workflow will do

1.  Create a work item in Zoho Sprints, for example `LSL-I1`.
2.  Create a branch whose name begins with that work-item key, for
    example `LSL-I1-landing-page`.
3.  Commit and push code to that branch.
4.  Open a pull request from the feature branch into `main`.
5.  Review and merge the pull request.
6.  GitHub Actions runs only after the pull request is actually merged.
7.  The workflow extracts `LSL-I1` from the branch name, looks up the
    Zoho IDs for that item, refreshes a Zoho OAuth access token, and
    calls the Zoho Sprints API to set the item status to **Done**.
8.  Check the GitHub Actions run and the Zoho Sprints item to verify the
    result.

### What this does not do

-   It does not automatically create Zoho Sprints work items.
-   It does not merge pull requests for you.
-   It does not mark work Done when a PR is merely opened or closed
    without merging.
-   It does not prove that code passed tests. Add required GitHub
    checks/branch protection if tests must pass before merge.
-   It does not automatically map every possible Zoho custom status
    unless its status ID is configured.
-   It cannot be used until valid OAuth credentials, an API key, API
    domain, and the correct internal IDs are collected.

------------------------------------------------------------------------

## 2. Architecture

``` text
Zoho Sprints item LSL-I1
          |
          v
Create branch: LSL-I1-landing-page
          |
          v
Commit + push + open pull request
          |
          v
Review and merge PR into main
          |
          v
GitHub Actions: pull_request closed + merged == true
          |
          v
Extract LSL-I1 from branch name
          |
          v
Look up team/project/sprint/item/Done-status IDs
          |
          v
Refresh Zoho OAuth access token
          |
          v
POST item update to Zoho Sprints API
          |
          v
Verify status = Done in Zoho Sprints
```

------------------------------------------------------------------------

## 3. Before you start

You need:

-   Workspace Owner/Admin or appropriate permission to manage Zoho
    Sprints API access.
-   Permission to view/update the relevant project, sprint, and work
    item.
-   Admin/maintainer access to `arunkumarthangam22/Resume_Analyzer_HR`
    so you can add Actions secrets.
-   A work item that is in an **active sprint** if your account/API
    permission rules require it. Zoho's GitHub quick-command
    documentation says status updates are limited to active sprints and
    require an authorized role.
-   The official Zoho Sprints API collection:\
    <https://www.postman.com/zohosprints/zoho-sprints-s-public-workspace/documentation/rxoc5kc/zoho-sprints-api-collection>
-   Zoho Sprints API guide:\
    <https://help.zoho.com/portal/en/kb/zoho-sprints/api-guide>
-   Zoho Sprints GitHub integration guide:\
    <https://help.zoho.com/portal/en/kb/zoho-sprints/marketplace/others/articles/github-integration-zs>

**Data-centre note:** Your browser URL uses `sprints.zoho.in`, which
suggests the India data centre. Do not blindly use a `.com` API endpoint
or OAuth accounts URL. Confirm the API and Accounts domains for your
Zoho account in the official Zoho Sprints API collection/help and use
the matching India data-centre domains if confirmed. The workflow below
makes both domains configurable.

------------------------------------------------------------------------

## 4. Step A --- Confirm the native GitHub integration

This is separate from the custom automation. Keep it configured so
commits and pull requests remain visible in Zoho Sprints.

1.  Sign in to Zoho Sprints as the Workspace Owner.
2.  Open **Settings**.
3.  Under **Marketplace**, open **Others**.
4.  Open/configure **GitHub** and authorize the correct GitHub account.
5.  Map the GitHub repository to the workspace repository.
6.  Associate the relevant Zoho Sprints project with that repository.
7.  Open work item `LSL-I1` → **GitHub** tab.
8.  Confirm that commits and pull requests appear there.

Your screenshots already show commits and a merged pull request attached
to `LSL-I1`. That part appears to be working. The custom Actions
workflow handles the missing automatic status change.

------------------------------------------------------------------------

## 5. Step B --- Collect the required Zoho IDs

Do not use the visible item key (`LSL-I1`) in place of the internal
numeric/system ID. The branch key is used to identify the work item in
the workflow; the API request uses Zoho's internal IDs.

### B1. Workspace/Team ID

1.  Open Zoho Sprints.
2.  Click **Settings**.
3.  Find **Workspace Details**.
4.  Copy the **Workspace ID**.

### B2. Project System ID

1.  Open the project containing `LSL-I1`.
2.  Open the project details.
3.  Hover over the Project ID.
4.  Choose **Copy Project System ID**.

### B3. Work-item System ID

1.  Open `LSL-I1` --- Landing Page Structure.
2.  Hover over the item prefix/key.
3.  Choose **Copy Item System ID**.
4.  Save the result privately.

### B4. Sprint System ID

1.  Open the sprint containing the item (your screenshot shows **Sprint
    1**).
2.  Open the sprint details.
3.  Hover over the sprint ID.
4.  Choose **Copy Sprint System ID**.

### B5. Done status ID

The API expects a `statusid`, not merely the word `Done`.

1.  Open the official Zoho Sprints API collection linked above.
2.  Find the endpoint/request for fetching project item statuses or
    status details.
3.  Authenticate with the same Zoho account and API credentials you will
    use for the update.
4.  Retrieve the statuses for the correct project.
5.  Identify the status whose displayed name is exactly **Done** and
    copy its internal ID.
6.  Verify that this is the work-item status, not a release status or
    sprint status.

If you cannot find the status-list endpoint or cannot determine the ID,
stop here and consult the official API collection/Zoho Sprints support.
Do not guess a status ID.

### B6. Keep a private record

Record these values in a password manager or private setup note, not in
a public repository:

  -----------------------------------------------------------------------
  Field                               Meaning
  ----------------------------------- -----------------------------------
  `ZOHO_TEAM_ID`                      Workspace ID

  `ZOHO_ITEM_MAP_JSON`                Mapping from item key to project,
                                      sprint, item, and Done-status IDs

  `ZOHO_ACCOUNTS_URL`                 Accounts domain for your Zoho data
                                      centre

  `ZOHO_SPRINTS_API_BASE`             Sprints API base URL for your data
                                      centre

  `ZOHO_CLIENT_ID`                    OAuth client ID

  `ZOHO_CLIENT_SECRET`                OAuth client secret

  `ZOHO_REFRESH_TOKEN`                Long-lived OAuth refresh token

  `ZOHO_SPRINTS_API_KEY`              API key required by the Sprints API
                                      collection
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Step C --- Create Zoho OAuth credentials

Zoho Sprints APIs use OAuth 2.0. A refresh token lets the workflow
request a short-lived access token whenever a merge occurs.

### C1. Register a client

1.  Open the Zoho API Console for the correct data centre:\
    <https://api-console.zoho.in/> (India) or the equivalent console for
    your account's data centre.
2.  Register an application/client using the client type recommended in
    Zoho's OAuth documentation for a server-side integration.
3.  Configure a redirect URI if the chosen client type requires one.
4.  Save the **Client ID** and **Client Secret** securely.

If the console URL or client type differs for your account, follow
Zoho's current OAuth documentation rather than using a different data
centre.

### C2. Authorize the required API scopes

Use the minimum scopes required by the Zoho Sprints API requests you
need:

-   Read the relevant workspace/project/item/status data if needed to
    discover or verify IDs.
-   Update the work item/status.

The exact scope strings must be selected from the current Zoho Sprints
API documentation/consent screen. Do not copy scopes for another Zoho
product.

### C3. Generate a refresh token

Follow Zoho's current OAuth flow:

1.  Generate an authorization/grant code for the registered client and
    the required scopes.
2.  Exchange that code at the **matching data-centre** token endpoint
    for an access token and refresh token.
3.  Save the refresh token securely.
4.  Test that it can obtain a new access token.

For the India data centre, the Zoho Accounts domain is commonly
`https://accounts.zoho.in`; confirm this against your account and
current Zoho OAuth docs. The token endpoint generally has the form:

``` text
POST https://accounts.zoho.in/oauth/v2/token
Content-Type: application/x-www-form-urlencoded

refresh_token=YOUR_REFRESH_TOKEN
&client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
&grant_type=refresh_token
```

The workflow performs this refresh automatically. Never paste your
client secret, refresh token, access token, or API key into a chat,
commit, issue, or screenshot.

### C4. Obtain the Sprints API key

The official Zoho Sprints Postman collection uses both: -
`Authorization: Zoho-oauthtoken <access_token>` - `X-API-Key: <API key>`

Follow the API collection's current instructions to obtain the API key.
Do not confuse this API key with the OAuth client secret.

------------------------------------------------------------------------

## 7. Step D --- Add GitHub Actions secrets

Open this repository:

<https://github.com/arunkumarthangam22/Resume_Analyzer_HR>

Then:

1.  Click **Settings**.
2.  In the left sidebar, open **Secrets and variables → Actions**.
3.  Under **Repository secrets**, click **New repository secret**.
4.  Add each secret below.

  -----------------------------------------------------------------------
  Secret name                         Value
  ----------------------------------- -----------------------------------
  `ZOHO_ACCOUNTS_URL`                 Accounts base URL for your data
                                      centre,
                                      e.g. `https://accounts.zoho.in`
                                      only if confirmed

  `ZOHO_SPRINTS_API_BASE`             Sprints API base URL confirmed for
                                      your data centre,
                                      e.g. `https://sprintsapi.zoho.in`
                                      only if confirmed

  `ZOHO_CLIENT_ID`                    OAuth client ID

  `ZOHO_CLIENT_SECRET`                OAuth client secret

  `ZOHO_REFRESH_TOKEN`                OAuth refresh token

  `ZOHO_SPRINTS_API_KEY`              Zoho Sprints API key

  `ZOHO_TEAM_ID`                      Workspace ID

  `ZOHO_ITEM_MAP_JSON`                JSON map described below
  -----------------------------------------------------------------------

### Example for `ZOHO_ITEM_MAP_JSON`

Replace every placeholder with a real ID copied from your workspace.
Keep the JSON valid and on one line.

``` json
{
  "LSL-I1": {
    "projectId": "REPLACE_WITH_PROJECT_SYSTEM_ID",
    "sprintId": "REPLACE_WITH_SPRINT_SYSTEM_ID",
    "itemId": "REPLACE_WITH_ITEM_SYSTEM_ID",
    "doneStatusId": "REPLACE_WITH_DONE_STATUS_ID"
  }
}
```

This mapping supports multiple work items later. Add another entry for
each work-item key, using the correct project, sprint, item, and
Done-status IDs for that item.

**Do not paste real credentials into the JSON map.** The map contains
IDs only.

------------------------------------------------------------------------

## 8. Step E --- Create the GitHub Actions workflow

In VS Code, open the repository folder and create these folders/files if
they do not exist:

``` text
Resume_Analyzer_HR/
└── .github/
    └── workflows/
        └── zoho-sprints-on-merge.yml
```

Paste the following workflow into `zoho-sprints-on-merge.yml`.

``` yaml
name: Update Zoho Sprints after merge

on:
  pull_request:
    types: [closed]
    branches:
      - main

permissions:
  contents: read
  pull-requests: read

jobs:
  update-zoho-sprints:
    # Run only when GitHub confirms the PR was merged.
    if: github.event.pull_request.merged == true
    runs-on: ubuntu-latest

    steps:
      - name: Update matching Zoho Sprints work item
        env:
          PR_HEAD_REF: ${{ github.event.pull_request.head.ref }}
          ZOHO_ACCOUNTS_URL: ${{ secrets.ZOHO_ACCOUNTS_URL }}
          ZOHO_SPRINTS_API_BASE: ${{ secrets.ZOHO_SPRINTS_API_BASE }}
          ZOHO_CLIENT_ID: ${{ secrets.ZOHO_CLIENT_ID }}
          ZOHO_CLIENT_SECRET: ${{ secrets.ZOHO_CLIENT_SECRET }}
          ZOHO_REFRESH_TOKEN: ${{ secrets.ZOHO_REFRESH_TOKEN }}
          ZOHO_SPRINTS_API_KEY: ${{ secrets.ZOHO_SPRINTS_API_KEY }}
          ZOHO_TEAM_ID: ${{ secrets.ZOHO_TEAM_ID }}
          ZOHO_ITEM_MAP_JSON: ${{ secrets.ZOHO_ITEM_MAP_JSON }}
        run: |
          python - <<'PY'
          import json
          import os
          import re
          import sys
          import urllib.parse
          import urllib.request
          import urllib.error

          def required(name):
              value = os.environ.get(name, "").strip()
              if not value:
                  raise RuntimeError(f"Missing required GitHub secret/environment variable: {name}")
              return value

          # Only branches starting with a work-item key are eligible.
          # Example: LSL-I1-landing-page -> LSL-I1
          branch = required("PR_HEAD_REF")
          match = re.match(r"^([A-Za-z][A-Za-z0-9]*-[Ii]\d+)(?:-|$)", branch)
          if not match:
              print(f"Branch '{branch}' does not start with a supported work-item key; skipping.")
              sys.exit(0)

          item_key = match.group(1).upper()
          item_map = json.loads(required("ZOHO_ITEM_MAP_JSON"))
          entry = item_map.get(item_key)
          if not entry:
              print(f"No Zoho ID mapping found for {item_key}; refusing to guess an item.")
              sys.exit(1)

          accounts_url = required("ZOHO_ACCOUNTS_URL").rstrip("/")
          api_base = required("ZOHO_SPRINTS_API_BASE").rstrip("/")
          team_id = required("ZOHO_TEAM_ID")
          client_id = required("ZOHO_CLIENT_ID")
          client_secret = required("ZOHO_CLIENT_SECRET")
          refresh_token = required("ZOHO_REFRESH_TOKEN")
          api_key = required("ZOHO_SPRINTS_API_KEY")

          for field in ("projectId", "sprintId", "itemId", "doneStatusId"):
              if not str(entry.get(field, "")).strip():
                  raise RuntimeError(f"Mapping for {item_key} is missing {field}")

          def request(url, data=None, headers=None, method=None):
              req = urllib.request.Request(
                  url,
                  data=data,
                  headers=headers or {},
                  method=method
              )
              try:
                  with urllib.request.urlopen(req, timeout=30) as response:
                      body = response.read().decode("utf-8", errors="replace")
                      print(f"HTTP {response.status}")
                      return response.status, body
              except urllib.error.HTTPError as exc:
                  body = exc.read().decode("utf-8", errors="replace")
                  raise RuntimeError(f"HTTP {exc.code} from Zoho API: {body[:1500]}") from exc

          # 1) Refresh a short-lived access token.
          token_url = accounts_url + "/oauth/v2/token"
          token_data = urllib.parse.urlencode({
              "refresh_token": refresh_token,
              "client_id": client_id,
              "client_secret": client_secret,
              "grant_type": "refresh_token",
          }).encode("utf-8")

          _, token_body = request(
              token_url,
              data=token_data,
              headers={"Content-Type": "application/x-www-form-urlencoded"},
              method="POST",
          )
          token_json = json.loads(token_body)
          access_token = token_json.get("access_token")
          if not access_token:
              raise RuntimeError(
                  "Zoho did not return access_token. Check data-centre URL, "
                  "client credentials, refresh token, and scopes."
              )

          # 2) Update only the status of the mapped item.
          # Verify this endpoint and the data-centre base URL in the current
          # official Zoho Sprints API collection before production use.
          query = urllib.parse.urlencode({"statusid": str(entry["doneStatusId"])})
          item_url = (
              f"{api_base}/zsapi/team/{urllib.parse.quote(team_id, safe='')}"
              f"/projects/{urllib.parse.quote(str(entry['projectId']), safe='')}"
              f"/sprints/{urllib.parse.quote(str(entry['sprintId']), safe='')}"
              f"/item/{urllib.parse.quote(str(entry['itemId']), safe='')}/?{query}"
          )

          _, update_body = request(
              item_url,
              data=b"",
              headers={
                  "Authorization": f"Zoho-oauthtoken {access_token}",
                  "X-API-Key": api_key,
              },
              method="POST",
          )

          print(f"Zoho Sprints update response: {update_body[:1500]}")

          # Do not treat HTTP 200 alone as proof that the status changed.
          # Review the response body and verify the item in the Zoho UI.
          print(f"Update request sent for {item_key}. Verify status in Zoho Sprints.")
          PY
```

### Important endpoint check before first use

The official Postman collection shows an **Update item** request shaped
like:

``` text
POST /zsapi/team/{teamId}/projects/{projectId}/sprints/{sprintId}/item/{itemId}/?statusid={statusId}
```

It also documents the `Authorization: Zoho-oauthtoken ...` and
`X-API-Key` headers. However, because API requirements and data-centre
hostnames can vary, confirm the exact endpoint, required query
parameters, API key, and host in the current official collection before
relying on this workflow in production.

If Zoho's endpoint requires additional parameters, adapt the request to
the official API specification rather than guessing.

------------------------------------------------------------------------

## 9. Step F --- Commit and push the workflow

In VS Code:

1.  Save `.github/workflows/zoho-sprints-on-merge.yml`.
2.  Open the Source Control panel.
3.  Stage the workflow file.
4.  Commit with a message such as:

``` text
Add Zoho Sprints status automation after PR merge
```

5.  Push the branch to GitHub.
6.  Open a pull request into `main`.
7.  Review and merge it after verifying the file and secrets are
    correct.

For a first test, you can create a separate test branch/work item and
use that item's IDs in the map. Avoid testing against a real production
item until the API request has been validated.

------------------------------------------------------------------------

## 10. Step G --- Run an end-to-end test

Use a test work item with a known status and a known mapping.

1.  Create or choose a test work item in an active sprint.
2.  Add its correct IDs and `Done` status ID to `ZOHO_ITEM_MAP_JSON`.
3.  Create a branch with the item key at the beginning, for example
    `LSL-I1-automation-test`.
4.  Push a harmless test commit.
5.  Open a pull request into `main`.
6.  Confirm the work item remains unchanged while the PR is open.
7.  Merge the PR.
8.  In GitHub, open **Actions** → **Update Zoho Sprints after merge**.
9.  Open the run triggered by that merge.
10. Check each log line and the final Zoho API response.
11. Return to Zoho Sprints and refresh `LSL-I1`.
12. Confirm the status is **Done** and check the Status Timeline.

### Expected result

-   PR opened: no status change.
-   PR closed without merge: no status change.
-   PR merged into `main`: workflow runs.
-   Correct branch key + valid IDs + valid permissions/API request: Zoho
    Sprints status should change to Done.
-   Branch with no work-item key: workflow skips it.
-   Work-item key not in the map: workflow fails safely instead of
    updating an unknown item.

------------------------------------------------------------------------

## 11. Troubleshooting

  --------------------------------------------------------------------------
  Symptom                 Likely cause               What to check
  ----------------------- -------------------------- -----------------------
  Workflow never starts   Workflow file not on       Ensure file is in
                          default branch, wrong      `.github/workflows/`,
                          target branch, or Actions  pushed to GitHub, and
                          disabled                   PR targets `main`

  Workflow runs but skips Branch doesn't start with  Use
                          a supported item key       `LSL-I1-description` or
                                                     update the regex to
                                                     your team's branch
                                                     naming standard

  "Missing required       Secret name mismatch or    Compare names exactly
  secret"                 secret not configured      in repository Actions
                                                     secrets

  No item mapping found   `ZOHO_ITEM_MAP_JSON` is    Validate JSON and
                          invalid or key doesn't     ensure the map key is
                          match branch key           `LSL-I1`

  OAuth returns           Wrong client ID/secret or  Check credentials and
  `invalid_client`        wrong Zoho data centre     Accounts URL match the
                                                     same data centre

  OAuth returns           A one-time authorization   Generate a proper
  `invalid_code` or token code was used instead of a refresh token and save
  error                   refresh token, or refresh  it as
                          token is invalid/revoked   `ZOHO_REFRESH_TOKEN`

  API returns 401/403     Token, API key, scopes, or Confirm both required
                          user permissions are       headers, scopes, API
                          incorrect                  key, and project access

  API returns 404         Wrong API base URL or      Re-copy system IDs and
                          wrong                      confirm the data-centre
                          team/project/sprint/item   endpoint
                          ID                         

  API returns an error    Wrong `Done` status ID,    Fetch the project's
  about status            wrong status type, or      item statuses and
                          invalid transition         select the exact
                                                     work-item Done ID

  HTTP 200 but status is  API response may contain   Inspect the full JSON
  unchanged               an application-level error response, then GET item
                          or the request may not     details and verify the
                          have applied               status

  Status changes only for Different items use        Add a correct map entry
  some items              different projects,        for each work item
                          sprints, or status IDs     

  Status update denied    Item is outside an active  Check the active sprint
                          sprint or the authorized   and Zoho Sprints
                          user lacks permissions     role/permissions
  --------------------------------------------------------------------------

**Security:** Do not print access tokens, refresh tokens, client
secrets, or API keys in workflow logs. If any credential is accidentally
committed or exposed, revoke/rotate it immediately.

------------------------------------------------------------------------

## 12. How to support every work item in the future

The supplied workflow supports multiple work items through
`ZOHO_ITEM_MAP_JSON`.

For each new Zoho Sprints work item:

1.  Create the item in Zoho Sprints.
2.  Copy its item key, system ID, project ID, sprint ID, and the
    relevant Done status ID.
3.  Add an entry for that key in `ZOHO_ITEM_MAP_JSON`.
4.  Create a branch starting with that key, such as `ABC-I42-fix-login`.
5.  Merge the PR into `main`.
6.  The workflow finds the matching map entry and updates only that
    item.

For a larger team, move the ID mapping into a reviewed JSON file in the
repository or build a lookup step that queries Zoho Sprints by item key.
If you store the map in the repository, it must contain IDs only---never
secrets.

------------------------------------------------------------------------

## 13. Optional improvements

After the basic update works, consider:

-   Requiring GitHub Actions tests to pass before a PR can merge.
-   Updating the item to **In progress** when a branch/PR is created, if
    your team wants that behavior.
-   Updating the item to **In review** when a PR opens and **Done** only
    when it merges.
-   Posting a link to the merged PR as a Zoho Sprints item comment, if
    the API and scopes support it.
-   Adding an API read-back step to verify the status after updating.
-   Using a dedicated Zoho integration account with the minimum
    permissions required.
-   Setting up a failure notification so an expired/revoked token does
    not silently leave work items in the wrong state.

Do not add automatic transitions until the basic merge-to-Done update is
working and verified.

------------------------------------------------------------------------

## 14. Official references

1.  **Zoho Sprints API guide**\
    <https://help.zoho.com/portal/en/kb/zoho-sprints/api-guide>

2.  **Zoho Sprints --- Get entity IDs for API requests**\
    <https://help.zoho.com/portal/en/kb/zoho-sprints/api-guide/articles/get-entity-ids>

3.  **Zoho Sprints --- GitHub integration and quick commands**\
    <https://help.zoho.com/portal/en/kb/zoho-sprints/marketplace/others/articles/github-integration-zs>

4.  **Zoho Sprints official Postman API collection**\
    <https://www.postman.com/zohosprints/zoho-sprints-s-public-workspace/documentation/rxoc5kc/zoho-sprints-api-collection>

5.  **Zoho API Console**\
    <https://api-console.zoho.in/>

6.  **GitHub Actions documentation**\
    <https://docs.github.com/actions>

------------------------------------------------------------------------

## 15. Final checklist

-   [ ] Native Zoho Sprints GitHub integration is connected and
    repository/project mapping works.
-   [ ] Correct workspace/team ID copied.
-   [ ] Correct project system ID copied.
-   [ ] Correct sprint system ID copied.
-   [ ] Correct work-item system ID copied.
-   [ ] Exact work-item **Done** status ID identified.
-   [ ] OAuth client and refresh token generated for the correct Zoho
    data centre.
-   [ ] Zoho Sprints API key obtained.
-   [ ] GitHub Actions secrets added without exposing credentials.
-   [ ] `ZOHO_ITEM_MAP_JSON` is valid JSON with the correct IDs.
-   [ ] API base URL and endpoint verified against the official API
    collection.
-   [ ] Workflow file committed and pushed to GitHub.
-   [ ] A test PR was merged.
-   [ ] GitHub Actions run succeeded.
-   [ ] Zoho Sprints item changed to **Done** and was verified in the
    UI.

**Completion criterion:** The setup is complete only after a merged test
PR produces a successful API response and the corresponding Zoho Sprints
item visibly changes to **Done**.
