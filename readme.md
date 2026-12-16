# Mahim Store

Mahim Store is a static, responsive app-store website built with HTML, Tailwind CSS, and vanilla JavaScript. It presents apps and games in a searchable storefront and provides a separate details page for each catalog entry.

**Live website:** https://mahim-good.github.io/appstore/

## 1. Project files

```text
appstore/
├── index.html
├── apps.json
├── apps/
│   ├── molom-runner/
│   │   ├── description.txt
│   │   ├── Link.txt
│   │   └── icon.txt
│   └── niobium-lite/
│       ├── description.txt
│       ├── Link.txt
│       └── icon.txt
└── readme.md
```

- **`index.html`** — the complete website: layout, styles, app catalog defaults, search, filters, app cards, details view, and interactions.
- **`apps.json`** — the list of app folders the website should load.
- **`apps/`** — contains one folder per app and its text metadata files.
- **`readme.md`** — this project guide.

There is no build step or package installation. The site is served as static files.

## 2. How app loading works

When the page starts, JavaScript fetches `apps.json`. It then visits each folder listed there and reads three files:

| File | Purpose |
| --- | --- |
| `description.txt` | The app's description shown on its details page and featured card. |
| `Link.txt` | The app's download/release URL. The first non-empty line is used. |
| `icon.txt` | A direct HTTP or HTTPS image URL for the app icon. |

The loader matches a folder to an existing built-in catalog entry by its folder path or by a normalized version of the app name. This keeps the existing catalog information—such as developer, category, rating, review count, downloads, size, version, tags, and repository URL—for known apps, while the three text files override the description, download link, and icon when they contain values.

If a folder does not match an existing catalog entry, the site creates a basic app entry automatically. Its display name is made from the folder name; other details use generic defaults until you add richer catalog data in `index.html`.

If `apps.json` or its data cannot be loaded, the website catches the error and uses the built-in catalog instead.

## 3. Add a new app

### Step 1 — Create its folder

Create a folder under `apps/`. Use a short, readable folder name with lowercase letters and hyphens:

```text
apps/my-new-app/
```

### Step 2 — Add the three metadata files

Create these exact filenames (capitalization matters):

**`apps/my-new-app/description.txt`**
```text
Write a clear description of what the app does.
```

**`apps/my-new-app/Link.txt`**
```text
https://example.com/path/to/app-download
```

Put the direct download or release URL on the first non-empty line. The website opens this link in a new browser tab/window.

**`apps/my-new-app/icon.txt`**
```text
https://example.com/path/to/app-icon.png
```

Use a direct image URL (HTTP or HTTPS), not a webpage URL. If the image cannot load, the website displays the app's fallback Lucide icon.

### Step 3 — Register the folder in `apps.json`

Add the folder path as a string in the JSON array:

```json
[
  "apps/molom-runner",
  "apps/niobium-lite",
  "apps/my-new-app"
]
```

Keep the JSON valid: use double quotes, commas between entries, and no comma after the final entry. Only folders listed in this file are loaded.

### Step 4 — Commit and publish

Commit the new folder, its three text files, and the updated `apps.json` to the branch used by GitHub Pages (currently `main`). Once GitHub Pages finishes deploying, refresh the website. A hard refresh may help if the browser has cached an older page.

## 4. Give an app complete catalog details

The three text files provide the description, download URL, and icon. Other fields are currently stored in the `storeCatalog` array near the beginning of the JavaScript in `index.html`.

For a fully customized new app, add an object to `storeCatalog` with the fields used by the interface:

| Field | Meaning |
| --- | --- |
| `id` | Unique numeric ID. |
| `name` | Display name. |
| `developer` | Developer name. |
| `type` | Use `"apps"` or `"games"`. |
| `category` | Category used by the category filter. |
| `rating`, `reviews` | Displayed rating and review-count text. Enter accurate values; these are display data, not fetched from a review service. |
| `downloads`, `size`, `price`, `isFree` | Store information shown in cards/details and used by filters/actions. |
| `version` | Version label. |
| `icon`, `iconUrl` | Lucide fallback icon name and optional direct image URL. |
| `gradient`, `bannerGradient` | Tailwind gradient classes for the icon background and details/featured banner. |
| `badgeText` | Short label on the featured banner. |
| `tags` | Array of searchable tags and detail-page feature chips. |
| `repoUrl` | Source repository URL. |
| `releaseUrl` | Direct download/release URL. |
| `description` | App description. |
| `whatsNew` | What's-new text. This field supports HTML line breaks as used by the existing entries. |

Use a unique ID and keep the folder name consistent with the app name so the folder loader can match the entry. The folder metadata files can then supply the description, release URL, and icon URL.

## 5. Website features

### Storefront
- Responsive app and game cards.
- Featured app banner when no search or category/filter is active.
- App icon images with a Lucide icon fallback.
- App name, developer, rating, size, category, and download action.

### Search and discovery
- Instant search as the user types.
- Search suggestions for matching app names, developers, and tags.
- Quick-search chips for the featured catalog terms.
- Clear-search control and an empty-results message.
- Press **/** to focus the search field.
- Press **Escape** to close the details view or suggestions.

The microphone button is currently a **simulation**: it displays a toast and searches for “Niobium Lite”; it does not use the device microphone or speech recognition.

### Filters
- Category pills: All, Games, Apps, Action, and Productivity.
- Free Only filter.
- 4.5+ Stars filter.
- Reset Search & Filters clears the active search and filters.

### App details
Selecting a card opens a full-page details view with the app's icon, name, developer, category, tags, rating, review count, downloads, size, description, release/source link, feature chips, data-safety panel, ratings summary, and What's new section. Use **Back to Store** to return.

### Theme and other actions
- Light/dark theme toggle.
- Share action copies the app's release link (or current page URL when no release link exists).
- Wishlist button toggles its visual state for the current page session.
- Toast messages provide action feedback.

## 6. Download and install behavior

- If an app has a `releaseUrl`, its Download action opens that URL in a new browser tab/window. The website does not host the APK itself.
- If an app has no `releaseUrl`, the Install button runs a front-end demonstration with a simulated progress bar. It does not install software on the device.
- The Open/Uninstall states are also front-end demonstrations. They do not manage Android packages or installed apps.
- Installed and wishlist state are held in JavaScript memory; they are not saved to an account or database and may reset when the page is reloaded.

## 7. Ratings and review information

Ratings and review counts shown in the catalog are values defined in `index.html`; they are not connected to a live ratings provider or review database. Keep them accurate and update them deliberately. The details page displays a single Ratings and reviews summary. It does not include fabricated rating-percentage bars or sample user reviews.

## 8. Technologies and external assets

- **HTML5** for the page structure.
- **Tailwind CSS CDN** for styling and responsive layouts.
- **Vanilla JavaScript** for catalog loading, filtering, rendering, and interactions.
- **Lucide** for interface icons and fallback app icons.
- **Google Fonts** for Inter and Plus Jakarta Sans.
- **GitHub Pages** for static hosting.
- App icons and APK/release files are loaded from the external URLs stored in the app metadata/catalog.

Because the project uses CDN resources, an internet connection is needed for those external styles, fonts, icons, images, and downloads.

## 9. Troubleshooting

- **An app does not appear:** confirm its exact folder path is included in `apps.json`, and make sure the JSON syntax is valid.
- **Description is missing:** check that `description.txt` exists in that app's folder and contains text.
- **Download button/link is missing:** check `Link.txt`; its first non-empty line must be the correct URL.
- **Icon is missing:** check that `icon.txt` contains a direct, publicly accessible image URL. The fallback icon should appear if the image fails.
- **Changes are not visible:** wait for the GitHub Pages deployment to finish, then refresh or hard-refresh the page.
- **The folder loader fails:** the built-in catalog is used as a fallback. Check the browser console for a warning about loading the folder-based catalog.

## 10. Local preview

You can preview the site with any static HTTP server. For example, from the project folder:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000/
```

Use a local HTTP server rather than opening `index.html` directly with a `file://` URL, because browsers restrict JavaScript `fetch()` requests from local files.

---

Made for **Mahim Store**.
