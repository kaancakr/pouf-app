# Pouf website

The public site for Pouf, the app that turns an iPhone into a touchpad, keyboard, media remote and app launcher for a Mac. It introduces the app, serves the Mac helper download, and holds the privacy policy and support page the App Store asks for. It is served by GitHub Pages at <https://kaancakr.github.io/pouf-app/>.

Plain HTML and one stylesheet: no build step, no JavaScript, no cookies, and nothing loaded from other sites.

## Addresses

| Page | English | Turkish |
| --- | --- | --- |
| Home | `/pouf-app/` | `/pouf-app/tr/` |
| Download | `/pouf-app/download/` | `/pouf-app/tr/download/` |
| Privacy policy | `/pouf-app/privacy/` | `/pouf-app/tr/privacy/` |
| Support | `/pouf-app/support/` | `/pouf-app/tr/support/` |

The iPhone app links to the download page, the privacy policy and the support email, so these addresses must not change once the app ships. If a custom domain is added later (Settings > Pages > Custom domain), GitHub redirects the `github.io` addresses to it. Links between pages are relative and keep working; the absolute `canonical`, `hreflang` and `og:` URLs in each page's `<head>` need the new domain.

## Layout

- `index.html`, `download/`, `privacy/`, `support/`: English pages. `tr/` holds the Turkish twin of each, at the same path.
- `assets/site.css`: the whole stylesheet. Colours, spacing and radii match the iPhone app's `PoufTheme`.
- `assets/icons.svg`: line icons, used as `<use href="…/icons.svg#name">`.
- `assets/pouf-mark.svg`: the logo, cropped to its drawing. `favicon.svg` is the uncropped mark from `Design/pouf-mark.svg` in the app's repository.
- The iPhone on the home page is drawn in HTML and CSS after the app's Remote tab, at the iPhone 17's 402 × 874 pt. If that tab's layout changes, update `.screen` in both home pages and in `site.css`.

## Check it

```sh
python3 -m http.server 8123
```

Open <http://localhost:8123/>. Before publishing, run:

```sh
python3 scripts/check_site.py
```

It fails if a link or image points to a missing file or icon, if a page has no twin in the other language, or if a page lacks `lang`, a title, a canonical link or its `hreflang` links.

## Release a new helper version

Releases in this repository are immutable (Settings > General > Releases > Enable release immutability): once a release is published, its DMG can't be replaced or deleted and its tag can't be moved, and GitHub attaches a signed attestation to it. A wrong upload therefore needs a new version number, not a replaced file.

1. Build the DMG in the app's repository with `Scripts/make-helper-dmg.sh` (see its README, "Releasing the helper").
2. Create the release as a draft with the DMG attached, check it on GitHub, then publish it:

   ```sh
   gh release create helper-v1.2.0 path/to/Pouf-Helper-1.2.0.dmg --repo kaancakr/pouf-app --title "Pouf Helper 1.2.0" --draft
   gh release edit helper-v1.2.0 --repo kaancakr/pouf-app --draft=false
   gh release verify-asset helper-v1.2.0 path/to/Pouf-Helper-1.2.0.dmg --repo kaancakr/pouf-app
   ```

3. Copy the script's `dist/appcast-<version>.xml` over `appcast.xml` here, unchanged. This is the Sparkle feed installed helpers (1.1.0 and later) check, so it goes in only after the release in step 2 is published, never before.

   Before merging, check that the enclosure URL downloads the very file that was signed. The tag must match `helper-v<version>` exactly:

   ```sh
   curl -sfL -o /tmp/pouf-check.dmg "$(xmllint --xpath 'string(//enclosure/@url)' appcast.xml)"
   cmp /tmp/pouf-check.dmg path/to/Pouf-Helper-<version>.dmg
   ```

   **Never edit `appcast.xml` by hand.** It is signed, and the helpers reject a feed whose signature doesn't match, which would stop updates for everyone. To change it, make a new release with the script.
4. In `download/index.html` and `tr/download/index.html`, update the download link, the version, the size, and the file name in the first install step and in the command under "Checking the download". If the signing team ever changes, update the Team ID in the card and in that section too.
5. Merge the appcast and the download pages together.

The pages don't show a SHA-256: it would sit beside the file it describes, so anyone able to swap the file could change it too. The signature check and the release attestation are the checks that hold.

## Security

- The DMG and the app inside it are signed with Developer ID (Team ID `K768X7CB7V`) and notarized. That signature, checked by Gatekeeper, is what protects users from a tampered download; the download page shows how to check it.
- Every page sets a Content Security Policy in a `<meta>` tag (GitHub Pages can't send custom headers): no scripts, and styles and images only from this site. A page that needs anything else must widen that policy on purpose.

## Support email

`poufmachelper@gmail.com`, on the privacy and support pages in both languages. The iPhone app doesn't show the address itself: its Contact Support button opens the support page.

## App Store link

The home pages link to Pouf on the App Store at `https://apps.apple.com/app/id6837284409`, in the hero button and the second setup step, in both languages. The link has no country, so Apple opens the visitor's own storefront.
