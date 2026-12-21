# standright-site

Landing page and privacy policy for the StandRight Android app. Served via
GitHub Pages at https://standright.xyz/ (privacy policy at
/privacy-policy/). The previous URL, https://cipshadow.github.io/standright-site/, redirects there once the custom domain is set.

The homepage uses two app captures for the tilted and upright comparison
and four 540×960 WebP panels for the walkthrough. The matching Play assets
and copy are in the app repo under `docs/store/1.8.1/`. The Google Play
link includes a website install referrer. Fonts are served locally with
licences under `assets/fonts/`.

App source lives in a separate, private repository.

Every push to `main` triggers the "pages build and deployment" run under the
Actions tab. If the live site looks older than `main`, check that run first: on
2026-10-05 it was cancelled before it started, and the site kept serving the
previous build until the next push.
