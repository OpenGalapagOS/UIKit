# AGENTS.md

Guidance for working in this repository.

## Rules

The rules are those of DSX: read
[`AGENTS.md` on the `develop` branch of `thisisthepy/desktop-subsystem-for-everything`](https://github.com/thisisthepy/desktop-subsystem-for-everything/blob/develop/AGENTS.md)
first, all of it. This file has only what is different here.

Every part of GalapagOS keeps these as well:

- **Nothing of Apple's is in it:** no SDK, no file of macOS or iOS, no font, no SF Symbols. What Apple
  publishes as source is fetched at a pinned version and patched, and is not in the repository.
- **A licence is checked file by file before code is taken over.** It has to fit beside Apache-2.0. Code
  that names no licence is not taken, and neither is Darling's code under the GPL-3.0.
- **It runs inside the guest.** What reaches the computer outside is DSX's work.
- **An app built for macOS or iOS runs unchanged**, so names, symbols and class layouts are the same as
  Apple's, and not only the calls.
- **Nothing is made up.** A function that is not written yet says so, and gives no false answer.

The plan, the requirements and the decisions for all parts are in
[GalapagOS](https://github.com/OpenGalapagOS/GalapagOS/tree/develop), on its `develop` branch. When a change needs
a new decision there, say so in the pull request.

## Branches

`main` and `develop`, and no others that stay. Work happens on `develop`, and `main` gets it through a
pull request.

## What to know before a change

- **Done means:** an iOS app that is not encrypted opens as one window of the computer, without a picture of
  a simulator around it.
- **Review WinObjC before the first line**. If code comes from it, its MIT notice comes
  with it.
- **No AppKit.** The text classes that both have (`NSLayoutManager` and the like) are to be shared with
  AppKit's repository and not written twice. How is settled when this work begins.
- **Nothing from the iOS simulator or an SDK**, neither files nor what was read in them.
- **Versions are pinned in one place for all parts**, `systems/versions.toml` of GalapagOS. To take another
  version of a source, change it there first.
- **Fetched sources and build outputs stay out of git**, in `.scratch/` and `build/`.
- **What belongs here and what does not** is in the README, under "Where it ends". Ask
  before a change that moves that line, because another repository changes with it.
