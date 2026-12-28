# Privacy Policy — TableGrab – Web Table Extractor

**Effective date:** 2026-12-23  
**Extension version:** `1.0.0`

TableGrab – Web Table Extractor ("TableGrab") is designed to operate completely locally inside your Google Chrome browser. There is no developer-operated backend, server, analytics service, or external API connected to this extension.

---

## 1. Data the Extension Accesses

When you click the TableGrab toolbar icon (or press its global shortcut), TableGrab temporarily accesses the currently active tab to:
- Read the active tab's URL (to display the hostname and skip restricted browser/store pages).
- Read the page title and HTML `<table>` elements (rows, cells, headers, captions, `rowspan`/`colspan` attributes, nested table structure, and CSS visibility styles).

TableGrab does **not** access:
- Pages you do not open the extension on
- Browsing history, bookmarks, cookies, passwords, or form inputs outside `<table>` elements
- Personal identifying information, IP addresses, or device telemetry

---

## 2. How Table Data Is Processed

All table detection, highlighting, preview rendering, data cleaning, column type detection, validation, statistics, clipboard TSV formatting, CSV generation, and Excel (`.xlsx`) workbook creation happen **strictly locally in memory inside your browser**.

- The original webpage HTML is **never modified** (highlighting uses a temporary, non-interactive overlay element removed when deselected).
- Clipboard copy writes only when you explicitly click **Copy Table** (or press `Alt+C`).
- File downloads (`.csv` / `.xlsx`) save directly to your local device using browser `Blob` URLs only when you explicitly click an export button (or press `Alt+E`).

---

## 3. External Data Transmission

**None.** TableGrab makes **zero** network requests, sends **no** extracted table data to any external server, uses **no** external CDNs, and integrates **no** third-party analytics, advertising, or tracking scripts.

---

## 4. Data Stored Locally

TableGrab uses `chrome.storage.local` solely to save your extension preferences on your device:
- Theme preference (`system`, `light`, or `dark`)
- Default export format (`xlsx` or `csv`)
- Default filename prefix and caption toggle
- Header inclusion preference
- Auto-remove empty rows preference
- Notification preference (`all`, `errors`, or `off`)

**Extracted webpage table data is not persisted in `chrome.storage` or any database.** It exists only temporarily in popup memory while the popup is open and is discarded when you close the popup.

You can reset all stored preferences at any time via **Settings → Reset Defaults**, or remove all extension data completely by uninstalling TableGrab from Chrome.

---

## 5. Permissions Required and Why

| Permission | Purpose |
| :--- | :--- |
| `activeTab` | Grants temporary access to the currently active tab **only** when you explicitly invoke TableGrab by clicking its icon or pressing its shortcut. Avoids broad "read all data on all websites" host permissions. |
| `scripting` | Lets TableGrab inject `content/content.js` on demand into the active tab to detect, highlight, and extract HTML `<table>` elements. |
| `storage` | Stores your UI and export preferences locally using `chrome.storage.local`. |

No host permissions (`<all_urls>`), `tabs`, `history`, `cookies`, or `webRequest` permissions are requested.

---

## 6. Changes to This Policy

If future versions of TableGrab introduce features that alter how data is accessed or stored, this privacy policy will be updated to accurately reflect those changes before release.
