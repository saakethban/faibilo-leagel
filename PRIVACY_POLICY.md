# Privacy Policy — Faibilo Browser (Android)

**Package Name:** `com.saaketh.faibilo`  
**Developer:** GRSNSSS (Saaketh)  
**Publisher:** VenoxBhs  
**Effective Date:** December 24, 2026  
**Version:** v2.0.4

> **Host Tip for Google Play Console:** Host [index.html](file:///d:/programing/browser/playstore-legal/privacy-policy/index.html) (or publish the `playstore-legal/privacy-policy/` directory via GitHub Pages, Vercel, or Cloudflare Pages) and paste that live `https://...` URL into **Google Play Console → App content → Privacy policy**.

---

## 1. Zero Telemetry & On-Device Privacy
Faibilo Browser is engineered with zero developer telemetry, zero advertising SDKs, and zero third-party analytics trackers. We do not collect, sell, rent, or transmit your browsing history, bookmarks, search queries, IP address, or personal identifiers to Faibilo or VenoxBhs servers.

## 2. Local Device Storage
All app data lives strictly inside your device sandbox:
- **Preferences:** Theme preset, dynamic launcher icon key, wallpaper style, search engine, and Home widget toggles (`SharedPreferences`).
- **Bookmarks, History & Offline Reader Pages:** Saved on-device only.
- **Private Tabs:** Activity inside Private Tabs is excluded from saved browsing history.
- **Downloads & Per-Site Rules:** Stored locally in your device's app downloads folder and local preferences.

## 3. Permissions Disclosure
- `INTERNET` / `ACCESS_NETWORK_STATE`: Load user-requested web pages and file downloads.
- `POST_NOTIFICATIONS` / `VIBRATE`: Display website notifications and download completion alerts. Configurable globally in **Settings → Browsing** or per domain in **Site Info**.
- `CAMERA` / `RECORD_AUDIO` / `MODIFY_AUDIO_SETTINGS`: Enabled only for voice search, QR scanning, or websites requesting media access (`onPermissionRequest`). Hardware is declared optional (`required="false"`).
- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`: Used only if a website explicitly requests device location and permission is granted.
- `WAKE_LOCK`: Keeps user-initiated downloads from dropping prematurely.

## 4. Third-Party Services & Payments
- **External Websites & Search Providers:** Connecting to websites or choosing Google, DuckDuckGo, or Bing sends requests directly to those third parties under their respective privacy policies.
- **Favicons:** Domain favicons are requested from Google's public favicon endpoint (`https://www.google.com/s2/favicons`) using only the site hostname.
- **Google Play Purchases:** App purchase transactions, tax handling, receipts, and refunds are processed solely by Google Play Billing. We do not collect or access your payment card details.

## 5. Data Deletion
- Use **Settings → Data** inside the app to clear history, bookmarks, cookies, and web data anytime.
- Uninstalling the app permanently deletes all remaining sandbox data.

## 6. Contact
- **Developer / Publisher:** GRSNSSS (Saaketh) / VenoxBhs
- **Support Email:** `[Insert your Play Console support email here]`
- **GitHub Issues:** https://github.com/saakethban/faibilo-browser/issues
