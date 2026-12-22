# Troubleshooting

Something not behaving? Before you assume the worst, walk through the cases below — most of them are the honest limits of the design showing up in disguise, and the rest I genuinely want to hear about. I would rather fix a real bug than have you quietly work around it.

**"Offline" hint although you are online.** Give it a moment and sync again; a connection that just came back sometimes needs a second try. If the hint stays, open the diagnostics log under Settings → Advanced and see whether it shows repeated failures. If it does, that log is exactly what helps me — see the bug-report steps below.

**Sign-in seems expired.** Your session is never deleted automatically, so first check whether access was revoked on GitHub's side or your token was replaced — both look like an expired sign-in from the app's point of view. Signing in once more through the click-only flow fixes it in almost every case. If sign-in itself fails, check that the browser completed GitHub's authorization and handed you back to the app; an interrupted browser step is the usual culprit.

**No notifications arriving.** Work through the chain in order: Is syncing set to manual? Then there are no background reports by design. Is the interval long, or are quiet hours active? Is the column set to Off, or do the global repository/event rules exclude what you are waiting for? And remember the design limit: with a minimum 15-minute interval and no push server, notifications follow the sync, so "not instant" is expected behaviour, not a fault. [Notifications](notifications.md) explains each switch.

**A column is empty or a filter is missing.** An empty column is usually one filter too many — remove the last filter you added and look again. A missing quick filter (today, this week, only mine, with comments) usually means it doesn't honestly apply to that column type. And if creating a column is refused, check whether an identical column already exists: exact duplicates are blocked on purpose. [Columns](columns.md) has the details.

**Code search doesn't find a file.** Search covers indexed files only. If the file exists but isn't indexed, browse the folders instead — the file is not gone, it is just not in the index. Similarly, a file over 1 MB gets no preview; that message is the app protecting your phone from rendering something huge, not an error.

**Update check finds nothing.** Check your channel first: on the default stable channel, dev prereleases are correctly not offered. If you are on stable and the [latest release](https://github.com/maralexofficial/noxgit/releases/latest) is newer than your version, try the check again while online — an offline check proves nothing. [Updates](updates.md) covers Obtainium and manual installs as alternatives.

**Reporting a bug so I can actually fix it.** Tell me: what you did, step by step; what you expected; what happened instead; and your NoxGit version from Settings → About NoxGit. If you are comfortable with it, attach the diagnostics log from Settings → Advanced — it contains no tokens, and you share it yourself, nothing is sent automatically. Send it to [noxgit@maralex.xyz](mailto:noxgit@maralex.xyz) or open an issue in this repository. Please don't paste tokens or private repository contents into a public issue.

Thank you for reporting things instead of just uninstalling. Every precise report makes the next version better for everyone, including me.

[← Overview](README.md)
