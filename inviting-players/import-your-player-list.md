---
description: >-
  Already have a player list in a spreadsheet? Import it into My Players and
  your whole roster is ready to invite from your next game.
---

# Import Your Player List

***

_Import requires Home Game or Main Event. The button is locked on Free tier._

### Upload your file

Go to My Players and tap Import, then click to upload your file. FELT accepts .csv, .xlsx, and .xls formats. Not sure how to format your file? Download the CSV template from the import dialog and fill it in. Email is the only required column. Everything else (name, phone, nickname, lifetime stats) is optional. We auto-detect your column headers, so common formats like "Email Address" and "First Name" get recognized without any extra work.

<figure><img src="../.gitbook/assets/Screenshot 2026-07-04 at 10.33.29 AM.png" alt="FELT Import Players dialog showing the file upload step. A dashed  upload zone displays an upload icon and the label &#x22;Choose .csv,  .xlsx, or .xls.&#x22; Below it, a &#x22;Download CSV template&#x22; link lets  hosts download a pre-formatted starter file." width="563"><figcaption></figcaption></figure>

### Map your columns

After uploading, you'll see which columns matched FELT fields. Green "Mapped" means a match was found. Red "Missing" means email wasn't detected. Grey "Ignored" means that column won't import. If auto-detect got something wrong, use the dropdown to pick the right field. You'll see a preview of the first 50 rows before continuing.

<figure><img src="../.gitbook/assets/Screenshot 2026-07-04 at 10.31.51 AM.png" alt="FELT Import Players dialog showing field mapping step. Email is  mapped as required, with Name, Phone, Nickname, Player Since,  and Games Played all mapped to matching columns. A preview panel  at the bottom shows 10 rows ready to import with sample player  emails and names. Continue, Back, and Cancel buttons at the bottom." width="375"><figcaption></figcaption></figure>

### Confirm and import

Review the player count, check the confirmation boxes, and click "Import players." One of the checkboxes confirms this import is for your roster and lifetime totals, not league stats. When it's done you'll see a confirmation: "Import complete — N players added or updated." If any rows were skipped, check your file for duplicate emails or missing required fields.

<figure><img src="../.gitbook/assets/Screenshot 2026-07-04 at 10.37.08 AM.png" alt="FELT Import Players dialog showing a successful import. A green  checkmark icon and the message &#x22;Import complete — 10 players added  or updated.&#x22; A Done button closes the dialog." width="563"><figcaption></figcaption></figure>

### What gets imported

Player info: email, name, phone, and nickname. You can also import lifetime stats from outside FELT: games played, wins, top 3 finishes, knockouts, total winnings, average finish position, points, and player since date. Use whole dollar amounts for winnings. Game-by-game history isn't supported, lifetime totals only.

Points import as a stored value only. FELT doesn't calculate or display points in the current product. If you run a points-based league, [FELT Leagues](https://www.onthefelt.app/plans) handles that.

### Duplicates and updates

Same email twice in your file? The second row gets skipped. Email already in your list? The player gets updated with the new info and anything you didn't include stays the same.

### Common issues

**"Some rows didn't import":** The summary tells you how many got skipped. Common reasons: duplicate emails, missing @ symbol, or more than 500 rows.

**"Some rows have invalid emails":** FELT validates every row and lists each bad one by row number on the confirm screen. Fix the flagged rows in your file and re-upload.

**"My column headers don't match FELT's fields":** Auto-detect recognizes hundreds of variations. If it didn't catch yours, pick the right field from the dropdown on the mapping step.

**"Re-importing changed someone's opt-in status":** It didn't. Re-importing won't change opt-in status. Opted-out players stay opted out. Their stats update but you still can't bulk-invite them until they opt back in.

**"I have more than 500 rows":** Split your file into batches of 500 and upload them separately.

### Related articles

* [Building Your Player Database](building-your-player-database.md)
* [Player Opt-In Explained](player-opt-in-explained.md)
* [How to Invite Players to Your Game](how-to-invite-players-to-your-game.md)
