# Create the Google app

Jobany needs a Google app to make folders and documents in Google Drive. It takes about 10 minutes and needs no card or
billing account: ignore "Start free trial".

Skip this page if someone gave you a Google client ID and secret for Jobany.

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
8. **Store both** in your private repository under **Settings → Secrets and variables → Actions**, as `GOOGLE_CLIENT_ID` and
   `GOOGLE_CLIENT_SECRET`. Never paste them into a chat or a file in the repository.

Then sign in with the Google account used for the job search, by running Jobany's `connect google`. If Google asks for
verification or shows a warning, stop and ask the person who runs Jobany.
