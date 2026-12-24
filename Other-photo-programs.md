**Bringing in what other apps knew.** A library tagged in another app starts out named here. Each photo is read once,
and what is found comes in below anything set in LineageBox, which it never changes:

- **faces named** in digiKam, Lightroom, Picasa 3.9 or Windows Photo Gallery (written in the photo, or in an XMP file
  beside it), and in Picasa's `.picasa.ini` files (with the names from its contact list in the same file, or from a
  `contacts.xml` copied into the folder or one above it). Once the photo's faces are found here, each name goes on
  the face its box covers; a name whose face wasn't found adds the person to the photo. A name nobody here has adds
  that person to People; check those under **Settings → Other photo programs**, and merge two who are one;
- **keywords** become tags (one taken off here stays off), and a keyword that is someone's name adds them to the photo;
- **captions**, unless the photo has one here (cameras' own words, like "OLYMPUS DIGITAL CAMERA", are left out; a
  longer one than a caption here may be keeps its first 2,000 characters);
- **dates**, for photos dated only by their file's time, a folder or a file name (the day a file was made, which for an
  old print is the day it was scanned, only for those dated by their file's time); and **places**, for photos without
  GPS;
- **Google Takeout's** files beside the photos (IMG_1234.JPG.json or IMG_1234.JPG.supplemental-metadata.json): when a
  photo was taken, where, its description and the people Google Photos named in it. Its date is taken only for photos
  dated by their file's time or a folder: a date in the file's name is kept.

**Settings → Other photo programs** turns it on or off (**Bring in the names, tags, captions, dates and places other
apps left with the photos**) and counts what came in.

**Giving it to other programs.** With **Write what the family gives each photo into a small file beside it** on, each
photo the family has given something gets an XMP sidecar beside it, named after the photo (IMG_1234.JPG.xmp beside
IMG_1234.JPG): names on faces (as boxes, the way digiKam, Lightroom and Picasa mark faces), who is in it, the caption,
tags given by hand, a date set by hand and a place put on the map by hand. Names recognition guessed and nobody
confirmed, and the AI's words, are left out. digiKam, darktable, ExifTool and Lightroom (for raw files) read them. The
worker keeps them up to date as names and captions change, and takes LineageBox's away from a photo that has nothing
left to say. A file of that name another program made is left alone, and so is one of LineageBox's that another program
has written into since (darktable and digiKam add their own work to the sidecar they find). Cleanup moves a photo's
sidecar with it to the Removed folder and back. Photos downloaded as a zip, and Download everything, carry the same
sidecars whether this is on or not.

---

[← Historical papers](Historical-papers) · [User guide](User-guide) · [Dates →](Dates)
