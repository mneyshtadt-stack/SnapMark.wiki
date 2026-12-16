## Floating widget

A small control that stays on top of other windows and always on screen. Choose its style in **Settings › Floating widget**.

### Capture buttons (all styles)

| Button | Tooltip | What it does |
|---|---|---|
| **Capture & edit** | Capture an area or window, then annotate | Opens the capture screen, then opens the capture in SnapForge |
| **Full screen** | Capture this screen, then annotate | Captures the screen the pointer is on and opens it in SnapForge |
| **Capture & copy** | Capture an area or window and copy it, no editor | Opens the capture screen, copies the result, then does what Settings › After each capture says |
| **Last capture** | Open the last capture in SnapForge | Opens your newest capture in SnapForge |
| **Settings** | | Opens the Settings window |
| **Hide widget** | Hide widget (show it again from the tray menu) | Hides the widget. Turn it back on with the **Floating widget** switch in the tray menu |

Tooltips also show each button's hotkey.

**Reorder:** drag a capture button onto another to move it to that place. The first (leftmost) button is the default, the one a click on the round button runs. The order is remembered.

**Position:** drag the widget anywhere; it comes back to that spot after a restart, also when a monitor connects only after you sign in (until then it waits at the nearest edge). Settings › **Reset widget position** puts it back at the default spot.

### Button bar (default style)

Every capture button in one row, plus Settings and Hide widget. Drag the bar to move it.

### Round button

A round SnapMark button.

| Action | What it does |
|---|---|
| Click | Runs the default (first) capture button |
| Point at it | After a moment, opens the menu with all buttons |
| Right-click, or press and hold | Opens the menu straight away |
| Drag | Moves the button |
| Down or Up arrow (when focused) | Opens the menu; arrows move through it, Esc closes it |

### Auto-hide bar

A thin tab at the top edge of the screen. Rest the pointer on it and the button bar slides out; move away and it hides again.

## Tray icon

| Action | What it does |
|---|---|
| Left click | Capture & edit |
| Right click | Opens the menu below |

### Tray menu

| Item | What it does |
|---|---|
| **Capture & edit** | Same as the widget button. Shows its hotkey |
| **Capture & copy** | Same as the widget button. Shows its hotkey |
| **Full screen** | Captures the whole screen. Shows its hotkey |
| **Scrolling capture** | Opens the capture screen in scrolling mode, see [[Capture screen\|Capture-screen-buttons#scrolling-capture]] |
| **Capture in 5 seconds** | Waits 5 seconds, then opens the capture screen. The tray icon's tooltip counts down |
| **Recent captures** | Thumbnails of your newest captures. Click one to open it in SnapForge |
| **Open SnapForge** | Opens SnapForge with your last capture, or a blank picture if there is none |
| **Open image in SnapForge…** | Pick any picture on your PC to edit |
| **Open captures folder** | Opens `Pictures\SnapMark` in File Explorer |
| **Settings…** | Opens Settings |
| **Floating widget** (switch) | Shows or hides the widget |
| **Pause hotkeys** (switch) | Turns SnapMark's hotkeys off so another app can use PrintScreen. Turn it off again to get them back |
| **Update now** / **Check for updates** | Shows Update now when a new version is ready, otherwise checks GitHub for one. When SnapMark has found a newer version (it checks when it starts), the top of the menu says “Version … is available” |
| **Quit SnapMark** | Closes SnapMark, including its tray icon and widget |

The menu works with the keyboard too: arrow keys move, Enter chooses, Esc closes.

Since 2.15.14 SnapMark has one tray icon. To open SnapForge, use **Open SnapForge** in this menu, the widget, or SnapForge's Start menu entry or desktop shortcut.
