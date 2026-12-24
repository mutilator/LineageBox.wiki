The **Cleanup** page lists what could go. Nothing is removed until you pick it, and removed files go to a Removed folder
next to their watched folder, keeping their folder path. **Removed** restores a whole cleanup step at once, or a single
photo from its page. **Empty the Removed folder** is the only thing in LineageBox that deletes your photos and
videos (Reorganize folders, under [Settings](Settings-page), can also delete other programs' junk files). You can also
delete files from a Removed folder yourself, over the share: the worker notices on its next check and forgets them, so
the storage on Status stops counting the room they took and they are no longer offered to be put back.

Its cards come under **Loading** while their numbers are worked out, a few seconds each on a big library, and each
then moves to **Needs attention**, when it has something to look at, or to **No issues**, so the page doesn't shift
under you as they come. **Recent changes**, **Kept** and **Removed** are lists of what was done, not work to do, so
they are always under No issues.

**Private papers** comes first: photos that look like identity cards (a driver's license, a
passport, a Social Security card), bank and credit cards, checks, tax forms, insurance cards, health records, or the
birth and marriage certificates of people still living. Family members shouldn't see these, but a family member sees
any photo with someone they see named in it, so a driver's license whose face is recognized is seen by that person's
whole family. The card turns red while there are some, and admins are told on **New for you** when new ones are found.
An admin sees the whole library's; a family member sees those among the photos they uploaded and the photos shared
with them, to hide or keep as they choose.

- Tick them and press **Hide from family members**: no family member sees them again, whoever is in them, on any page,
  share or photo frame. Whoever uploaded one still sees it, and admins do. **Fine to show** stops listing those that
  aren't private. **Undo**, or Recent changes, puts either back; a hidden photo's page has **Show to family members
  again**.
- **Move to Removed** (admins) takes the ticked photos out of the library, to the Removed folder, as on the other
  Cleanup lists: those you don't want to keep at all. An admin can put them back from **Removed** until it is emptied.
  A family member presses **Suggest for removal** instead; photos they uploaded they can also move to Removed
  themselves, from their folders or the photo's page.
- They are found in the AI's descriptions: a phrase such as "driver's license" or "tax form" in a description of a
  document or an object (not one of people, where "identification" is a badge at the zoo), or something in the text
  it read off the photo that looks like a Social Security number or a card number. That text is never shown on the
  list, only what it looked like. Photos not described yet aren't found, and some found are something else.
- Certificates of people who have all died (by their death, or born over 110 years ago) are family history and aren't
  listed.

- **Duplicate copies:** folders holding byte-identical copies of the same photos. You remove the copies on one side,
  and the photo stays on the other. A photo's last good copy is never removed this way: another has to be on the disk
  at that moment, and not be damaged. Nor is a copy that was changed in another program and not read again yet: it may
  be another picture now. For the similar shots below, too, one that stays has to be there, and it is looked at once
  more when the Removed folder is emptied: what is all there is of a photo stays there, for you to restore.
- **Similar shots:** burst shots and copies of the same picture, with a filter for each kind:
  - **Smaller copies:** the same picture at a lower resolution.
  - **Same-size copies:** saved twice, re-saved or renamed.
  - **RAW + JPEG:** choose whether to keep the raw file or the JPEG.
  - **Copies without the camera date.**
  - **Burst shots**, and groups of **4 or more photos**.

  Copy kinds have a button to move the ticked photos from every group at once, as one step you can restore. The
  suggested keeper is the largest, then the one with the best date (one set by hand, then the camera's), then the
  sharpest. Each photo shows its date and where it came from, and its folder, because the small copy is often the one
  in a named album.

  A photo that holds something none of the photos staying has is left unticked, and says what: a date set by hand,
  the camera's date or another app's, GPS, people named, tags given by hand, an album, its place on the map, a
  caption, comments, a favorite or the back of the print. Moving every group at once leaves it too. When it's the
  date, **Give this date to the suggested keep** dates the photo to keep as that copy is, and the copy is ticked once
  nothing else is only on it. Tick it yourself if it can go anyway.
- **Damaged files:** files a disk damaged: cut short, with a blank stretch where a block couldn't be read, or with
  different bytes than when they were cataloged. The worker reads every file whole once, a while each pass. Move them
  to Removed, or copy a good one from a backup over the damaged file, which keeps the photo's names, date and albums.
- **Blank and blurry:** ranked by a sharpness score measured from the pixels, worst first. Black frames and lens caps
  come first, and soft keepers further down. The cut-off is under **Settings → Cleanup**.
- **Papers, screens, wiring and repairs:** photos without people whose description mentions things like "receipt",
  "computer screen" or "wiring", to remove if they were only taken to remember something. These lists grow as
  descriptions finish. Papers that are private are under **Private papers**, to hide, whether or not they go.
- **Turned photos:** photos that are probably on their side, judged from the faces in them, with the AI as a second
  opinion when it is on. Confirming writes the rotation into the file too: into the orientation tag of a JPEG, TIFF
  or NEF (with ExifTool), without re-compressing it. Many programs ignore that tag in a PNG, so a PNG's picture itself
  is turned and saved again, which loses nothing, as PNG keeps every pixel. A PNG with 16 bits a color, or a moving
  one, can't be turned here; mark it fine if it is right as it is.
- **Family tree:** checks, with nothing to remove:
  - someone with only one parent entered, or with more than two by birth;
  - siblings with no parents;
  - dates that can't be right (born before a parent, or after a parent died). A date known only as before, after or
    about a year counts as wrong only when nothing it may mean is right;
  - photos that don't fit the dates: someone named in photos taken before they were born, or more than a year after
    they died, or in a photo from before a parent was born. The name may be wrong, or the photo's date (a scan of an
    old photo often has the day it was scanned); **see the photos** opens them. Marked fine, one comes back if more
    such photos are named;
  - two names that may be one person ("Jenny" and "Jenny Smith");
  - parents with no sex set;
  - a child's parents not entered as partners;
  - someone with two current partners, both living.

  **Fine as it is** stops listing one that is right.
- **Same person?:** people who may be in the catalog twice: added by a family member under a name already here, or
  two people anyone added whose faces look like one person's, though they were never named in one photo together
  and aren't linked in the family tree. **Same person: merge** makes them one (Recent changes can undo it);
  **Different people** stops listing them.
- **Camera clocks:** cameras whose photos show people before they were born, to put their dates right at once (see
  [Dates](Dates)).
- **Suggested dates:** scanned documents and photos dated by the day they were scanned, and photos where someone looks
  too young for the date, each with what can tell its real date (see [Dates](Dates)).
- **Backs of prints:** the backs of prints scanned front and back, with the date the AI read on each, to check and
  remove (see [Dates](Dates)). Only when Settings → Folders → Backs of prints is on.
- **No faces found:** photos where the AI sees people and no face was found, to look at again or set aside.
- **Suggested for removal:** photos family members suggested removing, each with who suggested it and from where
  (Blank and blurry, its own page...). Move the ticked ones to Removed, or press **Keep** for those to stay: either
  takes them off the list. Only when someone has suggested one.
- **Keep** takes photos off the lists for good. Tick them and press **Keep**, press **Keep all** on a group of similar
  shots, or **Keep both** on a pair of folders. **Kept** lists them all and can put any back.
- **Recent changes:** what was changed on the site (names given, people merged or removed, tags, dates, the family
  tree, folders' meanings, photos and folders hidden from family members), newest first, with **Undo** for each,
  whether or not family accounts are on. An undo never overwrites a change made over it since; it says so instead.
  Changes are kept for 90 days, then forgotten.

Any search result has **Select photos**, to tick some and move them to Removed (a family member suggests them for
removal instead).

A family member's Cleanup page has the lists of the photos they see: **Confirm faces**, **No faces found** and
**Family tree** for their part of the family, **Suggested dates**, **Blank and blurry**, **Similar shots**, and
**Papers, screens, wiring and repairs**. They mark faces, dates and problems right, look for faces again and date
photos, as an admin does; each change has its Undo. Where an admin moves photos to Removed, a family member presses
**Suggest for removal** (or **Suggest removing it** on a photo's page): an admin then finds them under **Suggested
for removal**, and the photos leave the family member's own lists. The photos they uploaded they still move to Removed
themselves, from their folders. **Private papers** and **Turned photos** list only the photos they uploaded and those
shared with them (a folder, a photo, or their partner's uploads): those they hide and turn as an admin does, since
turning changes the file. Keep, moving every group of similar shots at once, Duplicate copies, Damaged files, Camera
clocks, Backs of prints, Same person?, Kept, Removed and Recent changes are admins' only.

---

[← Journeys](Journeys) · [User guide](User-guide) · [AI assistants →](AI-assistants)
