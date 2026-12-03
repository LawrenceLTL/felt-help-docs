---
description: >-
  FELT's tournament clock runs your blind schedule, keeps everyone in sync, and
  streams live to players' phones. The clock and blind structure builder are
  always free with no subscription needed.
---

# Tournament Clock Basics

***

### The Timer page and The Floor

The Timer page at /timer is the full-screen clock built for projection or a dedicated device. Current blinds, countdown, next level, and game stats on a large display your whole room can follow.

The Floor shows a compact clock strip pinned to the top with the same core info in a smaller format. Both are driven by the same server-side clock, so pausing on one pauses everywhere. Tap the Clock button in the compact strip to open the full Timer page in a new tab.

### What the clock shows

The clock face shows current blinds (small blind, big blind, and ante when applicable), the countdown for the current level, and the next level's blinds so players know what's coming. The stats row shows level number, elapsed time, time until the next break, players remaining, total chips in play, and average stack.

During a break, the clock switches to a break screen showing time until blinds resume and what the next level's blinds will be. A QR code appears so players can scan and follow along from their seats.

### Controls

The Controls drawer at the bottom of the Timer page has everything you need during a live game. Start/Pause toggles the clock, and the spacebar does the same from anywhere on the Timer page. Prev and Next move between levels. The +1m, +2m, and +5m buttons add time to the current level and their minus equivalents subtract it.

Reset Level restarts the current level from its full duration. Reset All takes the clock back to level one, paused. Both ask for confirmation if the clock is running. Already paused? They reset without confirmation.

### Spectator clock

Players follow the clock from their phones with no app, account, or download required. Scan the QR code from the Timer page or break screen, or copy the spectator link and text it to the group before game day. For a game the link is /games/\[id]/watch. Running without a game, the standalone clock has its own /watch/\[clock-session-id] link.

The spectator view shows current blinds, countdown, next level, and elapsed time. Tap Stats for an overlay with players remaining, total chips, average stack, average big blinds, level number, and time until the next break. The clock refreshes from the server about once a second and extrapolates locally between refreshes so the countdown stays smooth.

### Sounds

The clock plays audio alerts at key moments: a beep at three minutes remaining, a beep plus a voice announcement at one minute, and a level-change sound when blinds go up. "Shuffle up and deal" fires when you start the clock on level one.

Tap the volume icon in the top bar to mute all sounds. Open Settings on the Timer page for finer control: toggle individual alerts, change sounds, adjust volume, and configure voice announcements separately.

### Running the clock without a game

Open the Timer page and pick a blind structure to start a standalone clock, or click Launch next to any structure on the Blind Structures page. The spectator clock still works via its own link, so players can follow along from their phones. Good for bar poker nights, home games where you don't need registration tools, or testing a structure before game day.

### Common issues

**"My Floor clock and Timer page look out of sync":** Both are driven by the same server clock and refresh every few seconds. Give it a moment and they'll realign. If one stays stuck, refresh that tab.

**"Players can't see the spectator clock":** Make sure you've started the tournament. The spectator clock shows "Tournament has not started yet" until the game is live.

**"I accidentally skipped a level":** Tap Prev in Controls to go back. Skipping doesn't pause the clock, so hit Pause first if you need a moment, then Reset Level to restore the full time.

**"How do I mute just the voice announcements?":** Open Settings on the Timer page. Voice announcements have their own section, separate from sound effects.

**"Can I use the clock for a home game without registration?":** Yes. Pick any structure on the Blind Structures page and click Launch. No account or subscription needed.

### Related articles

* [Blind Structure Builder](getting-started/blind-structure-builder.md)
* [Voice Announcements](sounds-and-voice-announcements.md)
* [Starting Your Game](game-day/starting-your-game.md)
