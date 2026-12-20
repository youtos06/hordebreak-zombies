# Website files for Hordebreak

Static files to publish on your GitHub Pages site (or any static host).

```
site/
  app-ads.txt              must end up at the ROOT of your website
  .nojekyll                tells GitHub Pages to serve files as they are
  hordebreak/
    index.html             small app page (icon, screenshot, Play link, privacy link)
    privacy.html           the privacy policy (Play Console and the in-game Settings link to it)
    icon.png, screenshot.jpg
```

## 1. Fill in the blanks

The name (EL Housni), contact email and effective date are filled in. Only `app-ads.txt` still needs
your AdMob publisher ID in place of `pub-0000000000000000`. When the policy changes, update its date.

## 2. Publish on your existing GitHub Pages site

Your site already hosts another app, so **merge, don't replace**:

1. In the repository that serves your site, copy in the `hordebreak/` folder as it is.
2. `app-ads.txt`:
   - if the repository is `<your-username>.github.io` (a user site), copy it to the repository root.
     If a file with that name already exists, add the `google.com, ...` line to it instead of overwriting.
   - if your site is a project site (`<your-username>.github.io/<repo>`), app-ads.txt cannot work from there,
     because it must sit at the domain root. Create a repository named `<your-username>.github.io`
     and put app-ads.txt in it (that repository can stay otherwise empty).
3. Copy `.nojekyll` only if the repository does not use Jekyll on purpose.
4. Commit and push. Within a few minutes:
   - `https://<your-username>.github.io/hordebreak/` shows the app page
   - `https://<your-username>.github.io/hordebreak/privacy.html` shows the policy
   - `https://<your-username>.github.io/app-ads.txt` shows the line
   (with a project site, the first two have `/<repo>` before `/hordebreak/`).
5. Open each link in a private browser window to check that it loads without a login.

## 3. Use the links

- Play Console, **App content → Privacy policy**: the privacy.html URL.
- Play Console, **Store settings → Store listing contact details → Website**: `https://<your-username>.github.io`
  (the domain root, so AdMob finds app-ads.txt). AdMob checks it within about a day of the app going live,
  under **Apps → app-ads.txt**.
- `.env.admob`: `VITE_PRIVACY_URL=<the privacy.html URL>`, then rebuild the app. Settings → General then
  shows a *Privacy policy* button.
- In `hordebreak/index.html`, the Play button already points to
  `https://play.google.com/store/apps/details?id=com.hordebreak.game`; it works once the app is public.

Whenever the policy changes, update the date at the top and push again. Play keeps using the same URL.
