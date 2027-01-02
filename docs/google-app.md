# Create the Google app

Jobany needs a Google app to make folders and documents in Google Drive. It takes about 10 minutes and needs no card or
billing account: ignore "Start free trial".

If Jobany's owner gave you a Google client ID and secret, go straight to [Give Jobany access](#give-jobany-access).

1. **Project.** Open [Create project](https://console.cloud.google.com/projectcreate), name it `Jobany`, press **Create**.
   Check on every page below that this project is selected at the top.
2. **Drive.** Open [Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com), press **Enable**.
3. **App.** Open [Google Auth Platform](https://console.cloud.google.com/auth/overview), press **Get started**.
   Name `Jobany`, your email as support email (people see it when they sign in), audience **External**, your contact email.
4. **Access.** Open [Data Access](https://console.cloud.google.com/auth/scopes), press **Add or remove scopes** and choose only
   `https://www.googleapis.com/auth/drive.file`. Press **Update**, then **Save**. It belongs under "non-sensitive"; the other
   two lists stay empty.
5. **Branding.** Open [Branding](https://console.cloud.google.com/auth/branding). Google doesn't say so, but without these
   there may be no **Publish** button:
   - Authorized domains: `github.com` (add this first)
   - Application home page: `https://github.com/samartemberlin/jobany`
   - Privacy policy: `https://github.com/samartemberlin/jobany/blob/main/docs/privacy.md`
   - Developer contact: your email; press Enter so it becomes a chip
   - Leave the logo and the terms of service empty. A logo starts a review by Google.

   Press **Save**.
6. **Publish.** Open [Audience](https://console.cloud.google.com/auth/audience), press **Publish app** and confirm. The status
   must be **In production**: in "Testing", every sign-in stops working after 7 days.
7. **Client.** Open [Clients](https://console.cloud.google.com/auth/clients), press **Create client**, type **Desktop app**,
   name `Jobany connect`. Copy the ID and the secret now; Google may show the secret only once.
8. **Keep both** in a password manager until the next step. Never paste them into a chat or a file in the repository.

## Give Jobany access

1. In a folder with Jobany's code, run `node tools/connect.ts google --repo <owner>/<this repository>`. It reads
   `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` from the environment, opens a Google page, and stores everything as secrets
   of your repository.
2. Choose the Google account used **for the job search**, not your private one and not the one that owns the app.
3. Press **Allow**. Jobany can then make files in this Drive and open only those; it can't see anything else there.
4. Note the account in [inventory.md](inventory.md).

If Google asks for verification or shows a warning, stop and ask whoever owns the Google app.

## Keep the access

- Don't remove Jobany under [Google Account → Connections](https://myaccount.google.com/connections), and don't delete the
  Google project or its client. Each of these ends the access at once.
- Deleting files in Drive doesn't end it. But don't delete the folder `Job search`: cards link to the documents in it.
- It also ends after 6 months without a run.
- To renew it, run the same command again and press **Allow**.
