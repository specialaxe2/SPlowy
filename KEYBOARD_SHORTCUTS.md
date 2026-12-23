# SPlowy keyboard shortcuts (Windows)

Keyboard shortcuts apply to the **Windows PC** version (0.2.0, build 7).
Android uses touch controls and the system media buttons; it has no keyboard
shortcut screen.

Every shortcut below is the default in version 0.2.0 (build 7). All of them can
be changed in **Settings → Keyboard shortcuts** (or **Ctrl + /**).

Shortcuts work only while SPlowy has focus. None of them is registered
system-wide, so SPlowy never takes a key from another application.

## Playback

| Action | Default shortcut |
| --- | --- |
| Play / Pause | **Space** |
| Next track | **Ctrl + Right** |
| Previous track | **Ctrl + Left** |
| Volume up | **Ctrl + Up** |
| Volume down | **Ctrl + Down** |
| Mute / Unmute | **Ctrl + M** |
| Restart current track | **Ctrl + R** |

## Queue

| Action | Default shortcut |
| --- | --- |
| Open queue | **Ctrl + Q** |

## Navigation

| Action | Default shortcut |
| --- | --- |
| Home | **Ctrl + 1** |
| Search | **Ctrl + 2** |
| Library | **Ctrl + 3** |
| Playlists | **Ctrl + 4** |
| Settings | **Ctrl + 5** |
| Go back | **Alt + Left** |
| Focus search bar | **Ctrl + F** |

## Library

| Action | Default shortcut |
| --- | --- |
| Select all songs | **Ctrl + A** |
| Refresh library | **F5** |

## Player interface

| Action | Default shortcut |
| --- | --- |
| Toggle fullscreen player | **F11** |
| Exit fullscreen | **Esc** |
| Close dialog | **Esc** |

The two **Esc** actions share a key on purpose: a dialog and the fullscreen player
are never both the thing Esc should close.

## Audio and playback modes

| Action | Default shortcut |
| --- | --- |
| Toggle shuffle | **Ctrl + Shift + S** |
| Cycle repeat mode | **Ctrl + Shift + R** |
| Toggle gapless playback | **Ctrl + Shift + G** |
| Toggle equalizer | **Ctrl + Shift + E** |
| Open equalizer settings | **Ctrl + E** |
| Toggle crossfade | **Ctrl + Shift + C** |

## General

| Action | Default shortcut |
| --- | --- |
| Open keyboard shortcuts | **Ctrl + /** |
| Quit SPlowy | **Ctrl + W** |

## Changing a shortcut

1. Open **Settings → Keyboard shortcuts**.
2. Find the action, by scrolling or by searching for its name, category or key.
3. Select the row. A recorder opens.
4. Press the key combination you want.
5. Select **Save**.

The recorder accepts a key on its own only for keys that are safe alone:
Space, Esc, Tab, Backspace, Enter and the navigation keys. Other actions need at
least one modifier, so ordinary typing cannot trigger them.

## Conflicts

If the key you choose is already used by another action, SPlowy tells you which
one and does not apply the change. A banner at the top of the page lists every
current conflict. The two Esc actions are the only pair allowed to share a key.

## Resetting

* **Reset a single action** with the reset button on its row.
* **Reset everything** with **Reset all** at the top right, then confirm.

Stored shortcuts are saved in the library database, so they survive a restart, an
update and a reinstall.

## While you type

In a text field, keys that the field needs stay with the field: Space, Ctrl + A,
the arrow combinations for moving the cursor, and typing itself. Actions that
make sense anywhere — opening the queue, changing pages, focusing search,
refreshing — still work.

## Related documents

* [USER_MANUAL.md](USER_MANUAL.md)
* [FEATURES.md](FEATURES.md)
