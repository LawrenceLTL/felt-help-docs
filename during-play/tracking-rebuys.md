---
description: >-
  Set up rebuys in the game builder and apply them during live play from the
  apply them from the Player Action Card during live play.
---

# Tracking Rebuys

***

Rebuys let players purchase additional chips during a designated window in your tournament. Set them up in the game builder before your game and apply them from the Player Action Dialog during live play.

### Setting up rebuys

Add rebuys in the game builder under the Rebuys section. Each rebuy tier has four fields: a label (e.g. "Standard Rebuy"), cost in dollars, chip amount, and the last level where it's available. Add as many tiers as you need, whether that's a single option or multiple tiers with different costs and chip amounts.

Set a per-player limit under "# of Rebuys" by choosing "Limited" and entering a number from 1 to 10. Leave it on "Unlimited" if players can rebuy as many times as they want within the window.

### The rebuy window

The rebuy window closes when the clock advances past the level you configured for each tier. No grace period. When the level ends, the window closes. Any player can rebuy regardless of their chip count during the window.

You can't manually close the rebuy window early. To end rebuys before the configured level, edit the tournament settings and lower the cutoff level. Moving the clock back below the cutoff level, or raising the cutoff in game settings, reopens the window.

### Applying a rebuy

Open any active player's action card from the player list on The Floor or the Players tab in the Timer's side panel. The Rebuys section shows a stepper for each configured tier with the chip amount and cost. Tap + to apply a rebuy. Chips are added to the player's stack and the cost is added to the prize pool.

Each tier tracks its own count per player. A player who has taken two Standard Rebuys shows "2" on that tier's stepper. Multiple tiers can be applied in any order and any combination.

<figure><img src="../.gitbook/assets/Screenshot 2026-07-05 at 10.47.57 PM.png" alt="FELT Player Action Card for Anohni showing a chip and money summary  at the top: Buy-in 5,000 chips / $25, 3 rebuys adding +7,500 chips /  $50, totaling 12,500 chips / $75. Bonus Chips section shows three  types: Early Bird (+500 per tap), Bring a Friend (+1,000 per tap),  and Dealer Bonus (+1,000 per tap), all at 0. Rebuys section shows  &#x22;Active · ends Lvl 4&#x22; with 3 used: Standard (1,500 / $10) at 1 and  Double (3,000 / $20) at 2. Add-ons section shows Standard Add-on  (5,000 / $25) locked until Level 4. Leave Game and Bust Out buttons  at the bottom." width="563"><figcaption></figcaption></figure>

### Undoing a rebuy

Tap the minus button on any tier to undo the most recent rebuy of that type. Chips are removed from the player's stack and the cost is deducted from the prize pool. You can undo rebuys even after the window closes as long as the player has rebuys on that tier.

### Rebuy period status

The Floor shows a banner with the rebuy window status throughout the game. While open: "Rebuys Avail · Closes after Level N." Once closed: "Rebuy Period Closed · Closed at Level N." The banner only appears when rebuys are configured for the game.

### Prize pool

Every rebuy adds its cost to the prize pool when applied. If your tournament has charity withholding configured, rebuy cash is subject to the same withholding percentage as buy-ins. For free bar poker games with $0 rebuys, the player gets chips without any effect on the prize pool.

### Common issues

**"The rebuy button is greyed out for a player"**: Two reasons. The rebuy window has closed for that tier, or the player has hit their per-player cap. A locked window shows "Rebuy period ended after Level N." A capped player shows "(MAX)" on that tier's label.

**"I applied the wrong rebuy tier":** Tap the minus button on that tier to undo it. The most recent rebuy of that tier is removed and the prize pool adjusts.

**"Can I apply a rebuy to a busted player?":** Apply rebuys before marking a player as busted in FELT. If you've already busted them, use Restore Player first, but note this erases the knockout record for whoever busted them. House rules vary on rebuy eligibility, but FELT doesn't enforce any chip-count restriction.

**"The rebuy window closed mid-level. Can I reopen it?"**: The window is tied to the clock level, not a permanent switch. Move the clock back below the cutoff or raise the cutoff in game settings and\
the window opens again.

**"Do $0 rebuys affect my prize pool?":** No. A $0 rebuy adds chips to the player's stack without adding anything to the prize pool.

### Related articles

* [Tracking Add-Ons](tracking-add-ons.md)
* [Bonus Chips](bonus-chips.md)
* [Busting Players and Knockout Tracking](busting-players-and-knockout-tracking.md)
* [Starting Your Game](../game-day/starting-your-game.md)
