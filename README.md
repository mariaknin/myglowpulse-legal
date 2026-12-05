# MyGlowPulse — legal pages

Static pages served by GitHub Pages at https://myglowpulse.ai/ (custom domain set by `CNAME`;
the old https://mariaknin.github.io/myglowpulse-legal/ URLs redirect there).

- `index.html` — minimal root page linking the pages below
- `privacy/` — politique de confidentialité (fr), `privacy/en/` — privacy policy (en)
- `support/` — page support (fr + en)

Referenced from the app in `lib/privacy.ts` (`PAGES_BASE_URL`) and from the App Store Connect
"Privacy Policy URL" / "Support URL" fields. Keep this repo public: GitHub Pages on a private
repo needs a paid plan.

DNS (GoDaddy): apex `A` → 185.199.108.153 / .109.153 / .110.153 / .111.153, `www` CNAME → `mariaknin.github.io`.
Never add a `CNAME` for another domain here: it would move the whole site.
