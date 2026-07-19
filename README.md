# Leads Tracker Chrome Extension

A simple browser extension designed to help users quickly save and manage URLs for future reference.

## Features

* **Save Active Tab:** Instantly save the URL of the current Chrome tab with a single click.


* **Manual Input:** Type or paste custom URLs or text into the input field to save them manually.


* **Persistent Storage:** All saved leads are stored in the browser's `localStorage`, ensuring data is kept safe even when the extension popup is closed.


* **Quick Access Links:** Saved leads are automatically rendered as clickable links that open in a new tab.


* **Clear Data:** A dedicated "Delete All" button allows users to clear their saved list completely with a double-click.



## File Structure

* `manifest.json`: Uses Manifest V3 and requests the necessary `tabs` permission to read the current URL.


* `index.html`: The structure for the extension's popup, featuring input fields and action buttons.


* `index.js`: The core script that interacts with the Chrome Tabs API, manages `localStorage`, and handles DOM updates.


* `index.css`: The stylesheet providing a clean layout with a green color theme for readability.



## How to Install and Use

1. Clone or download this project folder to your local machine.
2. Open Google Chrome and navigate to `chrome://extensions/` in your URL bar.
3. Toggle on **Developer mode** in the top right corner.
4. Click the **Load unpacked** button and select the folder containing the project files.
5. The extension will now be installed, and its icon (`icon.png`) will appear in your Chrome extensions menu.


6. Click the extension to open the popup and start saving leads.
