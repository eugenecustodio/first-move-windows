# First Move for Windows

First Move turns every study session into a chess game against the clock.
Finish the session and you win rating points; get distracted and the clock stops.

![The Play page](play.png)

## Download

**[Download FirstMove-Setup.exe](https://github.com/eugenecustodio/first-move-windows/releases/latest/download/FirstMove-Setup.exe)** (81 MB, version 1.7)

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

## A study companion (new in 1.7)

Lofi mode has a new first scene, the **Study room**, with a student in it who works when you work.

- **The timer on his wall shows your time.** While your session runs he writes, types and reads at
  his desk, with a sip or a stretch now and then.
- **In your break he takes one too:** a coffee, a stretch, the plant, the cat, the sofa. He is back
  on his chair, ready, before the break ends.
- **If you take a time-out he rests with you.** If you get distracted he looks up and waits.
- His window shows the real time of day, and a note goes up on his board for every round you finish.

![The study companion at work](companion.gif)

Open it with **Lofi** in the sidebar or Ctrl+L. If you already chose another scene, the arrows
beside the scene name take you to it.

## Blocked websites

First Move can block websites while a session runs. You choose which.

- **Settings > Focus > Blocked websites > Add.** Pick Facebook, YouTube, TikTok and the like with
  one click, or write any address.
- From the moment you press Play until the session ends, those sites do not open in Chrome, Edge,
  Firefox, Brave or Opera. They open again in the break and after the session.
- While a session runs the list cannot be changed. To get a site back you finish or resign.
- No administrator password is needed. First Move changes one setting of your own Windows account
  (the automatic proxy script under Settings > Network & internet > Proxy) and puts back what was
  there, also after a crash and when you uninstall.

![The list of blocked websites in Settings](blocked.png)

Good to know: it is a help for self-control, not a lock. A VPN extension in the browser gets
around it, and so does a phone. On a computer that already uses a proxy (some schools and
offices) First Move changes nothing and says so in Settings.

## Lofi mode

Lofi mode fills the window with a moving pixel-art scene, with your sounds playing and your clock
on it. Besides the study room there are five scenes: a rainy window, rooftops at dusk, a campfire,
the seaside and a library.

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
