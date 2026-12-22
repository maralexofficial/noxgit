# Files & editor

Reading GitHub on the phone is easy; changing something usually meant "I'll do it later at my desk" — and later often meant never. The Files area is my answer: your own repositories, browsable and editable, with every change landing as a proper commit. This page goes through it function by function.

## Finding your repository

Tap the folder icon at the bottom to open Files. You see your own repositories; forks carry a badge so you can tell at a glance which ones are forks and which are truly yours. Open a repository and you can navigate its folders, pick the branch you want to work on, and open files to view them — Markdown is rendered, so a README reads like a README and not like raw markup.

Check the branch before you edit. That one glance has saved me more than once: every commit you make from here lands on the branch you selected, so "quick fix on the wrong branch" is a mistake you can simply not make by looking first.

## Searching code

Inside a repository you can search the code to jump straight to the file or line you need instead of tapping through folders. One honest limit, stated plainly: code search covers indexed files only. If a file isn't in GitHub's index, search won't find it even though it exists in the repository — then browsing the folders is the reliable way. I would rather tell you that here than let you conclude a file is missing when it is only unindexed.

## The editor, step by step

1. Navigate to the file and open it.
2. Start editing. While you type, NoxGit autosaves a local draft on your device. If you get interrupted — a call, a tunnel, real life — your work is still there when you come back; the draft is local and is not a commit yet.
3. When the change is ready, save it. Saving creates a commit on the branch you picked. That is the moment it becomes real on GitHub; before that, it exists only as your draft.

My habit: small edits, saved promptly, with the branch checked first. The editor is made for exactly the fixes that used to wait for a desk — a typo, a wrong link, a version number, a paragraph in the docs like the one you are reading.

One more limit to know: files larger than 1 MB get no preview. NoxGit tells you instead of freezing while trying to render something huge on a phone. For files that big, a desktop is honestly the better tool.

## Creating, copying, moving, renaming, deleting

Beyond editing, the file actions cover the everyday housekeeping:

- **Create** a new file in the folder you are in, write its content in the editor, and save — that is one commit.
- **Copy** a file when you need a second one based on the first, instead of retyping it.
- **Move** a file to another folder when the structure changes.
- **Rename** a file in place when only the name is wrong.
- **Delete** a file you no longer need.

Every single one of these actions is exactly one commit. I care about that: your history stays readable, one intention per commit, instead of a trail of half-steps.

## Bulk actions: many files, one commit

When one file at a time would be silly — tidying a folder, moving a batch of files, removing a set of outdated ones — select several files and apply the action as a bulk action. The rule stays the same: the whole bulk action is one commit, not one commit per file. Your history shows one clear change, and undoing it is one clear step.

Bulk delete gets an extra safety net, because it is the one action that can remove a lot at once: NoxGit asks you to type the folder name as a double confirmation before it proceeds. If that feels like friction, it is meant to — thirty seconds of typing is cheap insurance against deleting the wrong folder on a small screen.

## Repository settings

From the Files area you can also reach the settings of the repository you are in, so the small administrative things don't force you back to a browser either. My advice is the same as on desktop: change one thing, check the result, then change the next. Repository settings are powerful precisely because they affect everyone who uses the project, not just your phone.

## Honest limits

Files shows your own repositories — it is a workbench for your projects, not a general editor for every repository on GitHub. Code search only finds indexed files, previews stop above 1 MB, and a commit needs a network connection at save time; drafts keep your work safe locally until then. Within those bounds, though, the loop of find, edit, commit genuinely works from the phone. It is the feature I use most after the columns themselves.

[← Overview](README.md)
