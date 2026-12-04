# Tested games

A game is supported when it is on this list at *Playable* or above (see
`docs/decisions.md`, "compatibility is a list of tested games"). Anything
unlisted is unsupported. No game files live in the repo.

## Levels

| Level | Meaning |
|---|---|
| Measured | Import census taken (`data/census`); never run |
| Loads | PE and its DLLs load, imports bind; stops at the first missing call |
| Boots | Reaches its main window or title screen |
| Menus | Menus and options work; gameplay not checked |
| Playable | A real play session works: video, input and sound |
| Completed | Played through, or every level/feature checked |

## Games

| Game | Level | Cork version | Tester | Date | Notes |
|---|---|---|---|---|---|
| Betrayal in Antara | Measured | | Gorian | 2026-12-01 | 97 KERNEL32 functions imported |
| Diablo | Measured | | Gorian | 2026-12-04 | |

Update the row, never the history: when a game moves up a level, change the
level, version, date and tester. Record what broke in Notes.

## Adding a test

Tester is the tester's git author name (contributor handle), so questions and issues can be traced to them. Not a real name unless that is what their git config says. Cork version is
the commit hash the test ran on. Test with the `.dosz` the game is packed
in, headless via doszer's probe where possible.
