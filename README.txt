SKYLINE TRACKER - standalone app

FILES
index.html         the page
app.js             the app code (also holds a built-in copy of the starting data)
data.json          the starting data: lesson and picture names, years, subjects, designs, statuses and access labels (no business names)
manifest.json      lets phones add it to the home screen
sw.js              lets it work offline
icon.png, icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png   app icons (Android, iPhone and Edge)
lib/               the 3D and Excel libraries (so it works offline)

TO USE
0. To add or change a block, select it and press Edit. Anything you add or change is saved in your browser only, never in these files.
1. Upload the whole folder (keeping the lib folder) to a web host.
   Both your laptop (Edge) and your phone open the same web address. It must start with https://
2. Open the address. Your data is saved in that browser on that device.
3. Phone: open the address, then add it to the home screen (iPhone: Share > Add to Home Screen; Android: menu > Install app).
   Edge on a laptop: menu > Apps > Install this site as an app.

IMPORTANT
- Laptop and phone each keep their OWN copy. To move data across: Backup on one, email or save the file, then Restore on the other.
- Press Backup now and then. Clearing browser data erases the saved data.
- Opening index.html by double-click works in most browsers using the built-in starting data, but offline install needs a web address.
