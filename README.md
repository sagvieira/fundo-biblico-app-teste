# Fundo Bíblico — installed app (PWA shell)

This folder is a tiny website that makes Fundo Bíblico look like an installed
app on phones: its own icon and name on the home screen, full screen without
the browser's address bar, and no Google banner. It holds **no data and no
app code**: the page only shows the live web app (`…/exec`) in a full-screen
frame. Everything (sign-in, permissions, data) still runs in Apps Script.

| File | What it is |
|---|---|
| `index.html` | The page. **`APP_URL`** is the live web app address. |
| `manifest.webmanifest` | Name, colours and icons for "Install app" / "Add to Home Screen". |
| `sw.js` | Keeps these files on the phone so the app opens offline and says "Sem internet". |
| `icons/` | The logo (`icon.svg`) and the PNG sizes phones need. |
| `.nojekyll` | Tells GitHub Pages to publish the files as they are. |

## Publish it (once, about 15 minutes)

1. **Set the address.** In Apps Script (live): **Deploy → Manage deployments**, copy the **Web app URL** (ends in `/exec`). In `index.html`, replace `COLE_AQUI_O_LINK_DO_APP/exec` with it.
2. **Create a public repository** on GitHub, for example `fundo-biblico-app`. Public is needed for free GitHub Pages; it only contains this folder.
3. **Upload** the contents of this folder (not the folder itself) to the repository: `index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, `README.md` and `icons/`. On github.com: **Add file → Upload files**, or with git.
4. **Turn on Pages:** repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**. After a minute the address appears, e.g. `https://<your-user>.github.io/fundo-biblico-app/`.
5. **Try it on a phone** (the checklist in `tests/CHECKLIST.md`, "Installed app").
6. **Send the new address** to everyone (or point the short link at it). Each person installs it once:
   - **Android (Chrome):** "Instalar app" appears by itself, or **⋮ → Instalar app / Adicionar à tela inicial**.
   - **iPhone (Safari):** **Compartilhar → Adicionar à Tela de Início**.

People sign in once in the installed app (it keeps its own sign-in, apart from the browser's).

## When something changes

- **A new app version** (New version in Manage deployments): nothing to do here, the address stays the same.
- **The app gets a new address** (a New deployment): change `APP_URL` in `index.html` and upload it again.
- **These files change:** raise `VERSION` in `sw.js` so phones take the new copy.
