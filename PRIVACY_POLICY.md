# Privacy Policy — Faibilo Browser (Android)

**Package Name:** `com.saaketh.faibilo`  
**Developer:** GRSNSSS (Saaketh) · **Publisher:** VenoxBhs  
**Effective Date:** December 25, 2026  
**Version:** v2.0.9+

> **Host Tip for Google Play Console:** Host [index.html](./index.html) (or publish the `playstore-legal/privacy-policy/` directory via GitHub Pages, Vercel, or Cloudflare Pages) and paste that live `https://...` URL into **Google Play Console → App content → Privacy policy**.

---

## 1. Zero Telemetry & On-Device Privacy
Faibilo Browser is engineered with zero developer telemetry, zero advertising SDKs, and zero third-party analytics trackers. We do not collect, sell, rent, or transmit your browsing history, bookmarks, search queries, AI prompts, IP address, or personal identifiers to Faibilo or VenoxBhs servers.

## 2. Local Device Storage
All app data lives strictly inside your device sandbox:
- **Preferences:** Theme preset, dynamic launcher icon key, wallpaper style, search engine, default-browser prompt choice, and Home widget toggles (`SharedPreferences`).
- **Bookmarks, History & Offline Reader Pages:** Saved on-device only.
- **Private Tabs:** Activity inside Private Tabs is excluded from saved browsing history.
- **Downloads & Per-Site Rules:** Stored locally in your device's app downloads folder and local preferences.
- **Faibilo Companion Local AI Weights:** If you opt in to download **Gemma 3 1B (`gemma-3-1b-it-Q4_K_M.gguf`, ~768.7 MB)**, the model file stays privately inside `files/ai_models/` (explicitly excluded from Google Drive cloud backups via Android backup exclusion rules). Uninstalling Faibilo or tapping **Uninstall AI Model** removes it completely.

## 3. Permissions & System Integration Disclosure
- `INTERNET` / `ACCESS_NETWORK_STATE`: Load user-requested web pages, file downloads, and user-approved Faibilo Companion model weight downloads.
- `POST_NOTIFICATIONS` / `VIBRATE`: Display website notifications and download completion alerts. Configurable globally in **Settings → Browsing** or per domain in **Site Info**.
- `CAMERA` / `RECORD_AUDIO` / `MODIFY_AUDIO_SETTINGS`: Enabled only for voice search, QR scanning, or websites requesting media access (`onPermissionRequest`). Hardware is declared optional (`required="false"`).
- `ACCESS_FINE_LOCATION` / `ACCESS_COARSE_LOCATION`: Used only if a website explicitly requests device location and permission is granted.
- `WAKE_LOCK`: Keeps user-initiated downloads from dropping prematurely.
- **Default Browser (`ROLE_BROWSER`):** Optional OS role enabling links and searches from other apps to open cleanly in Faibilo when chosen by the user.

## 4. Faibilo Companion (On-Device AI) & Third-Party Services
- **100% Offline AI Conversations:** Once Gemma 3 1B is downloaded and SHA-256 verified, all Faibilo Companion chat prompts and AI responses run exclusively on your phone's local hardware via `llama.cpp` (`llamadart`). No AI chat text is sent to Faibilo, VenoxBhs, Google, or Hugging Face servers.
- **Optional Model Download Source:** Downloading the optional model occurs over TLS directly from Hugging Face (`huggingface.co/ggml-org/gemma-3-1b-it-GGUF`) only after you explicitly accept Google's **Gemma Terms of Use** (`https://ai.google.dev/gemma/terms`) and **Prohibited Use Policy**.
- **External Websites & Search Providers:** Connecting to websites or choosing Google, DuckDuckGo, or Bing sends requests directly to those third parties under their respective privacy policies.
- **Favicons:** Domain favicons are requested from Google's public favicon endpoint (`https://www.google.com/s2/favicons`) using only the site hostname.
- **Google Play Purchases:** App purchase transactions, tax handling, receipts, and refunds are processed solely by Google Play Billing. We do not collect or access your payment card details.

## 5. Data Deletion
- Use **Settings → Data** inside the app to clear history, bookmarks, cookies, and web data anytime.
- Use **Faibilo Companion → Menu → Uninstall AI Model** to delete downloaded Gemma 3 1B weights immediately.
- Uninstalling the app permanently deletes all remaining sandbox data, including local AI model weights.

## 6. Contact
- **Developer / Publisher:** GRSNSSS (Saaketh) / VenoxBhs
- **Support Email:** `raghavendrabhimanojula@gmail.com`
- **GitHub Issues:** https://github.com/saakethban/faibilo-browser/issues
