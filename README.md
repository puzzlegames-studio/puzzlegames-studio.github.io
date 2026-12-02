# puzzlegames-studio.github.io

The public website of Puzzlegames Studio, served by GitHub Pages at
<https://puzzlegames-studio.github.io>. Plain HTML and CSS, no build step.

| File               | What it is                                                                 |
| ------------------ | -------------------------------------------------------------------------- |
| `index.html`       | Home: the studio and its three games                                       |
| `privacy.html`     | Privacy policy — the URL to paste into each app's Play Console listing     |
| `terms.html`       | Terms of service — the Terms of Service URL for each app's Play listing   |
| `styles.css`       | The games' Fog palette and Figtree type, light and dark                    |
| `assets/`          | App icons (exported from the puzzle-games repo, `docs/brand/out/`)         |
| `.nojekyll`        | Serve every file exactly as it is (no Jekyll processing)                   |

## Still to add

- **`app-ads.txt`** (when the apps show ads): a file at the site root with the line AdMob gives
  you, e.g. `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`. Also put this site's URL
  as the website in each app's Play Console store listing, so AdMob can find it.
- **Search Console verification** (to prove ownership in the Play Console): add the
  `google….html` file Search Console gives you to the site root, push, then press Verify.

## Updating

Edit, commit, push to `main`; GitHub Pages republishes in about a minute. Keep `privacy.html` in
step with `docs/store/privacy-policy.md` in the puzzle-games repo.
