# Visual identity

## What it is for

This edition shows the programs in the institution's visual identity: its logo at the top of every program, its colours
on the tabs, icons, buttons and selections, the name of the edition in the status bar and on the start page, and the
logos of RockFace, its seven programs, Mio and the script window in the edition's colours.

## Before you start

* The identity comes with the installers of this edition and is the only one they show.

## Step by step

1. Open any program: the header with the logo and the band is at the top of the window.
2. **View → Dark theme** darkens the window; the header with the logo stays white, the ground the logo is drawn for.

## Options

| Where | What it changes |
|---|---|
| **View → Dark theme** | The light or the dark palette of the edition. |
| The installer of the edition | The identity of the programs. |

## How it works

The installer of the edition carries the institution's logo and the edition's own logos. The identity sets the
palette of the interface (a white window, the institution's colours for actions, the active tab and the selection,
with text kept at a contrast of 4.5:1 or more) and puts a header above the ribbon or the tool bars: the logo on the
left, the program and the open project on the right, and a thin band in the institution's colours. The window and
taskbar icons, the logo of the start page, the buttons that open the programs and the installer's shortcuts use the
edition's logos.

## From a script

```python
print(rf.visual_identity())        # {'current': ..., 'available': [...], 'name': ..., 'edition': ..., 'logos': ...}
rf.logo("atlas", 256)              # the file of Atlas's logo in this edition (a 256-px PNG)
```

## Limits and common problems

* Pictures exported by the programs (figures, reports) keep their own styles; the identity changes the windows only.

## Coverage

O12 (the visual identity of an edition).
