Juvin reads your email only when you press the shortcut, sends it only where you told it to, and keeps nothing unless you turn that on. The full [privacy policy](https://github.com/csmashe/juvin/blob/main/docs/PRIVACY.md) has every detail; this is the short version.

## What Juvin reads

When you press the shortcut on a draft, the extension reads the draft, the subject, and the messages of the conversation it replies to. It reads nothing before you ask, and only on Gmail and Outlook on the web unless you allow other sites. The extension keeps nothing and talks to no server: it hands what it read to the Juvin app on your computer.

## Where it goes

- **Local mode** (the default): to the model server at the address in your settings, on this computer or on your own network. If that server fails, Juvin shows the error and sends nothing anywhere else.
- **Codex mode:** to OpenAI, through the Codex CLI and under your own ChatGPT sign-in.

Juvin makes no other connections: no update checks, no license checks, no usage pings, no analytics.

## What stays on your computer

- **Settings**, in Juvin's data folder.
- **Rewrite history**, only if you turn it on, and only for the number of days you choose.
- **A diagnostic log**, `juvin.log` and the one from the run before. It carries lengths, identifiers, and error types, never your email, and nothing sends it anywhere.

**Delete all data** in [Privacy and data](Settings#privacy-and-data) removes everything Juvin keeps, including the shortcut it registered with your desktop and the launch-at-login entry. On Linux and macOS, run it before you uninstall Juvin, since uninstalling leaves those behind.

## Crash reports

When Juvin crashes, it sends a report so the crash can be fixed. A report carries the app version, the operating system, and the error's type and stack frames, with the source file in Juvin's public code for each of Juvin's own frames. It never carries your email, a prompt or a rewrite, file names or paths from your computer, your name, or anything else that identifies you. Crash reports are on by default; the setup wizard shows the choice first, and you can turn them off at any time in [Privacy and data](Settings#privacy-and-data).
