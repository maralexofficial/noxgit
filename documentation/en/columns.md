# Columns

Columns are the heart of NoxGit, and the reason I built the app at all. Instead of one mixed feed, you decide what you follow and how it is grouped. This page explains creating a column step by step, filtering it down to what matters, swiping items away, and getting things back out of the trash.

## What a column can show

When you create a column, you first choose what kind of content it holds. The types I offer are: **notifications**, **activity**, **issues & PRs**, **people**, **repositories**, **saved** items, your **archive**, **searches** you want to keep an eye on, and **trending**. Each type answers a different question. Notifications ask "what needs me?", activity asks "what happened?", a searches column asks "what is new for this topic?", and trending is the one column I allow myself just for curiosity.

## Creating a column, step by step

1. Start creating a new column from the columns area.
2. Pick the column type from the list above. Take a second here — the type decides which filters you get later.
3. Give the column a name you will still understand in three months. I name mine after the question they answer, not after the type: "Needs me" beats "Notifications 2".
4. Choose a colour. This sounds cosmetic, but on a small screen colour is how I find the right column without reading every title.
5. Set the filters described below, then save.

One guardrail I built in on purpose: an exact duplicate column is blocked. If a column with the same type and the same filters already exists, NoxGit will not let you create a second identical one. That saves you from the slow clutter of near-identical columns — if you truly want a variant, change at least one filter and it becomes a genuinely different column.

Afterwards you can rename and recolour a column at any time, and reorder your columns by dragging them into the sequence that matches your day. I keep "needs me" first and curiosity last; your order should serve your habits, not mine.

## Filtering: the sidebar and quick filters

Open a column's filter sidebar to narrow what it shows. On top of the detailed filters there are quick filters for the questions I ask most often: **today**, **this week**, **only mine**, and **with comments**. I want to be honest about availability: a quick filter only appears where it honestly applies to that column type. "With comments" makes sense for issues and pull requests; it would be a lie on a trending column, so you won't find it there. If a filter you expect is missing, that is usually why — not a bug, but me refusing to offer a switch that does nothing.

Two filter fields deserve a closer look. For **repository** and **author**, you don't type free text and hope: start typing and NoxGit suggests matches via autocomplete, which you add as chips. Several chips in one field work as OR — a column with two repository chips shows items from either repository. That is how I build one column for a handful of projects I maintain together, instead of one column per project. Keyword tags can narrow a column further when repository and author alone are still too broad.

My tip: filter in small steps and look at the result after each one. A column that suddenly shows nothing is almost always one filter too many, and stepping back one change is easier than rebuilding from scratch.

## Swiping: read, archive, trash

In a column list you can swipe an item to deal with it quickly: mark it read (or unread again), move it to the archive, or send it to the trash. Which swipe does what is separately configurable under Settings → Swipe, because everyone has different muscle memory — I won't force mine on you. Set it up once the way your thumb expects, and tidying a column becomes a few calm swipes instead of a chore.

## The trash: nothing vanishes by accident

Deleting is deliberately gentle in NoxGit. Deleted items go to the trash, and the trash is organised as a category grid — separated by type, so notifications, issues, and other categories don't end up in one mixed pile. Open the trash, pick the category, and you can restore items you threw away too eagerly. Only permanent deletion is final, and it always asks for confirmation first. There is no swipe, tap, or tidy-up action that permanently destroys something without that confirmation step. I built it that way because I have deleted the wrong thing on a phone myself, and I never want NoxGit to punish a slip of the thumb.

## Notifications per column

Each column also carries its own notification setting — Global, Always on, or Off — so a quiet browsing column never buzzes you while an important one always may. That interplay with the global rules and quiet hours is explained in [Notifications](notifications.md).

## Honest limits

Columns show what GitHub gives the app; a column cannot invent data GitHub doesn't provide, and some filters simply don't exist for some types, as described above. And because syncing is local and interval-based, a column is only as fresh as your last sync. Within those limits, though, the arrangement is entirely yours — which is the whole point.

[← Overview](README.md)
