# Lucky Farrier

One-page website, in plain HTML and CSS. There is nothing to install or build.

- `index.html` holds all the words. `styles.css` holds the look.
- To preview, open `index.html` in a browser.
- Once GitHub Pages is on, every push to `main` updates the live site, usually within a few minutes.

## Placeholders

Anything inside `<mark>` tags in `index.html` is made-up sample content and shows a yellow line on the page. Replace the text and remove the tags.

- **Phone:** the sample number is also in the `tel:` and `sms:` links. Search for `9895550142` and `(989) 555-0142` and change every one.
- **Counties:** the list and the shaded map are separate. If the counties change, the map shapes need redrawing too.
- **Photos:** every picture in `photos/` is a sample by another photographer, used under CC BY 2.0 and credited in the page footer. Replace them all, then delete the credits.

This repository is public, so commit only what is meant for the public site.

## Before launch

1. Replace every `<mark>` placeholder and sample photo, and check the services and wording.
2. Delete the draft notice near the top of `index.html`.
3. Delete the `noindex` line in `index.html`, which keeps the draft out of search results.

If the site moves to its own domain, update the two `og:` addresses in `index.html`. They control the preview shown when the link is shared, along with `share.png`.

County shapes come from [us-atlas](https://github.com/topojson/us-atlas), built from US Census Bureau data.

The Archivo typeface is used under the SIL Open Font License (`fonts/OFL.txt`).
