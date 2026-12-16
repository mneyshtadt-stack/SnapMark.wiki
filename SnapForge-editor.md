SnapForge is SnapMark's image editor. It opens your captures, and it opens **any picture on your PC** (PNG, JPG, BMP, GIF, WebP), so you can use it as an everyday editor.

**Open it** from its Start menu entry or desktop shortcut, the widget's SnapForge button, the SnapMark tray menu, or by capturing with PrintScreen. Open a file with **File › Open** (Ctrl+O), drag it onto the window, or right-click it in File Explorer › **Open with › SnapForge**. It opens PNG, JPG, BMP, GIF, TIFF, ICO, WebP and PDF files. **File › New** (Ctrl+N) starts a blank canvas.

**View mode (2.15.16).** A picture opened from File Explorer (**Open with › SnapForge**, or a double-click when SnapForge is your picture app) opens for viewing: the picture alone, arrows (or ← →) to step through the pictures of its folder in name order, and the folder along the bottom. The picture shows first; the thumbnails fill in afterwards, so even big camera photos step quickly. Double-click the picture (or a thumbnail along the bottom), press Enter or click **Edit** to mark it up; the **Find a feature** box appears once you edit. To pick a colour from the picture, use the eyedropper at the end of any colour palette (**I**).

<p align="center"><img src="https://raw.githubusercontent.com/mneyshtadt-stack/SnapMark/main/docs/snapforge-editor.png" width="820" alt="SnapForge: tool rail on the left, picture in the middle, tool settings on the right"></p>

## The window

- **Tool rail** (left): the tools, grouped. Drag a tool up or down to reorder it. It shows icons with names, icons only, or two columns, depending on the window height.
- **Canvas** (middle): the picture. Ctrl+wheel or Ctrl+plus/minus zooms.
- **Right panel** with two tabs: **Tool** shows the current tool's settings and quick styles, **Image** has the whole-picture commands.
- **Bottom bar**: recent captures (hide or show), zoom and the image size in pixels.
- **File menu**: New, Open, Save, Save as, Print, captures folder, Settings.

## Tools

The key for each tool is in its tooltip.

| Tool | Key | What it does |
|---|---|---|
| Select | V | Select, move, resize, rotate and restyle marks |
| Arrow | A | Straight or curved arrows, one or two heads, dashed or dotted, shadow |
| Text | T | Text in any font, bold, italic, underline, strikethrough, outline and shadow |
| Callout | C | Text bubble with a pointer: rounded, rectangle, oval, cloud, thought, line |
| Shape | R | Rectangle, rounded box, ellipse, line, and 14 more shapes (stars, arrows, heart, lightning…), outline or solid |
| Stamp | K | Check, cross, star, !, ?, heart, warning and more |
| Step | S | Numbered markers that count themselves: 1 2 3, A B C, a b c or I II III |
| Pen | P | Freehand drawing |
| Fill | F | Fill an area of similar colour, as in Paint, or make it transparent |
| Eraser | E | Paint over the picture in white, or erase to transparent |
| Highlight | H | See-through colour over text |
| Redact | B | Hide an area: solid box, pixelate or blur |
| Magnify | M | Show an enlarged copy of a detail (1.5×, 2×, 3×) |
| Spotlight | L | Dim everything except one area |
| Crop | X | Crop, or cut out a strip and join the two sides |
| Measure | U | Distance and width × height in pixels (Shift keeps it straight) |
| Grab text | G | Copy the text in an area (Windows' built-in OCR) |

Each tool remembers its colour, size, opacity and style between sessions. Quick styles in the Tool tab give one-click looks (white-outlined text, solid bubbles, and so on).

## Working with marks

Every mark stays an object until you save a flat picture:

- Click to select; **Shift+click**, drag a box or **Ctrl+A** to select several.
- Drag to move, use the handles to resize, the round handle to rotate (Shift snaps to 15°). Arrow keys nudge.
- **Delete** removes, **Ctrl+C / Ctrl+V / Ctrl+D** copy, paste and duplicate (also between SnapForge windows).
- **Front, Up, Down, Back** (Ctrl+[ and Ctrl+]) change the order.
- Double-click text or a callout to edit it.
- **Ctrl+Z / Ctrl+Y** undo and redo.
- **Ctrl+V** with a picture copied from another app replaces the picture.

## The Image tab

<p align="center"><img src="https://raw.githubusercontent.com/mneyshtadt-stack/SnapMark/main/docs/snapforge-image.png" width="820" alt="The Image tab"></p>

- **Rotate and flip**: 90° left or right, 180°, flip horizontal or vertical.
- **Resize** by percent or pixels, with proportions linked or not.
- **Skew** horizontally and vertically in degrees.
- **Brightness and contrast** with a live preview; Apply merges them in.
- **Remove background** (AI, see below).
- **Border** in any colour and size, and a soft **shadow**.
- **Beautify**: background (gradient or solid), padding, rounded corners and shadow, sized Auto, 16:9 or 1:1. Good for docs and slides.
- **Grab text** from the whole picture.
- **Redact private details**: finds emails, phone numbers, IP addresses, card numbers and keys with OCR and covers them. Always check the result.

## Remove background

**Image › Remove background** cuts out the subject and makes the rest transparent.

- It runs an AI model on your PC; nothing is uploaded.
- The first time, SnapForge asks before downloading the model once (about 200 MB, checked against a fixed hash). After that it works offline.
- It uses the graphics card when it can and falls back to the processor.
- It is one undo step.

Transparent parts show as a checkerboard. Save as **PNG** or **WebP** to keep them; JPG turns them white.

## Saving

- **Captures** save themselves: your edits are kept and stay editable when you reopen the capture.
- **Other pictures**: **Ctrl+S** saves over the file, **Ctrl+Shift+S** saves as PNG, JPG, WebP or `.snapforge`.
- A **PDF** opens with its pages one under another. **Save as › PDF** writes *name (marked up).pdf* with the same pages and page sizes; the pages are pictures, so their text can't be selected. Long PDFs open their first pages (about 14 A4 pages).
- A **`.snapforge` project** keeps every mark editable. Reopen it with File › Open, the recent strip or the tray menu.
- **Ctrl+C** copies the finished picture (or the selected marks), **Ctrl+P** opens the print preview (paper, orientation, fit or scale, margins, several copies on one page), and the picture's right-click menu can set it as your desktop background.
- Closing with unsaved changes asks Save, Don't save or Cancel.
