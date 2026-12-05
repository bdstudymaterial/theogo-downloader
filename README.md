# 📚 TheoGo Book Downloader

A fast, modern, **single-file** web app to search, preview and download books from the [TheoGo](https://theogo.miraheze.org/wiki/Main_Page) library, a student-built collaborative theology knowledge base on MediaWiki (Miraheze).

The default MediaWiki file search is slow and hard to browse, so this project replaces it with a clean book-library interface. It is **open source** and built for everyone to improve. Pull requests are welcome.

> 🔗 **Live demo:** `https://bdstudymaterial.github.io/theogo-downloader/`
> 🌐 **More theology articles:** [theogo.miraheze.org](https://theogo.miraheze.org/wiki/Main_Page)

---

## ✨ Features

- 🔎 **Instant search** by title, author or keyword, with words matched in any order
- 📖 **In-app PDF preview** (PDF.js) with page jump, zoom, fit-to-width and keyboard shortcuts
- ⏯️ **Resume reading**: remembers the last page of each book
- ⬇️ **One-click download** with a progress indicator and clean file names
- 🛡️ **Anti-spam limit**: 5 downloads per hour (previews are unlimited)
- ❤️ **Favourites** and a **Downloaded** history tab
- 🎨 Generated **book covers** (SVG/CSS), author detection from file names, grid and list views
- 🔀 Sort by newest, oldest, title, author or size, plus a *Surprise me* random book
- 📱 Responsive layout, light theme
- 🧩 **No build step and no dependencies.** It is one `index.html`

---

## 🚀 Quick start

### Use it online
Open the live demo link above.

### Run it locally
```bash
git clone https://github.com/bdstudymaterial/theogo-downloader.git
cd theogo-downloader
# just open index.html in your browser, or serve it:
npx serve .
```

### Host your own copy (free)
1. Fork this repo.
2. Go to **Settings → Pages → Deploy from branch → `main` / root**.
3. Your site is live at `https://bdstudymaterial.github.io/theogo-downloader/`.

### Install as a desktop app
Open the hosted page in Chrome or Edge, then choose **Install page as app**. To build a real Windows `.exe`, see [Build a Windows app](#-build-a-windows-app).

---

## ⚙️ How it works

```
MediaWiki API (list=allimages)  →  book list (name, size, date, direct URL)
                                         │
              ┌──────────────────────────┴───────────────────────────┐
         Preview                                                  Download
   fetch PDF bytes → PDF.js canvas                      fetch PDF bytes → Blob → save
```

1. **Library list:** it calls the TheoGo MediaWiki API (`action=query&list=allimages`) and pages through all results.
2. **Files** live on `static.wikitide.net`. That host blocks iframes (`X-Frame-Options`), so a normal embedded preview shows *"refused to connect"*.
3. **Workaround:** the app fetches the PDF bytes itself and renders them with [PDF.js](https://mozilla.github.io/pdf.js/). It tries the direct link first, then public CORS proxies, then Google's document viewer as a last resort.
4. **Rate limit:** download timestamps are kept in `localStorage`. It is a client-side deterrent, not real security (see [Limitations](#-limitations)).

---

## 🔧 Configuration

Everything is at the top of the `<script>` in `index.html`:

| Setting | Default | Description |
|---|---|---|
| `API` | `https://theogo.miraheze.org/w/api.php` | MediaWiki API endpoint. Change it to use the app with another wiki. |
| `LIMIT` | `5` | Max downloads per window |
| `WINDOW` | `3600000` | Window length in ms (1 hour) |
| `PAGE` | `40` | Books shown per "load more" |
| `PROXIES` | corsproxy.io, allorigins, codetabs | Ordered list of fallbacks used when direct fetch is blocked |

### Use your own proxy (recommended for heavy traffic)
Public proxies can be slow or rate-limited. Deploy a free [Cloudflare Worker](https://workers.cloudflare.com/) that forwards the request and adds `Access-Control-Allow-Origin: *`, then put it **first** in `PROXIES`:

```js
const PROXIES = [
  u => u,
  u => "https://your-worker.your-name.workers.dev/?url=" + encodeURIComponent(u),
  // ...
];
```

---

## 🖥️ Build a Windows app

The app is a plain web page, so [Electron](https://www.electronjs.org/) can wrap it into a portable `.exe`. Running it in Electron with `webSecurity: false` also removes the need for CORS proxies.

```bash
npm install
npm run start   # test
npm run dist    # outputs dist/TheoGo Book Downloader.exe
```

`package.json`:
```json
{
  "name": "theogo-book-downloader",
  "version": "1.0.0",
  "main": "main.js",
  "scripts": { "start": "electron .", "dist": "electron-builder --win portable" },
  "devDependencies": { "electron": "^33.0.0", "electron-builder": "^25.0.0" },
  "build": { "appId": "org.theogo.bookdownloader", "productName": "TheoGo Book Downloader", "win": { "target": "portable" } }
}
```

`main.js`:
```js
const { app, BrowserWindow, shell } = require('electron');
function create() {
  const w = new BrowserWindow({ width: 1200, height: 800, autoHideMenuBar: true, webPreferences: { webSecurity: false } });
  w.loadFile('index.html');
  w.webContents.setWindowOpenHandler(({ url }) => { shell.openExternal(url); return { action: 'deny' }; });
}
app.whenReady().then(create);
app.on('window-all-closed', () => app.quit());
```

> Windows SmartScreen may warn about an unknown publisher because the app is unsigned. Click **More info → Run anyway**.

Prefer a smaller binary (about 5 MB)? Try [Tauri](https://tauri.app/) or [Pake](https://github.com/tw93/Pake).

---

## ⚠️ Limitations

- **The download limit is client-side.** Clearing browser storage or using incognito resets it. A hard limit needs a server (for example a Cloudflare Worker with KV, keyed by IP).
- **Public CORS proxies are best-effort.** They can be slow or go down.
- **Very large PDFs** are loaded fully into memory before preview.
- **Only files uploaded to TheoGo are listed.** Metadata such as author is guessed from the file name pattern `Title (Surname, Firstname).pdf`.

---

## 🗺️ Roadmap / ideas

Good first issues. Pick one and open a PR.

- [ ] Real server-side rate limiting (Cloudflare Worker + KV)
- [ ] Text search *inside* a PDF while previewing
- [ ] Page thumbnails sidebar
- [ ] Real first-page cover thumbnails instead of generated covers
- [ ] Categories and tags from MediaWiki file categories
- [ ] Dark mode
- [ ] Offline support (PWA / service worker)
- [ ] Download queue and "download all favourites"
- [ ] Multi-language UI (Hindi, Malayalam, etc.)
- [ ] Better author parsing and an author filter
- [ ] Accessibility pass (screen readers, focus states)
- [ ] Tests and a CI action

---

## 🤝 Contributing

Contributions of every size are welcome, whether it's a bug fix, a design tweak or a new feature.

1. **Fork** the repo and create a branch: `git checkout -b feature/my-idea`
2. Edit `index.html`. There is no build step, so just refresh the browser.
3. Keep it **single-file and dependency-light** where possible.
4. Test in Chrome and Firefox, on mobile width too.
5. Commit with a clear message and open a **Pull Request** describing what changed and why (screenshots help).

Found a bug or have an idea? [Open an issue](https://github.com/bdstudymaterial/theogo-downloader/issues).

### Code style
- Vanilla JS (ES2020), no frameworks
- Small, readable functions with short comments where logic isn't obvious
- Icons are inline SVG `<symbol>`s in the sprite at the top of the body

---

## 🙏 Credits

- [TheoGo](https://theogo.miraheze.org/wiki/Main_Page), the student-built theology knowledge repository, hosted by [Miraheze](https://miraheze.org)
- [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla for PDF rendering
- Everyone who contributes to this project 💜

---

## 📄 License

[MIT](LICENSE). Free to use, modify and share.

> **Note on content:** this tool only links to and downloads files already hosted on TheoGo. Respect the copyright of each book. Contributors and uploaders are responsible for the material they host.
