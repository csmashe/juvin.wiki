## The shortcut does nothing

- Open **Settings, Shortcuts** and press the shortcut. If **Test** does not show **Detected**, Juvin cannot hear the keyboard:
  - **macOS:** turn on Juvin under **System Settings, Privacy & Security, Accessibility**, then use **Restart Juvin** in the setup checklist, or quit and reopen Juvin. If Juvin already shows as on, for example after an update, press **Open Accessibility settings** in the setup checklist: it clears the old entry, so turn Juvin on again and press **Restart Juvin**.
  - **Linux:** allow keyboard access in the setup checklist, or choose **Desktop shortcut** as the shortcut service. On Sway and some other desktops there is no password prompt, so run the command the checklist shows in a terminal. On KDE a new desktop shortcut takes effect after you sign out and back in.
- If **Detected** shows but nothing happens in the browser, the browser is not connected; see the next section.
- Another app may use the same keys. Record a different shortcut, and set the same one in the browser (see [Browser extension](Browser-Extension#the-browsers-own-shortcut)).

## "Focus the browser with your draft and press the shortcut again"

Juvin captures only from a browser that is in front. Click into your draft, select the text, and press the shortcut again.

## The extension says "Not connected"

After Juvin starts or restarts, the extension reconnects by itself within a minute or so, sooner when you switch tabs or click into a page. Opening its popup connects at once. If it stays disconnected:

1. Make sure Juvin is running: its icon is in the tray (the menu bar on a Mac).
2. Open **Settings, Browser connector**. Every browser you use should read **Registered**. Press **Register** or **Update** on any that does not, then restart the browser.
3. **"Needs update: registered to another copy of Juvin"** means the browser points at a Juvin installed elsewhere, or at a version from before an update. Press **Update**.
4. **Linux:** browsers installed as a Flatpak or Snap reach Juvin through the desktop portal; Firefox may ask once whether to allow it. Chromium browsers from Snap cannot start the connector; install them from the vendor's package instead.

## "Nothing is selected"

Select the text of your draft before you press the shortcut. After **Recapture**, select it again too.

## The model cannot be reached

The menu says "Could not reach the local model server at ..." and your draft is unchanged.

- Check that the server is running: open the address in a browser, or run `curl http://localhost:11434/api/tags` for Ollama.
- A server on another computer must listen on the network (for Ollama, `OLLAMA_HOST=0.0.0.0`), and that computer's firewall must let the port through.
- **macOS:** for a server on another computer, Juvin needs the Local Network permission. If macOS asked whether Juvin may find devices on your local network, choose **Allow**, or turn on Juvin under **System Settings, Privacy & Security, Local Network**.
- In **Settings, Models**, press **Check** after you fix it.

In Local mode Juvin never sends your email to an internet service when your own server fails.

## A Codex check fails

If **Settings, Models** says the Codex CLI could not run a command, run that command in a terminal to see why. Juvin looks for `codex` on your PATH and in the folder Codex's own installer uses; if yours is elsewhere, set its location in **Settings, Models**.

## The rewrite is poor

- Try a bigger model; see [Choosing a model](Models#local-mode-the-default).
- Select less: a paragraph instead of the whole email.
- Use **Ask for a change** to say exactly what you want, or edit the action's instruction in [Rewrite actions](Settings#rewrite-actions).

## The browser does not come to the front from the setup wizard

Some desktops, such as GNOME on Wayland, do not let an app bring another app's window forward. The sample email is in a new tab; switch to your browser yourself.

## Still stuck

Open an issue on the [Issues](https://github.com/csmashe/juvin/issues) page with your system, your browser, and what you saw.

It helps to attach Juvin's log. It never holds your email, a prompt, or a rewrite, only what Juvin did, with lengths and error types. It is `juvin.log` in the `Logs` folder of Juvin's data folder, with `juvin.previous.log` from the run before:

- **Windows:** `%LOCALAPPDATA%\Juvin\Logs`
- **macOS:** `~/Library/Application Support/Juvin/Logs`
- **Linux:** `~/.local/share/Juvin/Logs`
