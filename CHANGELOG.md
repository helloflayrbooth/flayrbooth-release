# FlayrBooth for Windows

## v2.5.3

This hotfix includes the changes from v2.5.2 listed below.

- **Restart to Update** now shows progress while FlayrBooth closes, installs the update and reopens. The PowerShell window stays hidden.
- Setup retries for up to 30 seconds when files are in use and explains what to do if the update still fails.
- Setup can repair recognized installations with missing files or registration and keeps a backup of the previous folder.

### What's New

- **Operator window reworked** into 12 destinations and 32 subtabs. Press Ctrl+K to search pages, subtabs and labelled settings, and Ctrl+5 to jump to GoPro. Settings save per event and failed saves keep your edits in the window.
- **Photoman workflows**: choose Manual Review, Auto Approve or Auto Print before receiving. Auto Print submits copies to the confirmed printers and pauses at a copy limit or on a failed print. New fast-review controls include Follow latest, Advance after review, Quick print single photos, keyboard shortcuts and Trash with undo.
- **Photoman layout preview** shows the selected design with a sample illustration or your own sample photo before the event starts. Choose separate output folders for originals, layouted photos and Trash.
- **Offline sharing setup** checks the LAN reservation and firewall rule, can repair them in one click, and recovers when the share server was loopback-only. The share screen now shows the event name, logo, background and the first shared photo.

### Improvements

- GoPro preview recovers after idle or an interrupted connection, and transfer state clears when a download ends.
- Photoman guides failures with plain instructions for missing folders, full storage and network errors.
- Photoman share links use a dedicated guest page with the event theme.
- Feedback dialog redesigned with the new feedback card.

### Fixes

- Cloud uploads no longer reopen a just-completed upload when a new request arrives during a sync.
- Queued cloud media stays available for later sync even while uploads are switched off.
- Fixed GoPro preview stalls, Wi-Fi join handling, webcam adapter edge cases and local server LAN/firewall access.

**SHA-256:** `35b3d51b6e5a7d6c6df1d6cc8bce5f10b7bf28eff6372d8327fff3b96cf1249e`

## v2.5.2

### What's New

- **Operator window reworked** into 12 destinations and 32 subtabs. Press Ctrl+K to search pages, subtabs and labelled settings, and Ctrl+5 to jump to GoPro. Settings save per event and failed saves keep your edits in the window.
- **Photoman workflows**: choose Manual Review, Auto Approve or Auto Print before receiving. Auto Print submits copies to the confirmed printers and pauses at a copy limit or on a failed print. New fast-review controls include Follow latest, Advance after review, Quick print single photos, keyboard shortcuts and Trash with undo.
- **Photoman layout preview** shows the selected design with a sample illustration or your own sample photo before the event starts. Choose separate output folders for originals, layouted photos and Trash.
- **Offline sharing setup** checks the LAN reservation and firewall rule, can repair them in one click, and recovers when the share server was loopback-only. The share screen now shows the event name, logo, background and the first shared photo.

### Improvements

- GoPro preview recovers after idle or an interrupted connection, and transfer state clears when a download ends.
- Photoman guides failures with plain instructions for missing folders, full storage and network errors.
- Photoman share links use a dedicated guest page with the event theme.
- Feedback dialog redesigned with the new feedback card.

### Fixes

- Cloud uploads no longer reopen a just-completed upload when a new request arrives during a sync.
- Queued cloud media stays available for later sync even while uploads are switched off.
- Fixed GoPro preview stalls, Wi-Fi join handling, webcam adapter edge cases and local server LAN/firewall access.

**SHA-256:** `e9476a5d3ea9dcceb4a5da2597b4bec6228a9c9ec5589edfed5a3afa206db9f7`

## v2.5.1

### What's New

- **Photoman** is a new Operator Window tab for multi-camera events. Receive photos from a source folder or built-in FTP, review arrivals, apply event templates or PNG frames, then approve, print and share QR links from one workspace.
- **Camera settings** let you change ISO, shutter speed, aperture and white balance on a connected DSLR, take a test shot, and save the settings as the event's camera preset.
- **Choose a layout before capture** — when enabled, pick a print layout before photo mode starts and FlayrBooth takes enough shots to fill it.
- **Gallery tools**: mark photos as favorites, search by filename or session, filter by date range, sort and group by session, and step through the preview with previous/next.
- **Print brightness** slider in the printer calibration window adjusts how light or dark prints come out without changing the saved photos.

### Improvements

- Event manager now has search, date filter, sorting and a details panel for editing or duplicating an event.
- Gallery shows print submission counts and photo details, confirms combined sheets before batch printing, and can share only the selected photos.
- Confirmation prompts and results now appear as in-app dialogs and toasts.
- Auto-save on Review saves the session as soon as the review screen opens.
- Prints are queued one at a time per printer, and auto-print waits for a print already in progress.

### Fixes

- DSLR live view now shows the newest frame instead of stalling when the UI is busy.
- GoPro preview keeps working while recording, resolves the model name, and warns when the Windows Firewall rule is missing.
- Printer calibration offsets are no longer rounded away, and the test page is clipped to the inkable area.
- Print retries use the image that was queued instead of the current review screen.

**SHA-256:** `bed207bb386f049038d3eb885129250b40bc9e7ec50c75c5ba83da9be6993e14`

## v2.5.0

### What's New

- **Sony, Nikon and Fujifilm cameras** can now be connected over USB tethering alongside Canon. Each camera brand runs in its own helper process.
- **Manual burst** lets you press the shutter for every photo in a burst. Press Space to fire the shutter from the viewfinder.
- Photo slots in the print designer can **lock their aspect ratio** while resizing.
- Choose the number of print copies when printing from the gallery.

### Improvements

- Open the Windows printer properties dialog from the dashboard.

**SHA-256:** `ab4f409143930ee158fdd6d825abecca6b657393807977bab0f9ebd697a2ca44`

## v2.4.1

### Improvements

- **FlayrBooth Cloud** now shows its own icon in the dashboard and account panel.
- The lens guide now appears only during the countdown and burst pauses.
- **Send Debug** reports include print edge and ticket measurements to help support diagnose borderless print issues.
- The printer calibration test page now has a solid border so unprinted paper is easy to spot.

### Fixes

- Clearing a custom GIF lens cue now works even when event settings cannot be saved, and the selected animation is shown clearly.
- Guests no longer see the review spinner while thumbnails are generated after a capture or retake.

**SHA-256:** `e7f5bd37b59967122d8e2ab1223ced074f3eb7397bd10ae8ecafd61dbab650d7`

## v2.4.0

### Improvements

- **Send Debug** now includes filtered log details by default to help support diagnose problems.
- FlayrBooth checks printer settings less often while you work.

### Fixes

- Borderless prints now match the full-size preview.
- Custom GIF lens cues stay centered on the lens marker and scale with the screen.
- The **Muted** checkbox for the welcome background now appears below the video field.

**SHA-256:** `ca869bf4b3c7193d2f8c8485fe44ddf426c7fa35acb70d0ed37a40a4432b9538`

## v2.3.0

### What's New

- **Second-screen slideshows** let you show event photos on a connected TV or monitor while guests keep using the booth. Enable Sharing Station, choose a display, and preview the slideshow before you start broadcasting.
- **In-app updates** download in the background at startup by default. Once FlayrBooth verifies the installer, choose **Restart & Update** or **Later**. You can also choose **Update now** in Settings.

### Improvements

- FlayrBooth remembers your slideshow display and waits for it to reconnect if it gets unplugged.
- Updates wait for you to return to the welcome screen before restarting. Choosing **Later** keeps the verified download for when you're ready.

**Upgrading from v2.2.0?** Download and run the Windows installer once to get the new in-app updater.

**SHA-256:** `16f5bbb115790c89893aa786f604b6c5d23a22f15a6f91c7208cff8715d6e023`

## v2.2.0

### Improvements

- Choose **View release** after checking for updates to download a newer version or check manually if the request fails.
- The **Check automatically at startup** setting makes it clear when FlayrBooth checks for updates. It stays on by default and remembers your choice.

### Fixes

- The Windows installer and uninstaller now display the FlayrBooth icon. Setup also shows the version being installed.
- If the release version is unreadable, FlayrBooth reports a failed check instead of saying you're up to date.

**SHA-256:** `1b98f5949666d76fa441d98747b7312cdbff6db3c020c7519181063a89bc6a95`

## v2.1.0

FlayrBooth 2 brings built-in cloud storage, more control over your slideshows and a smoother photo review experience to Windows.

### What's New

- **FlayrBooth Cloud** lets you automatically save photos and videos to FlayrBooth Cloud, Google Drive or both.
- **Gallery sync** lets you catch up if you turn on Cloud halfway through an event. Choose **Sync now** to upload earlier photos and check recent uploads at a glance.
- **Online galleries** are easy to share. Copy the event link or choose **Show QR** so guests can open the gallery on their phones.
- **Custom backgrounds** let you personalize the screen where guests choose a booth mode.
- **Separate slideshow controls** let you show finished photo strips at the booth while GIFs and boomerangs play on the TV.
- **Progress indicators** show guests when the booth is taking photos or preparing previews. You can also track progress when copying a gallery.
- **In-app support reports** let you review a report, add a note and send it directly to support.

### Improvements

- Guests can start reviewing a burst of photos while the remaining previews load, keeping the booth responsive even on older PCs.
- Uploads run in the background and retry automatically if the connection drops.
- Canon DSLR live previews and GoPro connections recover more reliably after interruptions.
- FlayrBooth recognizes more photo paper sizes, centers prints more accurately and uses your saved printer preferences.
- Fixed issues with transparent backgrounds and GIF processing on older PCs.
- If an AI portrait takes longer than expected, FlayrBooth checks whether it's ready so you can recover the result.
- When something goes wrong, guests see what to do next and a reference number they can share with you.

### Before upgrading from v1

Finish any active session and back up your events, photos, templates and settings. Leave time to test your camera and printer before your next event.

**SHA-256:** `817a3204aca05bdc36c0bd91d10179d3e1d07741a35b3b99369e7b872fca1e65`
