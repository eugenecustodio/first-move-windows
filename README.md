# First Move for Windows

First Move turns every study session into a chess game against the clock.
Finish the session and you win rating points; get distracted and the clock stops.

![The Play page](play.png)

## Download

**[Download FirstMove-Setup.exe](https://github.com/eugenecustodio/first-move-windows/releases/latest/download/FirstMove-Setup.exe)** (81 MB, version 1.5.1)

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

## Lofi mode (new in 1.5)

Lofi mode fills the window with a moving pixel-art scene, with your sounds playing and your clock
on it. There are five scenes: a rainy window, rooftops at dusk, a campfire, the seaside and a
library.

- Open it with **Lofi** in the sidebar or with Ctrl+L, with or without a session.
- During a session, the moon button at the top left of the clock screen opens it. First Move
  remembers whether you had it on and starts your next session the same way.
- **The speaker button at the top right** mixes the sounds. "Sounds of this scene" in it sets a
  mix that matches the picture.
- The arrows beside the scene name (or the Left and Right keys) change the scene. F11 is full
  screen, Esc leaves. The buttons fade away while the mouse rests.

![Lofi mode: the rainy window](lofi.png)

The scenes move all the time: rain runs down the glass, clouds drift, flames flicker, a head nods
to the music. This is seven seconds of the rooftops:

![The rooftops scene, moving](lofi.gif)

![Four more scenes: rooftops, a campfire, the seaside, a library](scenes.png)

## Calm by design

The Play page shows only what starts a session: your lengths, the Play button, what the session
is worth, and one line about today. Everything else is one click away:

- **Progress > Today** holds the daily goal, the week, the streak, today's challenge, your exams
  and your next reward.
- **The sidebar folds** to a strip of icons with the small button at its top (or F9).
- The look is flat and quiet: no borders, shadows or patterns.

![The sidebar folded to its icons](folded.png)

## Your own session lengths

The lengths on the Play page are the ones you choose, in minutes: for example 25, 15 and 50.
"Edit" beside them lets you set up to four, and the first is your default. Every session you
finish counts as a round and offers a break.

## Why climb: what titles give

Every title you reach is yours for life, and each one unlocks something:

- **A new look** for the whole app: Walnut, Midnight, Burgundy and more, up to Black and gold at
  Grandmaster. Pick it in Settings > Look.
- **A power**: more streak freezes, a second time-out in every game, and takebacks. A takeback
  undoes the cost of one bad game, with one click on the result screen.
- **A star every 100 points** between titles, which pays a takeback.

Progress > Today shows what comes next and how far it is, and the bar under your rating in the
sidebar fills as you get closer. There are nine titles, from Beginner to World Champion.

![Three of the nine looks](looks.png)

## Already have it?

Download the new installer and run it over the old one. Your progress is kept, and the rewards
for the rating you already reached are paid out on the first start.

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
