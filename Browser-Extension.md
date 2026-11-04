The Juvin extension reads the draft you select and the conversation around it, and puts the rewrite back. It does nothing on its own: it hands everything to the Juvin app on your computer, and it talks to no server.

## Install it

Install it from:

- **Chrome, Edge, Brave, and other Chromium browsers:** the [Chrome Web Store](https://chromewebstore.google.com/detail/igmlmppjhljfjnepflcpjblbdilkalkg)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/juvin/)

Developers can also load it from the source; [extension/README.md](https://github.com/csmashe/juvin/blob/main/extension/README.md) explains how.

The Chrome Web Store version needs Juvin 0.1.0-alpha.2 or later. If you set up an earlier Juvin, open **Settings, Browser connector** and press **Update** on the Chrome row once.

Outlook on the web needs version 0.1.2 of the extension and Juvin 0.1.0-alpha.3 or later. When the browser updates the extension to 0.1.2, Chrome asks you to allow it on the Outlook sites; accept, or Juvin keeps working in Gmail only.

## Connect it

The [Setup wizard](Setup-Wizard) registers Juvin with each browser on its third step. You can do the same later in **Settings, Browser connector**.

Then click the Juvin icon in the browser's toolbar. The popup should say **Connected to Juvin**. **Test connection** checks the link again, and **Open test page** opens a made-up email thread you can practice on.

![The extension popup](images/extension-popup.png)

If it says **Not connected**, see [Troubleshooting](Troubleshooting#the-extension-says-not-connected).

## Gmail, Outlook, and other sites

Juvin works in Gmail and Outlook on the web (outlook.live.com, outlook.office.com, and the other Outlook addresses) out of the box. To rewrite in email editors on other sites, press **Allow Juvin on all sites** in the popup. Your browser asks you to confirm. Juvin still reads a page only when you press the shortcut there.

## The browser's own shortcut

Inside the browser, the extension answers **Ctrl+Shift+F** by itself (the Control key on a Mac too), so the shortcut works even when the desktop app cannot hear the keyboard. If another extension uses the same keys, change it:

- **Chrome:** go to `chrome://extensions/shortcuts`, or use **Change the browser shortcut** in the popup.
- **Firefox:** open `about:addons`, click the gear icon, and choose **Manage Extension Shortcuts**.

![Chrome's keyboard shortcuts page](images/extension-chrome-shortcut.png)

If you change it there, set the same keys in Juvin's [Shortcuts](Settings#shortcuts) settings so both agree.
