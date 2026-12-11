# tray-watcher
Accessible tray watcher that just hangs out and watches any system tray you give it.
## tray Watcher for Windows 10 and 11 x64
## Introduction:
I wanted an app that does just as much as speak dropbox but more. I grew in love with that little program and I haven't seen it get updates in years and after trying it on windows 11, found out it wasn't working and I kind of got a bit sad. Trust me I tried everything within windows 11, adjusting tray icons, making sure that dropbox was shown and even if it was, no go. I even asked people if they had ideas and I don't think most of them got it to work neither. The problem? Windows 11 has a different way to tap into reading user notification area tooltips and speak dropbox didn't have the required assets needed to support that so built my own and I do indeed believe I found a breakthrough. Note, most if not 99 percent of this was vibe coded. The other one percent was just me going through code and fixing a bit here and there, but then again  told AI most of what to do mostly so there's that to consider. I didn't have the time nor the patience to do this all from scratch by myself Plus I really just wanted to see how far I could push AI.
My thought process. What if I made an app that read not just dropbox but multiple tray items at once, allowing you to watch what's going on automatically through your screen reader and with a single key press? Plus all the other features that speak dropbox had and more. I download stuff from steam all the time and I always gotta look for that system tray icon and repeatedly navigate away and back just to see the status. Not no more. You can watch any tray item, all though why would you want to watch your Bluetooth tray icon, you don't need to. Point being, if you care about watching a status change in your system tray and you wanna watch it, now you can. I've not tried google drive or one drive but hell if yall have and you want to give it a go be my guest. In a word, this is my version of speak dropbox but on steroids. I wanted an app that was simple to use, not many keystrokes to remember and just do that one thing but do it well with a lot more customization than I ever dreamed of.
Also more modernized and outputs through prism allowing for more various screen reader support like ZDSR.

## What is it?
Tray Watcher reads status text exposed by windows notification-area icons for use with whatever screen reader you got running or use with sapi5.

To install, extract the TrayWatcher folder and run TrayWatcher.exe.  On first launch of the program, use the checkboxes to choose what tray items you would like to watch. Use the speech and verbosity tabs to choose how Tray Watcher should speak. You can either use control tab to navigate through tabs or the left and right arrow keys when you're focused on a tab to switch to their respective tabs. 
After you choose at least one tray item to be watched, you're able to enter the full settings window with control shift S which will bring you to the tabs you have seen before but there are more tabs that are now unlocked.
General. Has one checkbox that lets you show tray watchers icon in the system tray.
Confirmations. For now an optional checkbox that will bring up a confirmation dialog box when exiting the program.
Sound packs. Self explanatory but you can either create, install, edit and or export and compile a sound pack to distribute. I have plans down the pipeline to make this much more robust in the future.
Updates. Does this really need to be explained? Fine. For now you can check updates or update Tray Watcher with it. I will be adding in an option to check for updates on startup later.

Global keyboard commands:
- Control+Shift+W: reads the status of watched tray items.
- Control+Shift+S: open Settings (Control+Alt+S may be used if that keybinding is unavailable).
- Control+Shift+Q: exit Tray Watcher.

Tray Watcher checks the public release page at startup. If a newer stable version is available, it announces the version and offers you to Download and install,, open the release page, or update later. Tray Watcher replaces its application folder. While updating, the app will close and Tray Watcher will start after the app is updated successfully. The
application folder must be writable by the current Windows user. If download,
verification, or replacement fails, the current version is kept.

Settings are stored in %APPDATA%\TrayWatcher\settings.dat.
Tray Watcher stays in the background while it watches.

Debug information is written to TrayWatcher-debug.log beside TrayWatcher.exe.
If Windows blocks writing beside the app, Tray Watcher uses
%APPDATA%\TrayWatcher\logs\TrayWatcher-debug.log.
The log includes tray scan success/failure transitions, settings saves,
watched-icon additions/removals, and application shutdown processes.
I hope you enjoy this little thing and feel free to contact me with anything you have feedback on. Weather it be bugs you find, a feature you want added or just to bug me about a particular feature you got questions on but the app should be, I think self-explanitory.
