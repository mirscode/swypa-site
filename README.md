# Swypa website

Plain HTML and CSS. No build step and nothing to install.

To see it, open `index.html` in a browser. To try it on a phone on the same Wi-Fi, run
`python3 -m http.server 8000` in this folder and open `http://<your Mac's name>.local:8000`.

## Where it goes

`CNAME` points GitHub Pages at swypa.tinygainslabs.com. Pushing to `main` replaces the live site.

## When the new version ships

An older Swypa is already on the App Store (ID 6758121430), so `index.html` says "A new Swypa is
coming soon". The QR code and download button are in a comment right below that line. Swap them in,
and replace `assets/qr-placeholder.svg`, which does not scan, with a QR code for
`https://apps.apple.com/app/id6758121430`.

When the privacy policy or terms change, update the date at the top of the page.

Still to add: a link preview picture (`og:image`), which needs a full web address.
In the app, `Swipa/App/AppLinks.swift` needs the same support email and the privacy page's address
(`https://swypa.tinygainslabs.com/privacy`).

## Notes

- The header and footer are copied into each page. Change one, change them all.
- The app picture is redrawn from the app with sample photos. A looping screen recording can replace
  it later: swap the `.phone` image in `index.html` for a `<video autoplay muted loop playsinline>`.
- Baloo 2 is hosted here, not on Google Fonts, so visiting the site sends nothing to Google. Its
  license is in `assets/fonts`.
