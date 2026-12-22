# Updates

NoxGit is not in an app store, so updates work a little differently than you may be used to — but I have tried to make them boring in the best sense: predictable, verifiable, and always under your control. Nothing installs itself behind your back.

**Where updates come from.** Every version is published as an APK in the releases of this public repository. The [latest release](https://github.com/maralexofficial/noxgit/releases/latest) is always the newest stable version. That page is also where you can read what changed before you install anything, which I recommend — I write the notes for users, not for a changelog robot.

**Updating inside the app.** Go to Settings → About NoxGit and tap Check for updates. NoxGit looks at the releases, and if a newer version exists in your channel, the update screen shows you the download with its progress. Before installation, the app verifies the SHA-256 checksum of the downloaded APK, so a damaged or tampered file does not get installed. Then you tap to install. The first time, Android asks you to allow NoxGit to install updates — that is Android's standard permission for apps installed outside a store, and you grant it once. After that, updating is: check, download, verify, tap, done. Your sign-in, columns and settings stay as they are; an update never signs you out.

**Stable or dev channel.** The default channel is **stable**: you only get finished releases, and for most people that is exactly right. If you want to live closer to my workbench, you can switch to the **dev channel**, which also offers prereleases. My honest advice: stay on stable unless you enjoy testing. Dev builds can contain half-finished ideas, and if you do try one, telling me what broke — via [noxgit@maralex.xyz](mailto:noxgit@maralex.xyz) or an issue — genuinely helps.

**Obtainium or manual installs.** If you already manage your apps with Obtainium, you can add NoxGit there and let Obtainium watch the releases for you. Or skip all automation: download the APK from the releases page yourself and install it manually. All three paths — in-app, Obtainium, manual — install the same APK from the same place. Pick whichever fits how you already run your phone.

**If no update is found.** That usually just means there is no newer release in your selected channel yet. Check which channel you are on before worrying: on stable, a dev prerelease will correctly not be offered to you. And because the check needs the network, a failed check while offline tells you nothing about whether an update exists — try again when you are back online.

**Honest limit.** Without a store, there is no silent background updating. You decide when to check and when to install. I see that as a feature, but it does mean an old version stays old until you act.

[← Overview](README.md)
