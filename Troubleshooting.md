# Troubleshooting

### Windows says "Windows protected your PC" when I install

The installer is not code-signed yet. Click **More info › Run anyway**. See [[Install and update|Install-and-update]].

### PrintScreen opens the Windows Snipping Tool instead of SnapMark

SnapMark takes PrintScreen while it is running. If Snipping Tool still opens, check that SnapMark is running (its icon is in the tray), or choose another key in **Settings › Hotkeys**. You can also turn off **Windows Settings › Accessibility › Keyboard › Use the Print screen key to open screen capture**.

### SnapMark didn't start after I restarted the PC

Check **Settings › General › Start SnapMark when I sign in** is on. Since 2.15.2 it starts from its own sign-in task, so other startup apps can't block it. If you're on an older version, update (**Settings › About › Check for updates**).

To check the task: open **Task Scheduler** and look for `SnapMark - <your user name>` in the Task Scheduler Library.

### Installed apps shows an old version

Quick updates only replace SnapMark's code, and before 2.15.3 Windows' Installed apps list kept the version first installed. From 2.15.3 SnapMark corrects it a few seconds after it starts. **Settings › About** always shows the version that is really running.

### A hotkey does nothing

Another app may have taken the same keys. Pick a different combination in **Settings › Hotkeys**; SnapMark warns you if it can't register one.

### Remove background is slow or fails the first time

The first use downloads the AI model (about 200 MB) after you agree. A slow or blocked connection (for example a company proxy) can stop it; try again later. Once downloaded it works offline. On PCs without a suitable graphics card it runs on the processor and takes longer.

### The saved picture has a white background instead of transparent

JPG can't store transparency. Save as **PNG** or **WebP**.

### Grab text finds nothing

Grab text uses Windows' built-in OCR, which needs an OCR language installed (usually your Windows display language). Add one in **Windows Settings › Time & language › Language & region**. Very small or low-contrast text may not be read.

### Where are my captures?

`Pictures\SnapMark`. The tray menu has **Open captures folder**, and SnapForge shows the newest ones in the strip at the bottom.

### Still stuck?

[Open an issue](https://github.com/mneyshtadt-stack/SnapMark/issues/new?labels=bug) with your SnapMark version (Settings › About), your Windows version and the steps that cause the problem. Please don't attach screenshots with private information.
