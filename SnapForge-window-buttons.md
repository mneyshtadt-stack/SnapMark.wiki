<p align="center"><img src="https://raw.githubusercontent.com/mneyshtadt-stack/SnapMark/main/docs/snapforge-editor.png" width="820" alt="SnapForge: top bar, tool rail on the left, zoom bar under the picture, right panel"></p>

The tools are on [[SnapForge tools\|SnapForge-tool-buttons]], the whole-picture commands on [[SnapForge Image tab\|SnapForge-Image-tab-buttons]].

## Top bar

| Button | Tooltip | What it does |
|---|---|---|
| **File** | New, open, save and print | Opens the File menu (below) |
| File name and status | | The open file's name (*Untitled* for a new picture) and its save state. Point at it for the full path |
| **Find a feature…** (search field; a magnifier in a narrow window) | Type what you want to do · Ctrl+F | Type a word such as *background* or *text*. Pick a result (or arrows and Enter): SnapForge opens that tool or tab and flashes the button. Commands such as Open, Print and Gridlines run straight away. Esc closes the list (2.15.5) |
| Undo | Undo · Ctrl+Z | Undoes the last change. Greyed out when there is nothing to undo |
| Redo | Redo · Ctrl+Y | Redoes what you undid |
| **Save** | Save over the file · Ctrl+S | Saves over the open file. Greyed out when nothing changed. Not shown for captures, which save by themselves |
| **Save as…** | Save as PNG, JPG, WebP or SnapForge project · Ctrl+Shift+S | Saves a copy in the format you choose. `.snapforge` keeps every mark editable |
| Pin | Pin to screen – keeps the picture above other windows | Pins the picture as it looks now, marks included |
| **Drag** | Drag the picture into a chat, mail or folder | Drag this handle into another app to drop the finished picture there |
| **Copy image** | Copy image · Ctrl+C | Copies the finished picture to the clipboard |
| **?** | Help: the … tool, every button explained (opens the SnapMark wiki) · F1 | Opens this wiki at the current tool's section, or at the Image tab page when that tab is open (2.15.4) |

## File menu

| Item | Key | What it does |
|---|---|---|
| **New** | Ctrl+N | Starts a blank white picture, 800 × 600 |
| **Open…** | Ctrl+O | Opens a PNG, JPG, BMP, GIF, WebP or `.snapforge` file. You can also drag a file onto the window |
| **Save** | Ctrl+S | Saves over the open file (greyed out when nothing changed) |
| **Save as…** | Ctrl+Shift+S | Saves as PNG, JPG, WebP or `.snapforge` |
| **Print…** | Ctrl+P | Opens the print preview: paper, orientation, fit or scale, margins, copies on one page; then Print… |
| **Open captures folder** | | Opens `Pictures\SnapMark` |
| **Settings…** | | Opens SnapMark's Settings |

## Tool rail (left)

One button per tool, in four groups separated by lines: select · draw · hide or emphasize · edit. The current tool is highlighted. Each tooltip shows the tool's name and key.

| Action | What it does |
|---|---|
| Click a tool | Switches to it. Its settings appear in the Tool tab |
| Drag a tool up or down | Reorders the rail. The order is remembered |
| Right-click the rail › **Reset toolbar order** | Puts the tools back in the original order |

The rail adapts to the window height: tall windows show icons with names, shorter ones icons only, and very short ones two columns.

## Canvas

| Action | What it does |
|---|---|
| Use the current tool | Draws on the picture |
| Ctrl+mouse wheel | Zooms |
| Right-click | Opens the picture menu, or the object menu when you right-click a mark (below) |
| Drag a picture file onto it | Opens that file |

## Zoom bar (under the picture)

| Button | Tooltip | What it does |
|---|---|---|
| Recent captures | Show / Hide recent captures | Shows or hides the strip of recent captures at the bottom |
| − | Zoom out · Ctrl+− | Zooms out a step |
| **100%** (the zoom level) | Zoom presets · Ctrl+1 actual size | Opens a list: 25% to 400%, then **Fit width**, **Fit page** (PDFs), **Actual size** and **Fit** (**Whole document** for a PDF) |
| + | Zoom in · Ctrl+= | Zooms in a step |
| **Fit** | Fit to window · Ctrl+0 | Fits the whole picture in the window |
| **Fit width** (PDFs) | Fit the page width | Shown instead of Fit for a PDF: the pages fill the window's width |
| ‹ **Page 2 of 4** › (PDFs) | Previous page · Page Up / Next page · Page Down | Shows the page in view and goes to the previous or next page |
| Gridlines | Show / Hide gridlines · Ctrl+G | Shows a grid over the picture to line things up. It is never saved |
| Size | | The picture's size in pixels (hidden when the window is narrow) |
| Bin | Delete this picture · Ctrl+A, Del | Moves the open picture to the Recycle Bin, after asking, and opens the next one. Greyed out for PDFs, projects and pictures that aren't in the strip's folder |

## Recent captures strip

Your newest captures, with the time (today), *Yesterday*, or the date under each.

Open a picture from another folder (for example **Open with › SnapForge** in Downloads, **File › Open**, or a dropped file) and the strip shows all that folder's PNG and JPG pictures instead, in name order as File Explorer lists them, with the folder's name at the left (2.15.15; all of them in name order since 2.15.17). Their thumbnails fill in after the picture shows. The next capture switches it back to your captures.

| Action | Key | What it does |
|---|---|---|
| Click a capture | | Opens it here |
| Ctrl+click | | Adds it to a selection of several |
| Right-click › **Open here** | Enter | Opens it in this window |
| Right-click › **Open in new window** | Ctrl+O | Opens it in a second SnapForge window |
| Right-click › **Copy image** | Ctrl+C | Copies it |
| Right-click › **Show in folder** | Ctrl+E | Shows the file in File Explorer |
| **X** in a capture's corner (on hover) | | Moves it (or all selected) to the Recycle Bin, after asking |
| Right-click › **Delete** / **Delete N captures** | Del | Moves it (or all selected) to the Recycle Bin |
| Ctrl+A in the strip | | Selects all captures |
| Esc in the strip | | Clears the selection |

## Right-click menus

### On the picture

| Item | Key | What it does |
|---|---|---|
| **Cut** | Ctrl+X | Copies the picture and leaves a white one of the same size (Undo brings it back) |
| **Copy image** | Ctrl+C | Copies the finished picture |
| **Paste** | Ctrl+V | Pastes marks you copied, or replaces the picture with one copied from another app (greyed out when the clipboard is empty) |
| **Select all** | Ctrl+A | Selects every mark and the picture |
| **Save** | Ctrl+S | Saves |
| **Save as…** | Ctrl+Shift+S | Saves a copy |
| **Print…** | Ctrl+P | Opens the print preview |
| **Pin to screen** | | Pins the picture |
| **Set as desktop background** | | Makes the picture your Windows wallpaper |
| **Grab text from image** | | Reads all text in the picture (OCR) and copies it |
| **Redact private details** | | Finds emails, phone numbers, IP addresses, card numbers and keys and covers them |
| **Delete** | | Moves the picture to the Recycle Bin, after asking, and opens the next one |

### On a mark (object)

| Item | Key | What it does |
|---|---|---|
| **Cut** | Ctrl+X | Copies the selected marks and removes them |
| **Copy** | Ctrl+C | Copies the selected marks |
| **Duplicate** | Ctrl+D | Makes a copy next to them |
| **Delete** | Del | Removes them |
| **Bring to front** | Ctrl+Shift+] | Puts them above all other marks |
| **Send to back** | Ctrl+Shift+[ | Puts them below all other marks |
| **Paste** | Ctrl+V | Pastes copied marks |
| **Select all** | Ctrl+A | Selects every mark |

All menus close with Esc or a click elsewhere.

## Messages

Short messages appear at the bottom of the picture, for example *Copied* or *Moved to the Recycle Bin*. Some have an **Undo** button that reverses the action straight away.
