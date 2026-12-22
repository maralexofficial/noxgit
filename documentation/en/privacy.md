# Privacy

I built NoxGit for my own GitHub life first, and I am not interested in my own data wandering around — so the app is designed to keep things on your device wherever that is possible. This page says plainly what stays local, what the one server component does, and where the honest limits are.

**Your token stays on your phone.** After sign-in, your token is stored encrypted with the Android Keystore. It is not sent to me, it does not live on my server, and your session is never deleted automatically — you sign out when you decide to. If you use the token fallback instead, the same applies: your own token, encrypted, on your device.

**Your data stays local.** Cache, drafts from the editor, your columns, filters and settings all live on the device. Notifications are created locally after a background sync; there is no push server that would need to know what happened in your repositories. When NoxGit talks to GitHub, it does so from your phone with your sign-in.

**Diagnostics logs.** The app keeps a diagnostics log on the phone to help find bugs. It contains no tokens. Crucially, it is only ever shared by you: nothing is uploaded automatically, and if I ask for the log in a support exchange, you copy or share it yourself and can look at it first. If you are not comfortable sending it, don't — tell me what you saw instead, and we will work from that.

**The sign-in broker.** The one server piece is the small broker that helps with the click-only OAuth sign-in, because GitHub's OAuth secret must never ship inside an app. The broker stores no tokens. Its logging is deliberately minimal: method, path and status — no IP address, no tokens. It exists to complete the sign-in handshake and then get out of the way; day-to-day use runs between your phone and GitHub.

**Support.** If you write to [noxgit@maralex.xyz](mailto:noxgit@maralex.xyz) or open an issue in this repository, you are sending that message yourself, knowingly — the app sends nothing on its own behalf. Please still be sensible in public issues: describe the bug, but don't paste tokens or private repository contents into a public thread. That caution protects you regardless of which app you use.

**The legal pages.** The binding texts live on my website: [Privacy](https://maralex.xyz/privacy) and [Imprint](https://maralex.xyz/imprint). This page is my plain-language explanation; if the two ever seem to differ, the legal pages are the ones that count, and I would be grateful if you pointed the difference out to me.

**Honest limit.** NoxGit works with GitHub, so your GitHub activity is visible to GitHub under GitHub's own terms — no client app can change that, and I won't pretend otherwise. What I can control is my side: no token storage, no push server, no automatic uploads, minimal broker logs. That is the deal, stated as clearly as I can state it.

[← Overview](README.md)
