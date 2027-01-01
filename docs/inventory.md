# Inventory

What this repository depends on and which account owns it. Fill it in during setup and update it with every change.

**Never write passwords, keys, tokens or recovery codes here.** Secrets are listed by name only. Keep this repository private:
this page has account names.

## Accounts

| For | Login (email or user name) | Who has access | Notes |
|---|---|---|---|
| GitHub, owner of this repository | | | |
| GitHub, others invited | | | |
| Claude | | | plan: |
| Trello, the user | | | |
| Trello, account behind the token | | | leave empty if it is the same |
| Google, job search (Drive) | | | |
| Google, owner of the Google app | | | |

## Where things are

| Thing | Name or link | Id |
|---|---|---|
| Trello workspace | | in `config/settings.yml` |
| Trello board | | in `config/settings.yml` |
| Trello app the API key belongs to | | |
| Drive folder `Job search` | | in `config/settings.yml` |
| Google Cloud project | | |
| Google app, status (must be "In production") | | |
| Google client | | |
| Claude projects | | |

## Secrets and variables

In **Settings → Secrets and variables → Actions**. `connect` renews the tokens.

| Name | Made on | Made with (account) | Ends |
|---|---|---|---|
| `TRELLO_KEY` | | | never |
| `TRELLO_TOKEN` | | | when revoked |
| `CLAUDE_CODE_OAUTH_TOKEN` | | | after one year |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | | | when deleted |
| `GOOGLE_REFRESH_TOKEN` | | | when revoked, or 6 months unused |
| `RUNNER` (variable) | | | empty means GitHub's machines |

## Own runner

Leave empty when GitHub's machines are used.

| Thing | Value |
|---|---|
| Runner name and labels | |
| Cloud project, zone, machine name and type | |
| Account that owns it | |
| How to sign in to the machine | |
| Other repositories' runners on the same machine, and when they start | |
| Set up on, with | |

## Changes

| Date | What |
|---|---|
| | |
