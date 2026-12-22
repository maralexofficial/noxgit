# Notifications

I will start with the honest part, because it shapes everything else: NoxGit has no push server. Notifications are created locally on your device after a background sync. That means they are private by design — nothing about your GitHub activity passes through a server of mine — but it also means they arrive at sync time, not the second something happens on GitHub. I chose that trade-off deliberately, and this page explains how to tune it so it works well for you.

**How syncing works.** In the background, NoxGit checks for new items at the interval you set. The shortest interval is 15 minutes; you can choose longer ones if you prefer a quieter phone and less battery use. When a sync finds new items that are allowed to notify you, the app posts a local notification on the device. If you set syncing to manual, there are no background reports at all — the app only fetches when you open it and refresh yourself. Manual is the right choice if you want complete silence, but then please don't be surprised that nothing arrives while the app is closed.

**Global rules first.** Under Settings → Notifications you set the rules that apply everywhere: which repositories may notify you, which kinds of events may notify you, and your quiet hours. Quiet hours are exactly what they sound like — during them, NoxGit stays silent even if a sync finds something new. My own setup is simple: quiet hours overnight, because a failed check at 3 a.m. has never once needed me awake.

**Then per column.** Every column also has its own notification setting with three choices: **Global** (follow the global rules), **Always on** (this column may always notify you), or **Off** (this column never notifies you). This is where the column idea pays off a second time. My notifications column follows the global rules, one column for a project I actively watch is set to Always on, and a broad activity column that I only browse when I feel like it is Off. Same app, three very different levels of noise, decided by me per column.

**My recommended order.** First set quiet hours, then decide which repositories and event types may notify you globally, and only then go column by column and switch the few that deserve Always on or Off. If everything is Always on, you have rebuilt the noisy feed I wanted to escape.

**Honest limits.** With a 15-minute minimum interval, a notification can be up to that interval late, and longer if Android defers background work to save battery. There is no way around that without a push server, and I would rather explain the limit than promise real-time alerts I cannot deliver. If you need instant alerts for one critical repository, combine NoxGit with GitHub's own notifications for that single case and let NoxGit handle everything else calmly.

[← Overview](README.md)
