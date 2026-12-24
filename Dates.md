LineageBox dates each photo from its camera date, else its file name, else its folder's name, else the file's time
(a folder's date replaces only a file's time).
**Status → Where dates come from** lists the photos dated by file time, which may be in the wrong year.

To fix a wrong date (a scan dated by its folder, a camera with its clock wrong), set it under **Taken** on the photo's
page, as exactly as you know it:

- `1987-08-14`, `June 1987`, `summer 1987`;
- `Christmas 1987`, `Easter 1987`, `Thanksgiving 1987` (and Christmas Eve, New Year's Eve and Day,
  Halloween, Valentine's Day, the Fourth of July);
- `the 1980s`, `about 1987`;
- `between summer 1987 and summer 1988`.

The photo is placed in the middle of that span, and searches find it under every year it may be from. **Use the
automatic date** goes back. To date many photos at once (a roll of film), use **Select photos**.

A photo dated only by its file's time or its folder may show **Probably …** under Taken: `June 2012` when the photos
beside it in its folder were all taken that month, `about 2012` when within a couple of years, or the years who is in it
allows (nobody is in a photo from before they were born, or after they died). **Why?** says how it was worked out, and
**Use it** dates the photo that way, as if you had typed it. Otherwise it may say **Not before 2014**, from who is in
it.

An edited, resized or scanned copy that lost its camera date takes the date of the photo it is a copy of (its
near-duplicate), shown as "camera date of a copy". A date set by hand always stays.

**A camera with its clock wrong:** **Cleanup → Camera clocks** (for admins) lists the cameras, those whose photos show
people before they were born first, the usual sign. Pick one to see its photos in the order it took them, a month at a
time, with the time its clock gave each; ⚠ marks a photo with someone named in it before they were born. Then:

1. Click the first photo it dated wrong and press **Its dates are wrong from this photo**.
2. Click the last one it dated wrong (in a later month if need be), or say **every photo after it**.
3. Click one of those you know the date of (a birthday, a holiday) and type when it was really taken: the day, and the
   time if you know it (left as it is, the camera's time of day stays). **Move the photos** moves them all as much as
   that one.
4. If its clock gained or lost time as it went, click another of those photos further on and date it too: the photos
   between the two move in step, a little more or less each, and those after the last one dated move as much as it.
   A clock that was right at first and drifted later: date its first photo as it is (leave its day and time as they
   are) and a later one as it really was.

![A camera whose clock was wrong: its first photo dated wrong, every photo after it, then one dated as it really was, and all of them move](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/camera-clock.webp)

The panel of a photo put right also starts or ends the wrong dates at it, forgets a date you gave, or puts them all
back. Photos of that camera read later are moved the same way, dates set by hand stay, and **Recent changes** can undo
each change (photos of the camera read since go back too). With **every photo after it**, a photo read later that would
end up in the future shows that the clock was set right again: the photos from that one on keep the camera's dates, and
the page says so, with a button to end the wrong dates there.

**Scans:** a scanner, or a phone's scanning app, dates what it scans by the day it was scanned, so a letter from 1952
scanned this year is dated this year. **Cleanup → Suggested dates** lists them in three tabs:

- **Documents:** every photo marked as a document on its page, whatever date the camera or the folder gave it, and
  those the AI describes as one that were scanned or have no date but their file's time. One the AI found that is dated
  by its folder, and isn't a scan, is left alone: someone named that folder. A date set by hand takes a document off
  the list.
- **Scanned photos:** old prints scanned the same way.
- **Looks too young:** other photos where someone named looks as they did as a child while the photo's date makes
  them 18 or older: an old print photographed with a phone, a copy dated the day it was made. A face looks like their
  childhood when it looks like a young child's, or looks most like their own photos from when they were 12 or younger
  (photos with a camera's date, or dated by hand). Each face is shown with **Not them**, for a name that is wrong. It
  finds more as you name and date their childhood photos.

A scan is known by its scanner (its camera name, such as an HP ScanJet or Epson Perfection) or by "scan" in the name
of its folder or file (ScannedPhotos, CamScanner, Scan_0001). Under each, what can tell its real date, best first:

- a date written on it: the AI reads each scan on the list once, in the hours it describes photos (documents first),
  and **Read the date on it** asks now. A year may have two digits: "JUL 63" on a print's border is July 1963. Words
  it read that give no date with a year are shown too;
- a date the AI's description saw on it;
- the family tree: a document cited for someone's life event takes its date, and a marriage certificate, birth or
  death certificate, obituary or diploma of someone takes the date of that event;
- the scans just before and after it in its folder that you dated by hand (an album is scanned in its order);
  for a document that isn't a scan, the camera-dated photos beside it;
- who is in it: not before anyone in it was born, nor after anyone in it died; and for someone who looks as they did
  as a child in it, about when their childhood photos it looks most like were taken, or else their childhood (birth
  to 12).

**Date it** gives it that date, as if you had typed it on its page. The box below starts with the date it has now:
change it to the date as you know it, or keep it, and press **Date it** there. Either can be undone on Recent changes,
and the scan leaves the list. **Its date is right** leaves it as it is and takes it off. **Remove it** moves it to the
Removed folder, as on its own page; a family member has **Suggest removing it** instead (see [Cleanup](Cleanup)).

![A scan on Suggested dates: 1 the likeliest date, from the scans beside it, 2 what who is in it allows, 3 a box for the date as you know it, 4 Its date is right](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/suggested-dates.webp)

**Backs of prints:** a scanner that scans both sides of each print, like an Epson FastFoto, saves the back beside its
front, as JPEG or TIFF: `Photo_0001_b.jpg` beside `Photo_0001_a.jpg` (touched up) and `Photo_0001.jpg` (as scanned,
when the originals are kept). With **Settings → Folders → Backs of prints** on, the AI reads what is written on each
back, in the hours it describes photos, with the model for reading documents. A date written there is given to its
photo, as if you had typed it on the photo's page, and written into its file (EXIF and XMP). A date someone set by
hand stays, unless you give the photo another on Cleanup. It reads dates as people write them on prints: `2-19-77`,
`11-89`, `1987`, `1989-90`, `summer 87`, `4th of July wk 1989`, `about 1950`, and the date a photo lab printed
(`01/APR/1 03:21`, `2004/07/12`). A day and month with no year (`June 12`, `5-24`) dates nothing: `'12` with an
apostrophe is a year. The writing is often upside down or sideways, so the AI looks at it each way up. **Cleanup →
Backs of prints** lists what it read, one back at a time. Each has a box with the date read on the back, or the
photo's own date when none was read. Put it right if it is wrong, and press **Apply date and remove back**: the photo
gets the date, in its file too (a date left as it was changes nothing), and the back goes to the Removed folder.
Untick **Remove the back** to keep it: the button then says **Apply date**. When the date read on the back is wrong
and the photo's own date is right, press **Ignore date read** (**Ignore date read and remove back** while the tick is
on): a date set by hand stays, and a date the back gave the photo goes back to its own, in its file too. Either way
the back leaves the list, and Recent changes can undo the date. The backs are in three tabs:

- **Only a date:** backs with nothing on them but the date.
- **More written:** backs with a name, a place or other words besides the date, or writing that no date with its year
  could be read from. They are always kept, so these have only **Apply date**.
- **Nothing written:** backs with nothing written by hand, or only a photo lab's numbers.

What a back says shows under **On its back** on its photo's page, also after the back is removed; a back you hide from
family members says nothing to them there. Leave the setting off when photos named `_a` and `_b` in your folders
aren't fronts and backs. Of the models tried on real backs, `qwen3.5` read the most dates right: 69 of 71, where
`ministral-3` read 58 ([Choosing an AI model](Choosing-an-AI-model)).

---

[← Other photo programs](Other-photo-programs) · [User guide](User-guide) · [Working on many photos at once →](Working-on-many-photos-at-once)
