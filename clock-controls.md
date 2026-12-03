---
description: >-
  Control the clock during a live game: pause, skip levels, adjust time, and
  reset.
---

# Clock Controls

***

### The Controls drawer

The Controls drawer at the bottom of the Timer page gives you direct access to the clock during a live game. Open it by tapping "Controls" at the bottom of the screen.

### Pause and resume

Three controls toggle the clock: the circular Play/Pause button on the clock face, the Start/Pause button in the Controls drawer, and the spacebar on your keyboard. All three do the same thing. The clock face shows a "Paused" overlay when stopped, and the spectator clock shows a "Paused" badge to everyone watching.

The drawer button label changes with clock state: "Start" when paused, "Pause" when running. Spacebar works from anywhere on the Timer page but is suppressed when you're typing in an input field.

### Skipping levels

Prev and Next skip between levels. Both restart the destination level from its full configured duration. Prev doesn't resume from where you left off — it rewinds the previous level to the beginning. Next is disabled at the final level if your structure doesn't loop.

Neither button asks for confirmation. The skip fires and the level-change sound plays if sounds are enabled.

### Adding and subtracting time

The +1m, +2m, and +5m buttons add minutes to the current level. The -1m, -2m, and -5m buttons subtract it. Changes only affect what's left on the clock right now — the rest of your schedule stays exactly as set.

The clock won't go below 0:00. Time adjustments push to the spectator clock immediately.

### Resetting the current level

Reset Level pauses the clock and restarts the current level from its full configured duration. Clock running? A confirmation dialog appears: "Reset this level? The clock is running. This will pause it and restart the current level." Already paused? It fires with no confirmation.

Use Reset Level when you need to give players the full time back: a disputed hand, a late break, a distraction that ate into the level.

### Resetting the entire clock

Reset All returns the clock to Level 1, paused, with elapsed time zeroed. Clock running? A confirmation dialog appears: "Reset the entire clock? The clock is running. This will stop it and go back to Level 1." Already paused? It fires without confirmation.

Reset All is clock-only. Player statuses, eliminations, buy-ins, and tournament data are untouched. Need to roll the entire game back? Use Start Fresh on the Registration Dashboard instead.

### Remaining Levels

Remaining Levels sets all future non-break levels to the same duration. Available on desktop and mobile. On mobile it's labeled "Set Remaining Levels Duration." Click it, type a number of minutes, and confirm. The current level keeps whatever time is left on the clock, breaks keep their original durations, and only future play levels change.

Running a preset structure? Applying Remaining Levels forks it into a custom structure named after the original with the new duration noted. Your saved preset is never modified. For adding a BB Ante to all remaining levels in one tap, see Adding an Ante or Changing Level Times.

### Mobile controls

The mobile Controls drawer has a slimmer set: Pause/Resume, Prev Level, Next Level, and Set Remaining Levels Duration. Time adjustments, Reset Level, and Reset All are desktop-only. Switch to a desktop or tablet view for those.

The mobile drawer also shows a live stats panel with players remaining, total chips in play, average stack, and BB average, plus a timing row with elapsed time, next break, and upcoming blinds.

### Common issues

**"The clock jumped back to the beginning of the level when I hit Prev":** Expected. Prev restarts the previous level from its full duration and doesn't resume from where you left it.

**"I subtracted time and the clock went to 0:00 but didn't advance":** The clock floors at 0:00 and waits for you to advance manually or for the level to expire naturally.

**"Reset All didn't reset my player statuses":** Reset All is clock-only. Use Start Fresh on the Registration Dashboard to reset the full game including player statuses and eliminations.

**"I can't find the time adjustment buttons on my phone":** Desktop-only. The mobile drawer has Pause/Resume, Prev Level, Next Level, and Set Remaining Levels Duration.

**"Spacebar isn't working":** Check that you don't have a text input focused. Spacebar is suppressed when typing in any input field on the Timer page.

### Related articles

* [Adding an Ante or Changing Level Times](adding-an-ante-or-changing-level-times.md)
* [Live Structure Editing](live-structure-editing.md)
* [Sounds and Voice Announcements](sounds-and-voice-announcements.md)
* [Tournament Clock Basics](tournament-clock-basics.md)
