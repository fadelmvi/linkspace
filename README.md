# Fadel's personal profile

A static, single-column page with a dark look inspired by Dott.bio profiles. It needs no framework or build step: open `index.html` in a browser to view it.

Live at https://fadelmvi.github.io/linkspace/ (GitHub Pages, deployed from `main`).

## Customizing

- Change the name and short tagline in `<header class="cover">` in `index.html`.
- Replace the LinkedIn, GitHub, Instagram, and portfolio links with the ones you want to show.
- The page is split into two screens (`<section class="page">`) that snap one page at a time when you scroll. Projects live on the second screen as compact `.project-card` rows, grouped into panels (Chrome extensions, GitHub) that you switch with the tabs or by swiping sideways. To add a group, add a `.project-tab` button and a matching `.projects` panel. Project icons are stored in the `projects/` folder.
- The cover photo was prepared from `IMG_1990.HEIC` as `cover-photo.jpg`, resized for the web with location metadata removed. To replace it, save another photo in the same folder and change `src="cover-photo.jpg"` in `index.html`.
- Background, card, and text colors can be adjusted in the `:root` block at the top of the CSS.
