# Inventory

Which accounts, apps and machines this repository depends on, and who owns them. Only what can't be looked up elsewhere.

**Never write a password, key, token or recovery code here.** Keep this repository private: this page has account names.

Looked up elsewhere: board and folder ids in `config/settings.yml`, dates of secrets with `gh secret list`, older versions of
this page in git.

## Accounts

| For | Login (email or user name) | Who else has access |
|---|---|---|
| GitHub, owner of this repository | | |
| Claude | | |
| Trello, the user | | |
| Trello, behind the token, if it is another account | | |
| Google, job search (Drive) | | |

## Apps

If Jobany's owner shares an app, write "Jobany's owner", without an address.

| App | Name | Owner |
|---|---|---|
| Trello app (API key) | | |
| Google Cloud project, name and id | | |
| Google app and client; status must be "In production" | | |

## Secrets and variables

Made and renewed by `connect`.

| Name | Belongs to | Ends |
|---|---|---|
| `TRELLO_KEY` | Trello app | when deleted |
| `TRELLO_TOKEN` | Trello account | when revoked |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude account | after one year |
| `CLAUDE_TOKEN_DATE` (variable) | day the Claude token was made | |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google app | when deleted |
| `GOOGLE_REFRESH_TOKEN` | Google job-search account | when revoked, or 6 months unused |
| `RUNNER` (variable) | own runner; empty means GitHub's machines | |

## Own runner

Leave empty when GitHub's machines are used.

| Thing | Value |
|---|---|
| Runner name and label | |
| Cloud project, zone and machine name | |
| Account that owns it | |
| How to sign in to the machine | |
| Other repositories using it, and when they start | |
