I have decided to tag another release of Gram, this time mostly with bug fixes
except for one very visible new feature: Smooth cursor movement. It's opt-in, of
course, and maybe a bit of an acquired taste. But I kind of like it.

(there is also support for a couple of new formats and some UI cleanup, besides
the bug fixes).

I have also made some changes that aren't to the editor itself, directly: I
decided to redo the documentation as an mdbook, to get better support for search
and a sidebar and things like that. More readable text, perhaps.

Maybe some things broke in the documentation move. The list of all actions is
not filled in, for example. It didn't work before either. Let me know if
anything isn't working.

I have also decided to enable donations for Gram. There is a [link to ko-fi](https://ko-fi.com/kristoffer15632) on
the website and on the repository as well. These donations go to me via my
software company, which has been sponsoring development of Gram so far by me
working on Gram while I could be working on other things. But then again, I am
building the tool that I use to develop software in general. Anyway, I don't
expect people who use the editor to feel obliged to donate, and I don't want
anyone to donate to me if it means giving up on other things or not donating to
more worthy causes. Please only donate if you really want to.

Downloads will as usual be available on
[Codeberg](https://codeberg.org/GramEditor/gram/releases/tag/3.6.1).

Cheers,

*@krig*

## [3.6.1] - 2026-11-29

## Fixed

- Fix some build issues with 3.6.0

## [3.6.0] - 2026-11-29

## Added

- Add native SuperHTML support (#746) (#749) by @cyexclam
- Docs: Using xmllint as XML formatter (#634) (#697) by @zetashift
- Add smooth cursor animation (#722) #(731) by @pigeoneer and @krig
- Open a file path in the terminal in the default app with ctrl-alt-click (cmd-alt-click on macOS) by @gahooa

## Fixed

- Second attempt to fix doubled arrays (#738)
- Register KillRingCopy as an action (#745)
- Cleaned up X11 clipboard implementation somewhat (#733) (#750) by @palant
- Drain buffered X11 events after foreground work (zed#62081) (#752) by @wrongsell
- Make the onboarding screen clearer (impl. #260) (#757) by @alex3236
- Use DelayMs controls more consistently in settings (#763) by @ePirat
- Paste from primary selection where appropriate (Linux/FreeBSD) (#773) by @gahooa
- Make context menu entries consistent (#778) by @gahooa
- Update Windows app-icon and app-icon-dev (#774) by @malgreen
- Fix Typst export and watch tasks (#755) by @alex3236
- Fix failed to load env variables on Windows (zed#51787) (#776) by @ognevny
- Fix Windows shell detection for uppercase executable names (zed#66387) (#772) by @ognevny
- Improve startup time by using cosmic-text font cache