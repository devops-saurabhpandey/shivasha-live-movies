# Shivasha Live Movies

A public, mobile-first movie discovery and legally sourced streaming companion.

## What it does
- Browse curated movie discovery categories and search titles.
- Hindi and English interface labels, plus a persistent Mother Tongue selector with 70+ language options shown in native scripts and movie filtering by selected original language.
- Movie details, official trailers, watchlist saved on-device, and a **Download options** link that helps users find official licensed purchase/offline-download providers.
- A private **Offline Library**: import video files you own or are authorized to download, store them in this browser's IndexedDB storage, and play them offline. Files are not uploaded to Shivasha servers.
- PWA install support and an Android APK build workflow.
- Streaming is shown only when a verified, authorized provider URL is configured. This project does not host, scrape, or redistribute copyrighted movies.

## Run locally
```bash
npm install
npm run dev
```

## Movie data
The app ships with clearly labelled sample titles so it works immediately. For live metadata, configure the public API base URL as `VITE_SHIVASHA_API_URL` in the web/Android build environment. The app then requests `/api/movies` from Shivasha Cloud. Store `TMDB_READ_ACCESS_TOKEN` only in the Shivasha Cloud server environment; never use a `VITE_` variable for a private token. Configure `MOVIES_ALLOWED_ORIGINS` on the server for the exact website and Capacitor origins. TMDB terms and attribution requirements apply. Without a configured API base URL and server token, the app remains in sample-catalogue mode.

## Android APK
Push to `main` or manually run **Build Android APK** from GitHub Actions. The workflow builds a debug APK and uploads it as an artifact. A debug APK is for testing, not Play Store release.

## Languages
The interface currently supports Hindi and English. The Mother Tongue selector includes 70+ language choices in native scripts, remembers the selected preference on the device, and filters catalogue titles by original language when metadata is available. This does not yet translate every screen into every language; full native-language UI translations are a separate phased task and must be reviewed by native speakers. The list is a broad starter catalogue, not an exhaustive inventory of every living language or dialect.

## Copyright & safety
Movie playback and download links must point to official rights-holder or licensed services. Download options are discovery links only; the app does not host movie files or bypass provider restrictions. The Offline Library stores user-selected files locally on the device/browser only. Browser storage limits apply, and clearing site data or uninstalling the app can erase saved files. Trailers use official YouTube embeds where available. Do not add pirated streams, torrent links, or unauthorized downloads.

## License
MIT for the original application code. Third-party names, artwork, metadata, and media remain owned by their respective rights holders.
