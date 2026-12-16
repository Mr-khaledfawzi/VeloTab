# VeloTab Privacy Policy

**Last Updated:** December 17, 2026  
**Extension Name:** VeloTab  
**Developer:** Derasat (Khaled Fawzi)  
**Version:** 1.0.0

VeloTab is built for speed, privacy, and offline reliability. This Privacy Policy explains how VeloTab handles your data and why it requests specific browser permissions.

## 1. 100% Local Storage
All data you create or customize in VeloTab is stored strictly locally on your device using the browser's `chrome.storage.local` API (with local fallback). This includes:
- Workspaces, bookmarks, multi-cell folders, and visual mind-map connections (including custom curve offsets and labels).
- Notes, checklist tasks, custom search templates, and Pomodoro timer settings.
- Themes, accent colors, locally uploaded wallpapers, and cached site icons.

VeloTab does not operate any remote servers, cloud databases, or user accounts. Your data never leaves your browser unless you manually export a local JSON backup file.

## 2. Zero Data Collection, Tracking, or Analytics
- VeloTab collects zero personal information, zero browsing history, zero usage analytics, zero telemetry, and zero crash reports.
- VeloTab does not sell, rent, transfer, or share any user data with third parties.
- Opening a New Tab page triggers zero external network requests.

## 3. Zero Redirects and Clean Links
- Every bookmark opens directly via a standard direct link to your destination URL.
- VeloTab never routes clicks through affiliate links, tracking domains, or redirect wrappers.
- When importing external JSON backups, VeloTab processes files 100% locally inside your browser and strips common tracking and redirect parameters automatically.

## 4. Permissions Explained
VeloTab follows the principle of least privilege and requests only the permissions required for its core features:
- **`storage` and `unlimitedStorage`:** Used exclusively to save your bookmarks, layouts, settings, custom wallpapers, and cached icons locally on your device.
- **`favicon`:** Used to display cached website icons directly from the browser's local favicon database without making external requests on page load.
- **Favicon Host Permissions (`t2.gstatic.com`, `google.com`, `icons.duckduckgo.com`):** Used only on demand when you add a new bookmark or manually refresh an icon.
- **Optional Host Permissions (`http://*/*` and `https://*/*`):** Never granted by default. Requested strictly on explicit user action only if you choose to fetch a high-resolution icon directly from a bookmarked website or download custom icons offline after a backup import. You can revoke this permission at any time in your browser's extension settings.

## 5. Optional Support Link (Ko-fi)
VeloTab is 100% free. Settings includes an optional external link to our Ko-fi page (https://ko-fi.com/derasat) for users who choose to support ongoing development. VeloTab does not load any third-party payment scripts, makes zero background requests to Ko-fi, and never collects or processes payment information inside the extension. Any voluntary contribution is handled directly by Ko-fi and its payment providers under their own privacy policies.

## 6. User Control and Data Deletion
You have full control over your data at all times:
- **Export:** Download a complete JSON copy of your data at any time from VeloTab Settings.
- **Delete:** Clear individual items, reset settings, or uninstall the VeloTab extension to permanently remove all locally stored data from your device.

## 7. Changes to This Policy
If VeloTab introduces features that change how data is handled, this Privacy Policy will be updated with a new "Last Updated" date before those changes are released.

## 8. Contact
If you have any questions or privacy inquiries regarding VeloTab, please open an issue on the official support repository:
https://github.com/Mr-khaledfawzi/VeloTab/issues
