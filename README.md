# ken-mro.github.io

GitHub Pages user site. It serves the files AdMob and the app stores look for at the
domain root:

- `app-ads.txt` — authorized ad sellers for ken_mro's apps (AdMob publisher ID).
- `robots.txt` — lets crawlers read `app-ads.txt` only, so nothing else on
  `ken-mro.github.io` (including project sites) gets indexed.

The developer website in Google Play Console and App Store Connect points to
https://ken-mro.github.io/.

## DailyTodo

- `dailytodo/` — support page (App Store support URL).
- `dailytodo/privacy/`, `dailytodo/terms/` — the in-app Privacy Policy and Terms of Use
  (English and Japanese), generated from the app repository's `Resources/Raw/legal/*.md`.
  Keep them in sync when those change.
