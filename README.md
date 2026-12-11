# LuminalOS Online

This project provides one `index.html` frontend that can be hosted by Firebase Hosting (Google) and GitHub Pages. Both hosted copies use the same Supabase project, so access-code inventory, bans, and dashboard counts are shared. Anonymous visitor IDs are separate for each browser and host.

The page is a LuminalOS-style launcher preview based on the public site. It does not bundle the original site's games and apps. The GitHub Pages copy is live at https://duafkhan015-cell.github.io/luminalos-online/.

## Current deployment\n\nThe GitHub Pages site is connected to the existing Supabase project. Its public project URL and publishable key are included in index.html; private admin and hashing secrets remain in Supabase.\n\nThe master admin access code is shared privately with the owner and must not be committed into this repository.\n\n## Downloaded Chromebook mode

The root `index.html` automatically uses local mode when opened as a downloaded file (`file://`). It does not require Supabase or the external Supabase JavaScript library. To download it, open [index.html](https://github.com/duafkhan015-cell/luminalos-online/blob/main/index.html), choose **Download raw file**, and keep the filename as `index.html`.

Local mode stores the visitor, redeemed code, generated codes, roles, bans, and statistics in that browser profile on that device. It does not sync between Chromebooks or users. The local access and admin codes are in the public HTML source, so this mode is only a simple gate and must not be used for sensitive content. The embedded Lumimc site still needs internet access and must be allowed by the school network.

The downloadable mode uses these local codes:

- Visitor: `SCHOLGY-SCHOOL-ACCESS-7K4M9`
- Local admin: `SCHOLGY-OWNER-LOCAL-2Q8N6`

Online GitHub Pages mode continues to use the shared Supabase service. The advanced code expiry/usage and role features require applying `supabase/migrations/20261210000000_admin_code_limits.sql` and deploying `supabase/functions/luminal-api/index.ts`; those live backend steps have not been run.

## Reuse this project elsewhere

### 1. Create the shared backend

1. Create a Supabase project and enable **Anonymous sign-ins** under Authentication providers.
2. Open the Supabase SQL Editor and run `supabase/schema.sql` to create the tables and enable row-level security.
3. Install the Supabase CLI and link this folder to the project:

   ```text
   supabase login
   supabase link --project-ref YOUR_PROJECT_REF
   ```

4. Set two private Edge Function secrets in Supabase, not in `index.html` or GitHub:

   ```text
   ADMIN_ACCESS_CODE = a long private code you choose
   CODE_PEPPER = a separate random secret (at least 32 random characters)
   ```

   Set them in the Supabase Dashboard under Edge Function Secrets, or with `supabase secrets set ADMIN_ACCESS_CODE=YOUR_PRIVATE_ADMIN_CODE CODE_PEPPER=YOUR_RANDOM_SECRET --yes`.

5. Deploy the function with `supabase functions deploy luminal-api --yes`.
6. In `index.html`, replace `YOUR_SUPABASE_PROJECT_URL` and `YOUR_SUPABASE_PUBLISHABLE_KEY` with the project's public URL and publishable/anon key. Those two client settings are public; the service-role key and the two secrets must never be put in the page.

### 2. Put the Google-hosted copy online

Create a Firebase project, install the Firebase CLI, then from this folder run:

```text
firebase login
firebase use --add
firebase deploy --only hosting
```

This uses Firebase Hosting as the Google-hosted page. The backend stays in Supabase, so the two versions share the same codes and records.

### 3. Put the GitHub copy online

Create a GitHub repository and upload the contents of this folder. In the repository, open **Settings → Pages** and choose **GitHub Actions** as the publishing source. The included workflow publishes only `index.html` and redeploys it when `main` changes.

## Admin and access flow

- The first administrator enters `ADMIN_ACCESS_CODE` on the administrator sign-in screen.
- In the admin dashboard, use **Generate** to create one-time access codes. A new code is shown once; copy and share it with its intended user.
- Each code is redeemed once across both hosted copies. The user keeps access on that browser's anonymous account.
- Visitor IDs are shown in the unlocked page. The dashboard can ban or unban those IDs and shows shared visits, unlocks, code counts, bans, and recent activity.
- A visitor ID is specific to a browser and host. A code redeemed on GitHub Pages won't automatically unlock that same person's separate anonymous session on Firebase Hosting; for now, choose one host per user or create a separate code for their second host.

## Limits

The gate controls the app's interface; static website files remain publicly downloadable. Anonymous visitor IDs can be replaced by clearing browser storage or switching devices, so bans are not identity-proof. For durable bans, require users to sign in with a permanent account. Both services have usage quotas and may change their plans over time.

