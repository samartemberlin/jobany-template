# Your private Jobany repo

Starting files for your job search with [Jobany](https://github.com/samartemberlin/jobany).

1. Press **Use this template**, create a **private** repository and name it `jobany-private-yourname`.
2. Check out Jobany and run `node tools/connect.ts --repo owner/yourname`. It opens each "Allow"
   page in turn, stores the tokens as repository secrets and never prints them. The Google app is
   described in [docs/google-app.md](docs/google-app.md).
3. In Claude: install the Jobany plugin; install the Claude GitHub App on this repo; connect
   Trello (job-search workspace) and Google Drive and Docs (job-search account).
4. Create a Claude project with this repo and write **"Set me up"**.
   Claude fills in `config/settings.yml` and records what was set up in
   [docs/inventory.md](docs/inventory.md). Keep that file up to date after every change.

The workflows arrive here as Jobany gets them.
