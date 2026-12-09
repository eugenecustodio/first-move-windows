# First Move for Windows

First Move turns every study session into a chess game against the clock.
Finish the session and you win rating points; get distracted and the clock stops.

![The Play page](play.png)

## Download

**[Download FirstMove-Setup.exe](https://github.com/eugenecustodio/first-move-windows/releases/latest/download/FirstMove-Setup.exe)** (82 MB)

You need Windows 10 or Windows 11 (64-bit) and about 400 MB of free disk space.
Everything the app needs is inside the installer. Nothing else has to be downloaded or set up.

## How to install

1. Double-click `FirstMove-Setup.exe`.
2. Windows shows a blue box that says **"Windows protected your PC"**. This appears for every
   program from a small maker that has not bought a certificate from Microsoft. It does not mean
   something was found. Click **More info**, then **Run anyway**.
3. Click **Next**, then **Install**, then **Finish**. No administrator password is needed.

Afterwards First Move is in the Start menu and on the Desktop.
The first start takes longer than later ones (up to half a minute on a slow computer).

![A game in progress](game.png)

## Already have it?

Download the new installer and run it over the old one. Your progress is kept.

## Good to know

- Your progress is saved in your own Windows account, in `%APPDATA%\FirstMove`.
  A backup is made by itself once a day.
- The focus guard watches the title of the window you are using. Open YouTube, Facebook and the
  like during a game and the clock stops. You choose the list of words in Settings > Focus.
- The lofi radio needs the internet. The other sounds (rain, cafe, fireplace and so on) do not.
- To remove it: Settings > Apps > Installed apps > First Move > Uninstall. Your progress is kept.

## If something goes wrong

- Nothing happens when you start it: wait half a minute on the first start.
- No sound: check the Sounds tab; each sound has its own switch and volume.
- An error notice inside the app: Settings > Your data > Error log > Open, and send that file
  to the person who gave you First Move.

## What is inside

The installer carries its own copy of the free software First Move is built on (Python, GTK,
libadwaita, GStreamer and their parts, from the [MSYS2](https://www.msys2.org) project). Their
licences are installed with the app, in `runtime\share\licenses`, and the full list is in
`WHAT-IS-INSIDE.txt`. The ambient sounds are credited in `app\sounds\CREDITS.md`; they may be
used inside the app but not redistributed or sold as separate sound files.
