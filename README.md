# imanio-web

The IMANIO website, deployed by GitHub Pages from `main` to
<https://imanio-org.github.io/>. No build step, no dependencies: plain HTML plus `assets/`.
A push to `main` is a publish — Pages rebuilds within a minute.

| Page | Purpose | Linked from |
|---|---|---|
| `index.html` | Landing page with the download section | — |
| `datenschutz.html` | Privacy policy for app and site | App Store Connect + Play Console "Privacy policy URL" |
| `support.html` | FAQ and contact | App Store Connect "Support URL" |
| `konto-loeschen.html` | How to delete an account, what is deleted | Play Console Data safety "Delete account URL" |
| `impressum.html` | Legal notice (§ 5 DDG) | every footer |

The text pages share `assets/page.css`; `index.html` keeps its own inline styles.
**The store listings point at these exact file names — do not rename them.**

Since IM_063 (2026-12-07) the page is a launch page, not a beta sign-up page: the
Web3Forms beta form is gone.

## THE LAUNCH SWITCH — store links

At the bottom of `index.html`:

```js
const STORE_URLS = { ios: '', android: '' };
```

Empty: the badge is a self-drawn button that shows a "bald" note, and both availability
pills read "Erscheint in Kürze". Fill a URL in the moment that listing is live:

```js
const STORE_URLS = {
  ios: 'https://apps.apple.com/de/app/imanio/id6781794866',
  android: 'https://play.google.com/store/apps/details?id=de.imanio.app',
};
```

That badge then becomes the **official** artwork from `assets/badges/` as a real link,
and the pills read "Jetzt verfügbar". The official badges are licensed only for
linking to a live listing, which is why the script shows them only when a URL is set.
One store can go live before the other.

## Owner gaps — left blank rather than invented

1. **Impressum and privacy controller.** IMANIO is a private project, not a company
   (owner, 2026-12-07) — never write "UG" or any company form. The operator's full name,
   postal address and a second fast contact channel (phone or form) are missing. § 5 DDG and Art. 13 GDPR need them; an incomplete Impressum is a
   classic Abmahnung target. Marked with `TODO (owner)` comments in `impressum.html`
   and `datenschutz.html`.
2. **TikTok does not exist yet.** It stays a disabled "bald" chip — a guessed handle
   would send visitors to someone else's account. When it exists, replace its
   `<span>` with an `<a href="…">` and add it to `FollowView` (iOS `AppConfig`) and
   `FollowScreen` (Android `AppConfig`).

## Screenshots

`assets/screens/` holds four captures from a running simulator build —
`01-home` in the hero, and `02-player`, `03-quran`, `04-explore` in the three
alternating rows. They are downscaled to 720px wide and stored as **WebP**: the
same pictures as PNG came to 4.8 MB, which is most of a landing page's budget
spent before a word is read. The PNG sources live in the workspace under
`appstore-screenshots/2026-09-12/` and are regenerable. They are kept apart
from the files in `appstore-screenshots/` itself: those are the App Store
upload set at 1284x2778, a different size, and overwriting them would break
that upload.

```bash
sips --resampleWidth 720 shot.png --out tmp.png && cwebp -q 82 tmp.png -o shot.webp
```

Retake them when the UI changes — a marketing site showing a layout that no
longer ships is worse than one showing none. The set was regenerated for
IM_013 (tile layout), extended from one to four in IM_016, and retaken on
2026-09-12.

**How to retake them**, from the workspace root:

```bash
cd repos/imanio && ./scripts/screenshot.sh /home ../../appstore-screenshots/01-home.png
```

`screenshot.sh` temporarily rewrites the router's `initialLocation`, so no
tapping is needed. **The simulator must already hold a session** — the router
sends every unauthenticated request to `/welcome`, and you get four identical
pictures of the login screen without noticing. Tap "Als Gast fortfahren" once
in the simulator first; the session persists between runs.
