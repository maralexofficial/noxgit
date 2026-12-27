![NoxGit](https://cdn.maralexno.de/noxgit/media/logos/noxgit-logo-transparent-on-dark-1024.png)

# NoxGit

NoxGit is a fast, column-based GitHub client for Android. Instead of
jumping between separate screens, your GitHub activity lives in
swipeable columns — notifications, activity, issues and pull
requests, repositories, people, saved searches and trending projects,
each with its own filters.

## Features

- **Columns for everything:** notifications, activity,
  issues/pull requests, people, repositories, saved items, archive,
  saved searches and trending repositories
- **Per-column filters:** quick filters, repository and author
  autocomplete with removable chips, saved searches
- **Inbox zero workflow:** swipe to mark read or archive, with
  configurable swipe directions
- **Repository browser and editor:** browse files, edit and commit,
  create, rename, move, copy and delete files and folders, bulk
  actions, repository settings
- **Bookmarks, tags and trash:** save items for later, keyword rules
  with automatic tag badges, and a trash with restore for every item
  type
- **Background sync and notifications:** local notifications per
  column, watched repository and event type, with quiet hours
  (Android minimum interval: 15 minutes; no server push)
- **Offline-friendly:** local cache, clear offline state, network
  actions disabled while offline
- **Sign-in:** GitHub OAuth in the browser, or a fine-grained token
  as fallback; credentials stay encrypted in the Android Keystore
  on your device
- **Updates:** in-app update check against this repository's
  releases, with SHA-256 verification before installation

## Installation

Download the APK from the
[latest release](https://github.com/maralexofficial/noxgit/releases)
and install it on Android 8.0 or newer. No account is needed beyond
your GitHub account. Updates can also be managed with Obtainium.

## Documentation

User documentation in German and English lives in
[`documentation/`](documentation/README.md): getting started,
sign-in, columns, notifications, files and editor, updates,
settings, privacy and troubleshooting.

## Privacy

NoxGit stores your data locally on your device. There is no NoxGit
account and no tracking. Sign-in uses a small OAuth broker that only
exchanges the GitHub authorization code; it stores no tokens.
Details: [Datenschutz](https://maralex.xyz/datenschutz) ·
[Privacy](https://maralex.xyz/privacy) ·
[Impressum](https://maralex.xyz/impressum) ·
[Imprint](https://maralex.xyz/imprint)

## Support

Questions or bugs? Open an
[issue](https://github.com/maralexofficial/noxgit/issues) or write to
noxgit@maralex.xyz.

## How NoxGit was built

NoxGit was developed with AI assistance (Muse by Meta).
The idea, product decisions, design and testing are mine —
I defined every feature, reviewed the results on my phone
and decided what ships. The AI wrote code under my direction,
with automated tests and audits for every change.

No code was taken from DevHub or any other app — NoxGit is a
clean-room build inspired by the multi-column concept.

## License

NoxGit is free to use. The source code is not public; copying,
modifying, decompiling, redistributing or selling the app is not
permitted.
