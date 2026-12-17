# Zapwave Games — developer website

Website for **Zapwave Games**, the name under which an individual developer makes casual and hyper-casual mobile games with Unity for Android and iOS.

**Live site:** https://zorigdavaa.github.io/

Hosted for free on GitHub Pages. Any push to the `main` branch goes live in about a minute.

## Page URLs

Copy these into Google Play Console and App Store Connect.

| Page | Full URL | Where to use it |
|---|---|---|
| Home | https://zorigdavaa.github.io/ | Store listing "Website" field |
| Privacy Policy | https://zorigdavaa.github.io/Privacy.html | Google Play "Privacy policy" and App Store "Privacy Policy URL" (required for both) |
| Terms of Use | https://zorigdavaa.github.io/terms.html | EULA / terms link (optional) |
| Support | https://zorigdavaa.github.io/support.html | App Store "Support URL" (required) |
| Data deletion | https://zorigdavaa.github.io/support.html#delete-data | Data deletion info for players and the Google Play Data safety form |
| app-ads.txt | https://zorigdavaa.github.io/app-ads.txt | Ad network seller verification (see below) |

> `Privacy.html` starts with a capital **P**. GitHub Pages URLs are case-sensitive, so `privacy.html` will not work.

## Files

| File | What it is |
|---|---|
| `index.html` | Homepage: intro, Games section, About, contact |
| `Privacy.html` | Privacy policy for all games |
| `terms.html` | Terms of use |
| `support.html` | Support contact, FAQ, data deletion steps |
| `404.html` | Page shown for broken links |
| `app-ads.txt` | Authorized ad sellers list |
| `assets/style.css` | Shared styles for every page |
| `assets/logo.svg` | Logo and browser tab icon |
| `robots.txt`, `sitemap.xml` | Help search engines find the pages |
| `.nojekyll` | Tells GitHub Pages to serve files as-is |
| `zohoverify/` | Zoho domain verification file (don't delete) |

## Contact

Email: zorigoo.nexus@gmail.com. Players use this address for support, privacy questions and data deletion requests.

## Common tasks

### Add a released game
1. Put a screenshot or icon in `assets/games/` (e.g. `assets/games/my-game.png`).
2. In `index.html`, find the `#games` section. Replace the "First game in development" box with the card template in the HTML comment just below it.
3. Fill in the name, description, tags and store links.
4. Add the game's store URL to `sitemap.xml` if you like, then push.

### Update the privacy policy
`Privacy.html` lists every ad and analytics SDK across the games (section 4): AppLovin, AdMob, Meta, Mintegral, Unity Ads, InMobi, Liftoff, Tenjin, Firebase, GameAnalytics.
- Remove any SDK no game uses, and add new ones before you release a game that uses them.
- Change the "Last updated" date at the top.
- Make sure each game's Google Play **Data safety** form and App Store **App Privacy** answers match the policy.

### Update app-ads.txt
When you add an ad network, paste the lines it gives you into `app-ads.txt`. Each ad network shows these lines in its dashboard. Set this website URL as the "Developer website" in both stores, or ad networks can't find the file.

## Preview locally

```bash
python3 -m http.server 8765
```

Then open http://localhost:8765.

## Publish changes

```bash
git add -A && git commit -m "Update site" && git push
```
