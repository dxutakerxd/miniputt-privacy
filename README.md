# MiniPutt Mobile — Privacy Policy

Public hosting of the MiniPutt Mobile privacy policy, served via GitHub
Pages. The URL produced by this repo is referenced from the Google Play
Console listing.

## Live URL

After this repo is pushed to GitHub and Pages is enabled, the policy
will be served at:

```
https://dxutakerxd.github.io/miniputt-privacy/
```

That URL goes into the Play Console under
**Policy and programs → App content → Privacy policy**.

## Hosting setup (one-time, ~3 minutes)

1. Create a **public** GitHub repository named `miniputt-privacy` under
   the `dxutakerxd` account. Do not initialise it with a README — this
   repo already has one.
2. Push this repo to it:
   ```
   git remote add origin https://github.com/dxutakerxd/miniputt-privacy.git
   git push -u origin main
   ```
3. In the new repo on GitHub, go to **Settings → Pages**.
4. Under **Source**, select **Deploy from a branch**. Set the branch to
   `main` and the folder to `/ (root)`. Click **Save**.
5. Wait ~30 seconds. Refresh the Pages settings page; it will show a
   green checkmark and the live URL.
6. Open the URL in a browser to confirm the policy renders correctly.

## Updating the policy

The canonical source of this policy lives in the main Neverputt repo
at `store/privacy-policy.html`. When that file changes:

1. Copy the updated content to `index.html` here.
2. Update the **Effective Date** at the top of the policy.
3. Commit and push. GitHub Pages republishes automatically within a
   minute.

## Contents

- `index.html` — the privacy policy itself (the only file Pages serves).
- `README.md` — this file (not served by Pages, just repo documentation).
- `.gitignore` — minimal, blocks editor scratch files.
