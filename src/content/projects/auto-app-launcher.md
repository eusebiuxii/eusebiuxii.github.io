---
title: Auto App Launcher
description: A GNOME extension that opens a set of apps from Quick Settings and puts each window on the right screen, workspace and position.
date: 2026-12-24
tags: [gnome, javascript, gjs, linux, extension]
repo: https://github.com/eusebiuxii/auto-app-launcher
aiAssisted: true
---

## Idea & introduction

Sitting down to game meant opening the same apps every time and dragging them
into place: Steam maximized on the main screen, with Discord and a browser on
the second. Auto App Launcher saves that arrangement as a launcher, and one
click in Quick Settings opens everything and puts each window where it belongs.

It works well alongside [Setup Switcher](/projects/setup-switcher): one sets up
the screens and audio, the other fills them with the right apps.

## Technologies used

- Written in JavaScript (ES modules) for GJS, targeting GNOME 47 to 51
- Mutter's window APIs to move, resize, maximize and fullscreen windows
- GTK 4 and libadwaita for the settings window
- GSettings to store the launchers

## Notable features

- **Save what's open:** arrange your apps, then save them all as a launcher
  from Quick Settings or the settings window.
- **Build one by hand:** add apps one at a time and pick the screen
  (primary, secondary or a specific monitor), workspace and window state
  (maximized, fullscreen or an exact size and position) for each. An app can
  also have a custom launch command.
- **Running apps are reused:** apps that are already open have their window
  moved into place instead of being launched again.
- **Missing screens:** if a saved screen isn't connected, its windows go to
  the primary or secondary screen instead.

## Challenges

Many apps restore their own size and position a moment after their window
appears, which undoes the placement. The extension places each window again a
few times shortly after it opens, then checks once more and corrects anything
that drifted.

Web apps installed from Chromium-based browsers were the other problem. GNOME
often files their windows under the browser itself, so the extension matches
them to the right web app using the ID in the window's class.

## Files

The code is available in a
[GitHub repository](https://github.com/eusebiuxii/auto-app-launcher). With the
repository cloned, it installs with:

```bash
make install
# log out and back in, then:
make enable
```
