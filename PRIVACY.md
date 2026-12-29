# VeloTab Privacy Policy

| Field | Details |
| :--- | :--- |
| **Extension Name** | VeloTab |
| **Version** | 1.3.1 |
| **Last Updated** | December 29, 2026 |
| **Developer** | Derasat (Khaled Fawzi) |
| **Data Collection** | None (100% Local & Offline-First) |

> **Summary:** VeloTab runs completely offline inside your browser by default. It collects zero personal data, makes zero external network requests when you open a New Tab, uses no cloud user accounts, and never tracks your browsing activity.

## 1. 100% Local Storage

All data you create or customize in VeloTab is stored strictly on your device using the browser's `chrome.storage.local` API (plus `localStorage` solely to prevent cold-boot visual flicker, and IndexedDB for the optional Quran & Adhkar pack). This includes:

- Workspaces, bookmarks, multi-cell Super Folders, and visual mind-map connections (including curve offsets and labels).
- Notes, checklist tasks, custom search templates, and Pomodoro focus timer settings.
- Themes, accent colors, locally uploaded wallpapers, live ambient effects, widget preferences (including offline Prayer Times, Hijri calendar offsets, and Quran city skyline selection), and cached site icons.
- Optional Quran & Adhkar offline data (`velotab_quran_db` in IndexedDB), favorite ayahs, continuous recitation toggle, and preferred reciter selection if you enable that feature.

Changes made in one VeloTab tab synchronize across your other open VeloTab tabs locally through the browser's built-in `chrome.storage.onChanged` event. VeloTab does not operate user accounts or cloud databases. Your data never leaves your device unless you manually export a local JSON backup file.

## 2. Zero Data Collection, Tracking, or Analytics

- VeloTab collects zero personal information, zero browsing history, zero usage analytics, zero telemetry, and zero crash reports.
- VeloTab does not sell, rent, transfer, or share any user data with third parties.
- Opening a New Tab page, using the Command Palette (`Ctrl+K`), rendering the Quran living sky and lunar phase, or calculating Prayer Times and Hijri dates triggers zero external API or network requests.

## 3. Zero Redirects and Clean Links

- Every bookmark opens directly via a standard link to your chosen destination URL.
- VeloTab never routes clicks through affiliate links, tracking domains, or redirect wrappers.
- When importing external JSON backups, files are processed 100% locally inside your browser, and common tracking or redirect parameters are stripped automatically.

## 4. Browser Permissions Explained

VeloTab follows the principle of least privilege and requests only three required local permissions, with zero `host_permissions`:

| Permission | Purpose |
| :--- | :--- |
| `favicon` | Displays cached website icons from the browser's local `_favicon/` database without external network calls. |
| `storage` | Saves your workspaces, bookmarks, layouts, widgets, and preferences locally on your device. |
| `unlimitedStorage` | Allows storing high-resolution locally uploaded wallpapers, cached custom icons, and the optional offline Quran & Adhkar pack without hitting the default storage quota. |

### Optional Host Permission (On-Demand Only)

- **`https://pub-51c97e5d8b174b99823d37ac2bc58cd5.r2.dev/*`:** Disabled by default and never requested at install time. Requested **only** if you explicitly turn on the optional **Quran & Adhkar Mode** switch in Settings, solely to download the static `quran_pack_v1.json` text file once, verify its SHA-256 checksum, and store it locally inside IndexedDB (`velotab_quran_db`) so subsequent New Tab opens remain 100% offline. No user data is sent, and you can delete the saved pack at any time from Settings.

### Optional Audio Streaming (User-Initiated Only)

- Inside Quran & Adhkar Mode, clicking the **Play** button streams the selected ayah MP3 directly from `everyayah.com` via a standard HTML `<audio>` element. When Continuous Recitation is enabled during active playback, the next ayah MP3 is pre-buffered to avoid gaps between ayahs. Zero audio requests are made unless you press Play, and zero personal data or identifiers are sent by VeloTab.

VeloTab does **not** request `host_permissions`, `tabs`, `history`, `bookmarks`, or any remote-code execution capability.

## 5. Optional Voluntary Support (PayPal)

VeloTab is 100% free. The Settings panel includes an optional external link to [PayPal.Me](https://paypal.me/KhaledFawzi34) for users who choose to support ongoing development. VeloTab does not load third-party payment scripts, makes zero background requests to PayPal, and never collects or processes payment details inside the extension. Any voluntary contribution is handled directly by PayPal under its own privacy policy.

## 6. Your Control and Data Deletion

You retain full ownership and control over your data at all times:

- **Export:** Download a complete local JSON backup of your setup at any time from VeloTab Settings.
- **Delete:** Delete the optional Quran & Adhkar pack, remove individual items, reset settings, or uninstall VeloTab to permanently erase all locally stored data from your device.

## 7. Policy Updates

If future versions of VeloTab introduce changes that affect how data is handled, this Privacy Policy will be updated with a revised "Last Updated" date prior to release.

## 8. Contact and Support

For questions, bug reports, or privacy inquiries, please open an issue on the [VeloTab Support Repository](https://github.com/Mr-khaledfawzi/VeloTab/issues).
