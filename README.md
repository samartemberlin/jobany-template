# Your private Jobany repo

Starting files for your job search with [Jobany](https://github.com/samartemberlin/jobany). Jobany is still being built: its
`connect` command, the Claude plugin and the workflows arrive one after the other.

1. Press **Use this template**, create a **private** repository and name it `jobany-private-<yourname>`.
2. Get Jobany's code and run `node tools/connect.ts --repo <owner>/jobany-private-<yourname>`. It opens each "Allow" page in
   turn and stores the tokens as secrets of your repository. What to prepare is in Jobany's `docs/connect.md`. Most people
   get the Google app from Jobany's owner; to make your own, see [docs/google-app.md](docs/google-app.md).
3. In Claude: install the Jobany plugin, install the Claude GitHub App on this repository, and connect Trello (job-search
   workspace), Google Drive and Google Docs (job-search account).
4. Create a Claude project with this repository and write **"Set me up"**. Claude asks what you are looking for, fills in
   `config/`, and notes the accounts in [docs/inventory.md](docs/inventory.md).
