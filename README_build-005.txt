KIDS CLOSET - build 005
=======================

WHAT'S NEW IN BUILD 005
  - Toned down: the main screens are a calm neutral (slate and warm off-white).
  - A kid's own pages take a soft tint from their gender: dusty rose for a
    girl, dusty blue for a boy (neutral if gender isn't set). Dark mode too.
  - Look options under Backup are now Neutral (default), Sage, Blush and
    Lavender, for the main screens only.
  - Plain slate icon.

BUILD 004
  - New softer look: blush pink and warm cream, a rounded font (Nunito),
    rounder buttons and cards, and a new icon. Dark mode matches.
  - Pick a look under Backup > Look: Blush (default), Lavender, or Sage (the
    original green).
  - Map colours for "on the list" are now blue so they don't blend with pink.
  - The font is saved for offline use after the first open with signal.

BUILD 003
  - Stash can be grouped by Kid (default), Size or Place. Under each kid you
    see what's set aside for them, plus unclaimed stash they're likely to fit
    next.
  - Wardrobe map (kid > Ahead): a grid of categories against Now and the next
    three sizes. Each cell counts what's in use, set aside, or in unclaimed
    stash against your target. Red = nothing yet, orange = partly, blue = the
    gap is already on the shopping list, green = covered. Tap a cell to see the
    items, claim stash, or add a need.
  - "Holes to fill" under the map lists what's missing for each upcoming size,
    with one tap to add them to needs as later.
  - The old size list is still there under Ahead > List by size.

BUILD 002
  - The page behind a pop-up no longer scrolls while the pop-up is open.
  - Optional photo on any clothing item: Take photo (camera) or Gallery.
    A small thumbnail shows in every list; tap it in the item to see it full
    size. Photos are shrunk to about 1600 px so they stay small.
  - Backups now include the photos, so the .json file gets bigger as you add
    them. Build 001 backups still restore.

Offline app for tracking kids' clothing: what each kid has now, what they need,
and what's stashed for the sizes ahead. Same setup as Field Notes: everything is
stored only in the phone's browser. Nothing is uploaded.

FILES
  index.html             the app
  manifest.webmanifest   makes it installable
  sw.js                  lets it open with no signal
  icon-192.png, icon-512.png

HOST IT ONCE (needed for offline install)
A PWA has to be served over HTTPS. Easiest free option is GitHub Pages:
  1. github.com > New repository (e.g. "kids-closet"), Public.
  2. Add file > Upload files > drag in all five files above > Commit.
  3. Settings > Pages > Branch: main, folder: / (root) > Save.
  4. After a minute your app is at https://<your-username>.github.io/kids-closet/
You can also put it in the same repo as Field Notes, in its own folder.

INSTALL ON ANDROID
  1. Open the address in Chrome while you have signal.
  2. Chrome menu (three dots) > Install app (or Add to Home screen).
  3. Open it once from the home screen, then try it in airplane mode.

HOW IT'S ORGANISED
  Kids tab     one card per kid: age, sizes, how many categories are short.
  In a kid:
    Now        each category with a have/want count. Tap + or - to count.
               Out-of-season rows are faded (winter = Nov-Mar here).
    Needs      the kid's shopping list, plus "Short for this season" with
               one-tap Add.
    Ahead      the next 4 clothing and shoe sizes, with a rough date for each,
               and what's set aside or in the stash for that size.
    Outgrown   after a size change; pass to a sibling, stash, or donate.
  Shopping     everything to buy, all kids, with estimated cost in CAD. Share
               sends it as text (Keep, Messages, email).
  Stash        everything waiting for a kid to grow into it, by size, with
               where it's kept (bin names) and which kid fits it next.
  Backup       export/restore, per-category targets, your own categories.

WHEN A KID GOES UP A SIZE
Edit the kid and change the size. The app offers to move the old-size items to
Outgrown and to bring stashed items in the new size into use.

BACK UP
(Photos are included in the .json backup.)
Backup tab > Export backup (.json). Keep the file somewhere safe. The app shows
a reminder on the Kids tab when the last backup is over two weeks old.
Export spreadsheet (.csv) opens in Excel or Google Sheets.
Restore: Backup > Restore backup > pick the .json file (replaces what's on the
phone; there's an Undo right after).

UPDATING
Upload new files over the old ones. The phone picks up the update the next time
the app opens with signal.

NOTES
Size-to-age dates are rough averages. Treat them as a heads-up, not a promise.
