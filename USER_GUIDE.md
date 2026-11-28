# User guide

🌐 English · [Italiano](it/USER_GUIDE.md)

[Index](README.md) · [Installation](INSTALLATION.md) · [First setup](QUICK_START.md) · **User guide** · [Update](FIRMWARE_UPDATE.md) · [Recovery](RECOVERY.md)

---

GP-TouchX always shows what Gig Performer reports as active. When you tap a control, the display updates as soon as Gig Performer confirms the change.

**Screens:** [Rack](#rack-view) · [Song](#song-view) · [Song info](#song-info) · [Hub](#hub) · [Lists](#lists) · [Song search](#song-search) · [Control](#control) · [Set BPM](#set-bpm)

## Common elements

At the top of the RACK and SONG views:

- **RACK** and **SONG** switch between the two views and bring Gig Performer to the matching view. The active view has full-brightness text; the other one is dimmed.
- **Wi-Fi icon:** connection status (grey: no computer; orange: computer connected; green: Gig Performer connected).
- **Firmware version**, under the Wi-Fi icon.

At the bottom:

- **PLAY / STOP** starts or stops playback.
- **HUB** opens the list selection.
- **CTRL** opens tempo, Transpose and snapshot controls.

Names that are too long scroll automatically. Under each name you see its position in the list, for example `#2`. If a value is not available, `Unavailable` or `N/A` is shown.

## Rack view

![RACK view](images/rack.png)

- **Large name:** active Rackspace. The **‹** and **›** arrows on the sides step to the previous or next Rackspace.
- **Smaller name:** active Variation. The arrows on the sides step to the previous or next Variation.

## Song view

![SONG view](images/song.png)

- **At the top, in orange:** current Setlist.
- **Large name:** active Song, with arrows for the previous or next Song. Tap the name to open [Song info](#song-info).
- **Smaller name:** active Song Part, with arrows for the previous or next Part.

## Song info

![Song info](images/song-info.png)

Shows the data of the active Song received from Gig Performer: artist, key, Transpose, BPM and time signature. **CLOSE** closes the window.

## HUB

![HUB](images/hub.png)

Choose the list to open: **SETLIST**, **SONG**, **RACKSPACE** or **VARIATION**. **BACK** returns to the view you came from.

## Lists

| Setlist | Song | Rackspace | Variation |
|:---:|:---:|:---:|:---:|
| ![Setlist list](images/list-setlist.png) | ![Song list](images/list.png) | ![Rackspace list](images/list-rackspace.png) | ![Variation list](images/list-variation.png) |

- Drag vertically to scroll: scrolling does not change anything in Gig Performer.
- **Tap an item** to select it in Gig Performer.
- The item with the **thick border** is the one active in Gig Performer. The **highlighted** item is the one you just tapped, waiting for confirmation.
- When you pick a Rackspace or a Variation, GP-TouchX first switches Gig Performer to the Rackspace view; when you pick a Song, to the Setlist view. The list stays open so you can keep choosing.
- **SETLIST:** all Setlists. Tap one to make it the current Setlist.
- **SONG:** the Songs of the current Setlist.
- **RACKSPACE:** all Rackspaces of the gig.
- **VARIATION:** the Variations of the active Rackspace.
- In the **SONG** list, the **magnifier** at the top opens the [search](#song-search).
- **BACK TO HUB** returns to the HUB.

## Song search

![Song search](images/search.png)

1. Type part of the name on the keyboard: the list is filtered as you type.
2. Tap a result to select that Song in Gig Performer.

Other controls:

- **✕** next to the field clears the text.
- **Keyboard icon** hides or shows the keyboard, to see more results.
- **‹** at the top left returns to the Song list.

The search covers the Songs of the current Setlist.

## CONTROL

![CONTROL](images/control.png)

- **BPM:** the value in the centre is the current tempo. **−** and **+** decrease or increase it by 1 BPM. **TAP** sets the tempo: tap it in time. Tap the value to enter it with the [keypad](#set-bpm).
- **TRANS.:** global Transpose. **−** and **+** lower or raise by one semitone, **RESET** returns to 0.
- **PART SNAPSHOT:** **TAKE** saves the snapshot of the current Part, **CLEAR** deletes it.
- **BACK** returns to the RACK or SONG view.

A short message about the last request sent appears under the buttons.

## Set BPM

![Set BPM](images/set-bpm.png)

1. Enter the value with the keypad (use the dot for decimals).
2. Press **✓** to send it to Gig Performer.

Other controls:

- **CANC** clears the entered value.
- **SYNC** asks Gig Performer for the current tempo.
- **✕** at the top closes the window without changing the tempo.

---

[← First setup](QUICK_START.md) · [Index](README.md) · [Update →](FIRMWARE_UPDATE.md)
