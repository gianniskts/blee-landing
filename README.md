# blee landing

Marketing site, legal pages, help and invite links for [blee](https://bleeapp.com) — meet the world, make real ones.

Static site, no build step. Every page is plain HTML with its styles in a `<style>` block; the landing and invite pages add a small inline script. Manrope is served from `assets/`, so no page loads anything from another site.

| Page | File | URL |
|---|---|---|
| Landing | `index.html` | `/` |
| Privacy Policy | `privacy.html` | `/privacy` |
| Terms of Service | `terms.html` | `/terms` |
| Community Guidelines | `guidelines.html` | `/guidelines` |
| The same three in Greek, Spanish and French, which those countries want. A change in one language goes in the others too | `privacy.html`, `terms.html`, `guidelines.html` in `el/`, `es/` and `fr/` | `/el/privacy`, `/es/terms`, `/fr/guidelines` and so on |
| Consumer Health Data Privacy Policy, for Washington State | `health-data.html` | `/health-data` |
| Help & contact (the App Store Support URL) | `help.html` | `/help` |
| The same in Spanish and French | `es/help.html`, `fr/help.html` | `/es/help`, `/fr/help` |
| Invite link, for people without the app | `invite.html` | `/i/{code}` |
| Universal links: which paths open the app | `.well-known/apple-app-site-association` | |

Link previews use `assets/share-card.jpg` (landing) and `assets/invite-card.jpg` (invites), 1200×630.

## App screens

The phones on the landing page show the app itself: `assets/home.webp`, `card.webp` and `chat.webp` are screenshots from an iPhone 17 Pro simulator in demo mode, so the people in them are made up. None of them shows how many people are online: every number on the site has to be real.

`index.html` draws a live globe over the one in `home.webp`. Its faces come from `assets/faces.webp`, 28 in a row, 96 px each, in the order of `PEOPLE` in the script. After retaking `home.webp`, check that the live globe still sits exactly over the old one (`.globe` in the styles, `WIDTH` to `R` in the script).

## Hosting

Firebase Hosting, in the app's Firebase project (`blee-7a7bf`), configured in `firebase.json`:

- `/i/{code}` is served by `invite.html`, with a 200, so link previews show the card.
- The universal-links file goes out as `application/json`, and Firebase's own generated one is off.
- Clean URLs: `/privacy` serves `privacy.html`, and `privacy.html` redirects to `/privacy`.

Preview locally with the config applied:

```bash
firebase emulators:start --only hosting
```

Deploy:

```bash
firebase deploy --only hosting
```

The deploy refuses to run while `APP_APPLE_ID` is still in `index.html` or `invite.html`. Replace it with the app's numeric Apple ID (App Store Connect → App Information):

```bash
sed -i '' 's/APP_APPLE_ID/1234567890/g' index.html invite.html
```

## One-time setup

1. Firebase console → Hosting → Add custom domain: `bleeapp.com`, then `www.bleeapp.com` set to redirect to it. Add the DNS records Firebase shows at the registrar.
2. After the first deploy, check that https://bleeapp.com/.well-known/apple-app-site-association returns the JSON, then turn off GitHub Pages for this repository so the old copy stops serving.
