# XreviaTech

The business website of XreviaTech, a small studio for web development, design and app development. It is a single-page static site written in plain HTML, CSS and JavaScript.

**Live site:** https://xreviatech.surge.sh/ · **GitHub Pages copy:** https://faresfadly1.github.io/xreviatech/

## Overview

The page has five sections:

| Section | Content |
|---|---|
| Home | Short introduction and call to action |
| Services | Web development, design and app development |
| About | How XreviaTech works |
| Contact | Location, email, phone and a contact form |
| Footer | Quick links and service links |

## Technology

- HTML5, CSS3 and JavaScript, without a framework or build step
- Google Fonts (Poppins) and Font Awesome 6.4.0, loaded from their CDNs
- GitHub Pages through GitHub Actions, and Surge

## Structure

```
index.html                     the whole page
css/styles.css                 layout, colours, animations, responsive rules
js/script.js                   menu, scrolling, animations, form validation
images/                        logo, favicon and illustrations
CNAME                          custom domain name for GitHub Pages
.github/workflows/static.yml   deployment to GitHub Pages
```

## Run locally

No installation is needed. Open `index.html` in a browser, or start a small local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deployment

**GitHub Pages:** every push to `main` runs `.github/workflows/static.yml`, which publishes the whole repository folder. Do not commit anything that should stay private.

**Surge:** the Surge copy is published by hand with `surge . xreviatech.surge.sh` by the account that owns the address. It does not update by itself after a push.

## Known limitations

- **The contact form does not send messages yet.** It checks the fields and shows a success message, but there is no backend behind it. Use the email address on the site instead.
- The domain in `CNAME` (`xreviatech.com`) did not resolve when it was checked in December 2026, so the links above are the working ones.
- `.github/workflows/pages.yml` is an empty file. The working deployment is `static.yml`.
- There are no automated tests.

## License

No license has been chosen for this repository. The XreviaTech name and logo belong to XreviaTech.
