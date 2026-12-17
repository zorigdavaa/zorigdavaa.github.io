# zorigdavaa.github.io

Developer website for Zapwave Games (Unity mobile games), hosted on GitHub Pages.

| Page | URL | Use it for |
|---|---|---|
| Home | `/` | Store "Website" field |
| Privacy Policy | `/Privacy.html` | Google Play / App Store privacy policy URL |
| Terms of Use | `/terms.html` | EULA / terms link |
| Support | `/support.html` | App Store "Support URL" |
| Data deletion | `/support.html#delete-data` | Google Play "Delete account / data" URL |
| app-ads.txt | `/app-ads.txt` | Ad network verification |

## Adding a game
Edit the `#games` section in `index.html`: copy an `<article class="card">` block, put an image in `assets/games/`, and set the store links.

## Keeping the privacy policy accurate
`Privacy.html` lists the SDKs used across the games (Unity Ads, LevelPlay, AdMob, Firebase, Meta, GameAnalytics). Remove any you don't use and add any new ones, then update the effective date.
