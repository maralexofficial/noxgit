# Sign-in

Signing in should be the least interesting part of using NoxGit, so I made it click-only. There is no device code to read off one screen and type into another, and no password field inside the app. Here is exactly what happens, and what happens with your data along the way.

**The normal way, step by step.** Open NoxGit and tap the sign-in button. Your browser opens GitHub's own sign-in and authorization page — that page is GitHub's, not mine, and your GitHub password only ever goes to GitHub. Confirm the authorization there. The browser then hands you back to NoxGit, and you are signed in. That's it; if it took you more than a few taps, something went wrong and [Troubleshooting](troubleshooting.md) is the right page.

**Why there is a broker at all.** GitHub's OAuth flow needs a secret that must never ship inside an app anyone can download. So a small broker service of mine holds that secret on the server side and helps complete the sign-in handshake. I want to be precise about its role: the broker stores no tokens. It helps you sign in, and then it is out of the picture. Your token ends up on your device, encrypted with the Android Keystore, and the app talks to GitHub from your phone. The broker also logs almost nothing — method, path and status only, no IP address and no tokens. [Privacy](privacy.md) goes into that in more detail.

**Your session stays yours.** This is a rule I set for myself early and have kept: your session is never deleted automatically. NoxGit does not silently sign you out after an update, after a quiet week, or because some timer ran out. You are signed out when *you* sign out, and not before. If a token ever stops working — for example because access was revoked on GitHub's side — the app tells you honestly instead of pretending everything is fine, and signing in once more fixes it.

**The token fallback.** If you prefer not to use the browser flow, or if your setup needs it, you can store your own GitHub token in Settings instead. I keep this option because some people simply trust a token they created themselves more than any sign-in flow, and that is a fair position. Either way, the token is kept encrypted on the device; it is not sent to me and it does not appear in diagnostics logs.

**My tip.** Use the click-only sign-in first. It is the path I test most, it needs no token management on your side, and you can revoke NoxGit's access on GitHub at any time if you ever want to. Keep the token fallback for the cases where the browser flow genuinely doesn't fit your setup.

**Honest limit.** Because the broker is part of the sign-in, signing in needs my broker to be reachable at that moment. Day-to-day use does not: once you are signed in, the app works directly with GitHub from your device.

[← Overview](README.md)
