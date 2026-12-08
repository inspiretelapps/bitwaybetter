# Bitwaybetter

**An unofficial build of the Bitwarden browser extension that adds a search box to the autofill menu.**

When a website has several saved logins, the official extension shows them all in one long list under the login field. Bitwaybetter puts a search box at the top of that list so you can find the right one quickly.

> Bitwaybetter is not made, endorsed or supported by Bitwarden, Inc. "Bitwarden" is a trademark of Bitwarden, Inc. This is a modified build of their open-source [browser extension](https://github.com/bitwarden/clients), released under the same GPL-3.0 licence. It signs in to the normal Bitwarden servers with your normal Bitwarden account.

<p>
  <img src="docs/bitwaybetter/1-search-box.png" width="400" alt="The autofill menu with a search box at the top" />
  <img src="docs/bitwaybetter/2-filtered.png" width="400" alt="The autofill menu after typing &quot;work&quot;, showing only the matching items" />
</p>

## What it adds

- A search box at the top of the autofill menu whenever two or more items match the field.
- It searches item names and usernames (and card and identity details), ignoring upper/lower case.
- Every word you type must match, so `work mail` finds "Work email" but not "Personal email".
- Keyboard friendly: Down arrow from the login field goes to the search box, Enter fills the first match, Down arrow from the search box moves into the list, and typing while the list has focus jumps back to the search box.

Everything else is the official extension, version 2026.11.0, unchanged.

## Install

Works in Chrome, Microsoft Edge, Brave and other Chromium browsers (version 134 or newer) on Windows, macOS and Linux. It is not in the Chrome Web Store, so it is installed as an "unpacked" extension. This takes about two minutes.

### 1. Turn off the official Bitwarden extension

Do this first. If both extensions are on, two autofill menus will open on every login field and get in each other's way.

1. Open `chrome://extensions` (Edge: `edge://extensions`, Brave: `brave://extensions`).
2. Find **Bitwarden Password Manager** and switch it **off** (or click **Remove**).

Your passwords are stored in your Bitwarden account, not in the extension, so nothing is lost. You can switch the official extension back on at any time.

### 2. Download and unzip

1. Go to [Releases](https://github.com/inspiretelapps/bitwaybetter/releases/latest) and download `bitwaybetter-<version>-chrome.zip`.
2. Unzip it to a folder you will keep, because the browser loads the extension from that folder every time it starts. If you delete or move the folder, the extension stops working.
   - **Windows:** right-click the zip, choose **Extract All…**, and extract to e.g. `Documents\Bitwaybetter`.
   - **macOS:** double-click the zip in Finder, then move the folder to e.g. `Documents/Bitwaybetter`.
   - **Linux:** `unzip bitwaybetter-*.zip -d ~/Bitwaybetter`

### 3. Load it in the browser

1. Open `chrome://extensions` again.
2. Turn on **Developer mode** (top-right corner in Chrome and Brave, left-hand menu in Edge).
3. Click **Load unpacked** and select the folder you unzipped: the one that contains `manifest.json`.
4. Bitwaybetter appears in the list with a green magnifying-glass icon. Click the puzzle-piece icon in the toolbar and pin it.

### 4. Sign in

Click the Bitwaybetter icon and log in with your Bitwarden account, as you would in the official extension. If your account is on the EU server or a self-hosted server, choose it under **Logging in on** first.

Chrome may show a notice about extensions in developer mode. That is expected for any extension installed this way.

## Update to a new version

Download the new zip, unzip it **into the same folder** (replace the old files), then go to `chrome://extensions` and click the reload ↻ button on the Bitwaybetter card. Keeping the same folder keeps you signed in with your settings.

Unpacked extensions do not update themselves. Watch this repository (Watch → Custom → Releases) to be told when a new version is out.

## Go back to the official extension

In `chrome://extensions`, click **Remove** on Bitwaybetter and switch the official Bitwarden extension back on (or reinstall it from the [Chrome Web Store](https://chromewebstore.google.com/detail/bitwarden-password-manage/nngceckbapebfimnlniiiahkandclblb)).

## Known limitations

- **Biometric unlock through the Bitwarden desktop app does not work.** The desktop app only talks to the official extension. Unlock with your master password or PIN instead.
- **No automatic updates.** Security fixes in new Bitwarden releases reach Bitwaybetter only when a new Bitwaybetter release is published.
- Only Chromium browsers. There is no Firefox or Safari build.

## Source and building it yourself

The extension is built from the [`bitwaybetter` branch](https://github.com/inspiretelapps/bitwaybetter/tree/bitwaybetter), which is Bitwarden's `browser-v2026.11.0` release plus these commits:

1. _Add search field to the inline autofill menu list_: the feature.
2. _Translate inline menu search, reset it on re-init, add tests_.
3. _Rebrand as Bitwaybetter (unofficial build)_: the name and icons, so it is not mistaken for the official extension.
4. _Add Bitwaybetter README with install notes_ and _Add screenshots to README_: this page.

To build it yourself (Node.js 24):

```sh
git clone -b bitwaybetter https://github.com/inspiretelapps/bitwaybetter.git
cd bitwaybetter
npm ci
cd apps/browser
npm run build:prod:chrome
# the extension is in apps/browser/build
```

Each release lists the SHA-256 checksum of its zip.

The search feature has been offered to Bitwarden as feedback. Bitwarden is also testing its own way to filter the autofill menu ([bitwarden/clients#25049](https://github.com/bitwarden/clients/pull/25049)). If the official extension ends up doing this well, use that instead.

## Licence

GPL-3.0, the same as the Bitwarden browser extension. See [LICENSE_GPL.txt](LICENSE_GPL.txt). The original upstream README is kept in [README.upstream.md](README.upstream.md).
