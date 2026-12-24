# FlayrBooth for Windows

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
