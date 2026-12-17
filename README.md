# PayApp Marketing HQ — public legal site (GitHub Pages)

This folder is a self-contained static website: a homepage plus the Terms of Service and
Privacy Policy. It contains no application code, database, logs, credentials or customer data.

**Nothing here is live yet.** No public URL is claimed. You (the adult account owner) publish it.

## Before you publish

1. Review the legal text. The operator name is exactly `Marketing Automation App`
   (a public-facing name, not a confirmed legal entity). The postal address was
   omitted per owner instruction (2026-12-17). Governing law is the Arab Republic
   of Egypt (owner-approved 2026-12-17). The full list is in the
   project file `legal/LEGAL_OWNER_REVIEW.md`.
2. The contact email is set to `payappcontrol.support@gmail.com`; confirm it is monitored.
3. Keep the site in this folder only. Never upload the rest of the project.

## Exact publishing steps (manual)

You need your own GitHub account (free). Do not create it with someone else's identity.

### 1. Create the repository
1. Sign in at <https://github.com>.
2. Click **+ → New repository**.
3. Name: `payapp-marketing-legal` (any name works; note it, it becomes part of the URL).
4. Visibility: **Public** (required for free GitHub Pages).
5. Do **not** add a README, .gitignore or license (this folder already has what it needs).
6. Click **Create repository**.

### 2. Upload the site
1. On the empty repository page click **uploading an existing file** (or **Add file → Upload files**).
2. Open this folder (`release/tiktok_submission/github_pages_site`) in File Explorer.
3. Select **the contents** (`index.html`, `terms`, `privacy`, `assets`, `README.md`) and drag them into
   the GitHub upload area. Do **not** drag the `github_pages_site` folder itself; the repository root
   must contain `index.html` directly.
4. Commit message: `Add PayApp Marketing HQ legal site`.
5. Click **Commit changes**.

### 3. Enable GitHub Pages
1. Repository → **Settings** → **Pages** (left menu).
2. Under **Build and deployment** → **Source**: `Deploy from a branch`.
3. **Branch**: `main`, **Folder**: `/ (root)`. Click **Save**.
4. Wait 1–3 minutes (the Actions/Pages indicator shows the deployment).

### 4. Open and verify
The URL is:

```
https://<GITHUB-USERNAME>.github.io/<REPOSITORY-NAME>/
```

Example shape only: `https://octocat.github.io/payapp-marketing-legal/`. Replace with your real values.

Check:
- Homepage loads.
- **Terms of Service** and **Privacy Policy** links open from the header and footer.
- The pages look right on a phone (narrow window).
- No certificate warning (GitHub Pages provides HTTPS).

### 5. Optional custom domain (later)
Settings → Pages → **Custom domain** → enter your domain → **Save**, then create the DNS records
GitHub shows at your domain registrar. Wait for the certificate, then enable **Enforce HTTPS**.
Do not buy a domain or subscription without deciding it yourself.

### 6. After the final URL exists
Uncomment/update the canonical links (HTML comments at the top of each page) with the final URL, then
re-upload the changed files. Only then fill the URL into the TikTok form.

## TikTok URL-prefix verification

The TikTok Developer portal verifies URL ownership through **Manage URL properties** on the app page.
TikTok generates the exact signature file path and content **for your app**; never invent or guess them.

1. In the TikTok Developer portal, open your app → **URL properties** → add the URL prefix you will
   serve media or use for the website, e.g. `https://<GITHUB-USERNAME>.github.io/<REPOSITORY-NAME>/`.
   (A URL prefix is `https://` + host + path + `/`; the host must be a domain, not an IP.)
2. TikTok shows a verification method. If it shows a **signature file**, note the **exact path** and
   the exact file content it displays.
3. Put the file at that path **inside this deployment folder** (the site root = repository root). For
   example, if TikTok asks for `https://<user>.github.io/<repo>/tiktok-signature.txt`, create
   `github_pages_site/tiktok-signature.txt` with exactly the displayed content.
   Helper (from the project root):

   ```powershell
   python scripts/tiktok_submission/add_tiktok_signature_file.py --path "/tiktok-signature.txt" --content "<paste exactly what TikTok shows>"
   ```

4. Commit and push the file to GitHub (repeat step 2 upload or use git).
5. Wait for the Pages deployment, open the exact URL in a private browser window to confirm it returns
   the exact content, then click **Verify** in the portal.
6. If TikTok requests a path **outside** your repository prefix (for example at the root of
   `<user>.github.io`), a project site cannot serve it: either create the special user site repository
   `<user>.github.io`, or use a custom domain. Do not use a tunnel or proxy.

The signature string is a public verification token, not a secret, but paste only what TikTok shows.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| 404 at the URL | Pages not enabled, wrong branch, or `index.html` not at the repository root |
| Page loads but no styles | `assets/` folder not uploaded, or file renamed (GitHub paths are case-sensitive) |
| Terms/Privacy links 404 | Folders `terms/` and `privacy/` must keep their names and `index.html` |
| TikTok "url_ownership_unverified" | Signature file missing/mismatched path/content, or Pages had not deployed yet |
