BOOK HAVEN • Version 1.0
Your personal reading sanctuary

This is the complete source for an installable, mobile-first web app. No build tools, package installation, server-side code, subscription or AI account are required. Your library starts empty.

QUICK PREVIEW
Open index.html in a regular desktop browser. Direct-file browser behavior varies, especially on iPhone; do not treat a file preview as a permanent library. Use the hosted installation below for daily reading tracking.

INSTALL ON IPHONE (one-time setup)
1. Extract the ZIP. Upload the five app files (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png) together to any HTTPS static host. Keep the filenames and folder structure unchanged. GitHub Pages is one possible free host (public repository on a free account). There is no server or database to configure. This ZIP does not contain a live URL, and no hosting account has been created for you.
2. Open the resulting HTTPS address in Safari on iPhone. Open the Share menu, choose Add to Home Screen (if needed, scroll down), leave Open as Web App enabled if shown, then tap Add.
3. Launch Book Haven from the icon while online once. Allow the app to cache, then test offline before relying on it away from internet access.

PRIVACY AND BACKUPS
Books, photos, settings, session logs and challenges are stored on the device in IndexedDB (or localStorage fallback). The app makes online requests only for catalog search, cover retrieval, and app loading; it sends search terms to Open Library and Google Books. Those services may log requests. Hosting the app code publicly does not publish your reading library. Export a JSON backup regularly under Settings > Library backup. Save the file to Files or iCloud Drive. Importing replaces current data after confirmation. Keep the same hosted URL for updates; changing the origin creates a separate library. No automatic cloud sync.

WHAT WORKS
Home, yearly goals, library and format filters, book editing, ratings/reviews, series fields, reading/audiobook progress, completion dates with optional precision, rereads, bookshelf spines and cover grids, manual entry, local photo covers, mini-challenges, calendar, yearly reading insights, Year in Books PNG, and JSON backup/restore. Search uses public Open Library and Google Books endpoints (may rate limit or omit Kindle-only titles); ASIN search is best effort only. Barcode scanning deliberately omitted. Monthly logged pages/minutes reflect actual sessions, not estimated book lengths. Approximate finish dates count toward their specified year; unknown dates are excluded from year-specific totals. Only exact dates appear as completed on the calendar.

TESTING NOTES
Core UI workflows were exercised in a mobile-sized Chromium browser by injecting the HTML because the environment blocked page navigation. JavaScript syntax was checked. Actual iPhone Safari installation, durable IndexedDB persistence, service-worker offline behavior, live catalog API responses, and iOS share sheet behavior still need verification on a real hosted origin. The generated app is a first version, not an App Store package. No real user data or demo books are preloaded.
