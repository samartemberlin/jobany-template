# Your private Jobany repo

Starting files for one person's job search with [Jobany](https://github.com/samartemberlin/jobany).

1. Press **Use this template**, create a **private** repository and name it `jobany-private-<name>`.
2. In **Settings → Secrets and variables → Actions**, add the secrets. Never paste them into a chat.

   | Secret | From |
   |---|---|
   | `TRELLO_KEY`, `TRELLO_TOKEN` | Trello |
   | `CLAUDE_CODE_OAUTH_TOKEN` | `claude setup-token` |
   | `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | your Google Cloud project |
   | `GOOGLE_REFRESH_TOKEN` | written by Jobany's `tools/google-login.ts` |

3. In Claude, open the project with this repository and write **"Set me up"**.

Still being built: the workflows arrive here as Jobany gets them.
