## Search

The search box at the top matches:

- the AI's descriptions and tags, and the words it read in the photo (a sign, a cake, a gravestone);
- the captions and comments the family writes on photos, which count for more than the AI's words;
- people's names, including other names such as maiden names and nicknames;
- relationship words, worked out from the family tree: "nephews 2024", "grandma";
- places and events read from folder names, and the folder names themselves;
- dates: "2012", "june 2012", "summer", or a day as you would write it: "April 19, 2025", "4/19/2025";
- what is said in videos and sound recordings, and the text of documents read into the family tree (an obituary, a
  letter);
- the stories recorded on a photo: their titles, and what is said in them, which count like comments. Search for
  "recording" to find the sound recordings (cassettes, voice memos).

Every word must match. The last one may be the start of a word, so "birthd" already finds birthdays. Examples:
"goat", "emma zoo 2012", "christmas tree", "happy birthday". Results also list the people whose names match. Of a
group of similar shots, search shows one, found by the tags, people and words given to any of them.

Search also finds photos by what the words mean, not only the words themselves: "kids sledding" finds a photo described
as "children on a snowy hill", and "a pup by the seaside" a dog on the beach. Photos found both ways come first, then
the best of each mix. Names, family words and years still have to be in the photo: "emma sledding" finds only Emma's.
This needs the AI's computer to be on (Ollama, with the model for search by meaning:
[Ollama](AI-descriptions-with-Ollama#search-by-meaning)); while it is off, search finds words alone, as it always did, and nothing waits
for it.

As you type, a list under the box offers the people, family words ("cousins"), places, tags and years that fit. Pick
one with a click or a tap (or ↓ ↑ and Enter): a tag or a family word goes into the search, and a person, a place or a
year is added as a filter. Pick two people to find the photos they are in together, with no words at all.

![Typing a name in the search box, picking the person from the list, then a second person: the photos of the two together](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/search-suggest.webp)

On the results:

- each filter on the search shows at the top; click it to take it off;
- the buttons narrow the results to only photos or only videos, to photos with a face nobody has named yet (to name
  them), or to photos with no date of their own (to date them); below them, pick years and a place;
- they are sorted by best match, or the newest or the oldest first;
- words typed in the box at the top keep the filters on;
- when nothing is found, the page suggests what would find something: a word spelled like a tag, a name or a place in
  your photos, or the search without one of its words or filters.

A search's address holds its words and filters, so it can be bookmarked or sent to someone in the family (who finds
only the photos they may see). On a photo opened from the results, ← and → go through the same results in the same
order. Up to 5,000 photos are shown; more words or filters find the rest. A family member's search, like everything
else, finds only the photos they can see, and suggests only the people, places and tags of those.

## Browsing

- **Home** starts with a row of memories: photos from this week in earlier years ("5 years ago"), tours worth making (a
  birthday coming up, someone through the years, a holiday) and a few of your own tours. One opens like a tour, and
  **Keep as a tour** saves it. Each person's memories are kept for them and shown at once; new ones come each day (an
  admin can choose minutes, hours, days or weeks on **Settings → Browsing**) and when you have new photos to see (at
  most once an hour), and they are there the next time you open Home. Below come faces someone asked about, what others
  shared with you, then the newest photos by the day they were taken (Yesterday, Tuesday, then by month), older photos
  added lately, and your own uploads. A relative with a family account sees the newest photos of themselves and their
  closest family (parents, partner, brothers and sisters, children, and the partners they once had) first, however long
  ago they were taken, with **Show older photos of your family** to go further back, and then the rest. A row of buttons
  above them opens the memories and newest photos of one person: the first is their own, with only photos of them, then
  one for each of their closest family. A former husband, wife, boyfriend or girlfriend is one of them, since those
  years of photos are the family's too; the last button, **Hide former partners**, leaves them out for whoever would
  rather not see them (this browser remembers, and **Show former partners** brings them back). There, under the
  memories, **Through the years** plays their face a year at a time; click it to watch the whole of it (see A person's
  page). Anyone who is someone in the tree has these buttons, admins too (without family accounts, the person marked
  with **This is me**), though an admin's Home doesn't put their family's photos first. With a family account, admin or
  not, their memories start with their family's biggest days of photos and the latest, each named by a life event on
  those days, the event its folder is named for, or what its photos show (a wedding, Christmas). Admins also see how
  full the disk is, and on a new LineageBox, [the first steps](Getting-around#the-first-steps) until they are done.
- **Folders** shows the watched folders as they are on disk. A photo with copies in several folders shows in each.
  At the top of a folder, **Sharing and removing** shares it with family accounts or moves the whole folder to
  Removed (for a family member: a folder of their own uploads). For an admin, **What this folder means** shows what
  its name was read as (a place, an occasion, a date, names) and corrects it: every photo in it and below takes that
  on, so one misread folder name can be put right for all of them at once. A correction is never read again by the AI
  (**Read the name again** gives it back), and Recent changes can undo it. Renaming or moving a folder on the share
  keeps what was set for it: this, its place on the map, whom it is shared with, and that it is hidden.

  A photo you edit in another program and save under its own name keeps its names, date, tags, comments and albums, as
  long as it is still the same picture: turned, brighter, smaller, or with something written into it, but not cropped.
  Another picture saved under that name, such as the next shot of a group or the next scan of the same form, is a photo
  of its own, and so is one that is edited and renamed at the same time.

  ![What this folder means, open on a folder's page: its place, occasion, date and names as its name was read, each a box to put right](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/folder-meaning.png)

- **Timeline** shows every year with photos, the latest first, by decade: the buttons at the top jump to a decade,
  and the months' names stay in view above the bars as you scroll. Each year's bars show January to December, so busy
  and quiet months stand out. Click a year to see its photos. Point at it, or press **Events** beside it, to see its
  events: its biggest days of photos, named by what they were (a wedding, a birthday, the event a folder is named for)
  or by their dates. Click one to see its photos.
- **Map** shows where photos were taken, from their GPS or from a place in their folder's name, along with family events
  that have a place. Places named in folders and life events show once an admin turns on **Settings → Map → Find the
  places in folder names and life events on the map, with OpenStreetMap** (off to begin with; it sends the place names
  to OpenStreetMap). Places that came with coordinates in an imported family tree show without it. A slider with two
  ends picks the years shown, from one to the other; a year's bar picks that year alone, and shift-clicking another
  takes in the years between. Photos with GPS are named after the nearest town (Springfield, near Springfield, or 60 km
  from it), from a list of towns that comes with LineageBox, so nothing is looked up online for them. See [Putting
  photos on the map](#putting-photos-on-the-map) for photos with no place. **How the map works**, beside its name, says
  how to read it. The box at the map's top right says what each color is and turns each on or off (photos by where their
  place came from, family events, journeys); on a phone it is folded into **Layers**, to leave the map room.
- **Tags** lists every keyword the AI or you have given, with photo counts and a filter box. A tag's page shows its
  photos and the tags most often given with it. For admins, **Rename, merge or remove this tag** on a tag's page
  changes it across the whole library:
  - a new name renames it on every photo; another tag's name merges the two into that one (it asks first). Where a
    photo had both, what people said wins: a tag given by hand stays given by hand, and one taken off stays off;
  - **Remove from every photo** takes it off them all for good, as × does on one photo, and the AI doesn't give it to
    any photo again (someone may still add it by hand);
  - when the AI later uses the old name, describing a photo, it means the tag as it is now;
  - each shows **Undo** at once, and stays on Cleanup → Recent changes. On a big library, search finds photos by the
    new name a few minutes later, once the worker has been through them.

A small **≈** on a thumbnail means its date came from the file name or the file's time rather than the camera (the
page says so under the photos).

Long pages of photos (a folder, a year, a tag, a tour, a person's life by age) show the first 200 and load more as you
scroll down, so they open quickly on a phone and on a small LineageBox; without scripts, **Show more** at the foot
does the same. The years and months at the side (along the top on a phone) jump to them, and mark where you are as
you scroll; a year further down opens the page from there, with **Show earlier photos** at its top. Going back from
a photo returns to the same place, with the same photos loaded. A photo's ← → still step through the whole list.
Changing a photo's date can move it in a folder or a year, which go by date; its page keeps the place it had (107 of
320 stays 107, and → goes on to the photo that came after it), so you carry on from where you were.

On a sharp screen (most phones and some laptops), thumbnails are shown at twice their usual size so they don't look
soft. Each is made from the photo's preview the first time a sharp screen asks for it, and kept.

For screen readers, every thumbnail says who is in the photo (only the people you can see), when it was taken, and
whether it is a video or a recording.

Point at a photo or a face for a moment (half a second; **Settings → Browsing** changes it, or turns it off) and the
whole photo shows larger beside it, with the face outlined: a quick way to see who someone is on the Cleanup and
People pages without opening each photo. Once one shows, the next photo you point at shows at once. Clicking still
opens the photo, and ↗ still opens it in a new tab. On a phone or tablet, hold a finger on a face instead.

## A photo's page

![A photo's page: Back, the faces named on the photo, Faces, the heart, only the photo, and ‹ › to the photos before and after it](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/photo-page.webp)

- **← and →** (or ‹ › on the photo) step through the folder, year, search or list you opened it from, and **Back**
  or **Esc** goes back to that list, where you were on it.
- On a phone, swipe to step, tap the photo to see only it (tap again for the rest), and pinch or double-tap to zoom;
  the details are in a sheet at the foot that you slide up. With a mouse, double-click to zoom, or hold Ctrl and use
  the wheel; **⛶** (or **v**) shows only the photo.
- The faces found on the photo are outlined on it, with their names; click or tap one to name it, or to fix its name.
  **☺ Faces** (or **f**) hides the outlines.
- **The side panel** starts with when and where it was taken (**Change the date** under them), then its caption, the
  people in it, the AI's description, and comments and stories; similar photos, albums, details, the files and tools
  come after. **People** says how many faces are still unnamed, and shows each one, ready to name. In a crowd, more
  than six unnamed faces, the three largest are shown and the rest are folded under **N more unnamed faces**; a click
  on one of them on the photo opens it.
- **The caption** is the family's own words for the photo: who, where, the occasion. Anyone who can see the photo can
  write it (**+ Add a caption**) or change it, and it shows above the AI's description, in search and on the photo's
  slide in a tour.
  **Comments** go under it ("I remember this day"); whoever wrote one, or an admin, can change it or take it away.
  What you typed and didn't send yet, here or on a person's or a paper's page, is still there when another change loads
  the page again or you come back to it, marked **Not saved yet**: in that browser tab, for a day, or until you sign out.
- **♡** at the top (or **h**) makes the photo one of your favorites: tours pick it before others like it, and
  memories show it. **Albums**, near the foot, lists the albums it is in and adds it to one.
- For admins, the side panel lists every copy of the file, with download and **Copy network path** (paste it into
  File Explorer's address bar; set the paths under **Settings → On the network**). Family members get **Download the
  original**. When the family has given the photo
  names, a caption, tags, a date or a place, **its sidecar (.xmp)** beside a download is a small file with them, for
  other photo programs: keep it next to the photo, with the same name plus .xmp ([other photo
  programs](Other-photo-programs)).
- **Details → Location** says where it was taken (the nearest town, and whether that is from the camera's GPS, put
  there by hand, or from its folder) with **Put it on the map** or **Move it on the map**
  ([putting photos on the map](#putting-photos-on-the-map)).
- **Tools → Write the names, caption and place into the file** (admins, for JPEG, TIFF and NEF files) writes them into
  the photo file itself, for programs that only read the photo, like phone galleries and Windows. It changes the file
  (every copy of it), as turning a photo does; nothing else in it changes.
- **× on a tag** takes it off for good: describing the photo again won't bring it back (**Undo** in the note that
  shows puts it back). **+ tag** adds one.
- **Someone else here?** adds a person whose face wasn't found.
- **Look for faces again** looks more closely, for small faces in group photos.
- **Describe again…**, under the AI's description, has the AI look at the photo again and write a new description. The
  worker does it soon, or in the hours the AI may work (**Settings → Schedule**); Status shows how many are waiting. The
  caption, and the tags people gave or took off, stay as they are. Admins may name another AI model in the box beside
  it, from those Ollama has, to try a better one on a photo the usual one got wrong
  ([Ollama](AI-descriptions-with-Ollama#describing-again)). Sound recordings ticked with photos are left out: the AI has nothing to look
  at in them. Many photos asked for at once are described a little each time the worker looks at the library, before any
  others.
- **More like this**, under the similar photos, shows the photos whose descriptions are closest to this one's, from
  other days as much as there are (with search by meaning on).
- **Remove photo** and **Remove this copy** move files to the Removed folder, and say so at the foot of the page.
- **Stories:** under the comments, **Record a story** records what you remember about the photo, in your own words. Over
  the site's secure (https) address the page records with the microphone (**● Record**), on phones and computers alike.
  Over plain http, use **Or pick a recording**: on a phone it opens the phone's recorder; on a computer, record with its
  own recorder and pick the file. Listen to it, then **Keep this story**; it can be up to 30 minutes. Anyone who can see
  the photo can record one. Whisper, when it is set up, writes down what is said, and search finds the photo by it.
  Whoever recorded a story, or an admin, can correct its words or take it away (**Undo** brings it back).
- **Videos** play on the page. Under the player, **Said in the video** lists what was said, each line a link to its
  moment; **fix** beside a line puts right a word Whisper misheard (leave it empty to take out a line nobody said).
  Corrections are kept, searched, and never written over when the video is transcribed again; **as first heard**, in the
  fix box of a corrected line, puts it back. A long video (a digitized tape) lists its **chapters**: where each
  recording on the tape starts, or the picture changes completely, each with a picture and the first words said in it.
  Click one to go there. A video gets more frames the longer it is, spread evenly over it: one for about every 10
  seconds of a clip of up to three minutes or so, about 80 for an hour-long tape, 120 at most.
- **Sound recordings** (a cassette digitized to MP3, a phone's voice memo) are in the folders and lists like photos,
  marked 🎙 with their length, with a picture of their sound wave. Their page plays them, and shows what is said in
  them as for a video. **Whose voices are these?** adds the people speaking. A song from an album (tagged with its
  artist, album and track number) is left out as music.
- **TIFF scans** (`.tif`, `.tiff`, what scanners and photo editors save) are read like other photos: browsers can't
  show TIFF, so their page, the grids and slideshows show a JPEG copy LineageBox makes, and **Download** gives the
  TIFF itself. A 16-bit scan is shown in 8 bits; a TIFF of several pages is shown by its first.
- **A Live Photo** from an iPhone (the photo and the few seconds of video around it, copied off the phone as two files
  with the same name) is one photo here, as on the phone: its page plays the video, and removing or restoring the
  photo takes both files. Removing one copy of the photo, when another copy stays (one folder's copies in Cleanup),
  leaves the video where it is if it has no other copy: it then shows as a short video of its own.

## Putting photos on the map

A photo with no place (or the wrong one) is put on the map from its page: **Details → Put it on the map** opens the map
with a box above it. Click where it was taken, or find it in **Find a place**, then drag the pin to the very spot and
press **Save this place**. **Undo** in the message that shows takes it back; admins also find it later under Cleanup →
Recent changes. Anyone who can see a photo can place it; admins can also place a whole folder, from **Put it on the
map** at the top of the folder's page: its photos, and those of the folders in it, without a place of their own, are
then shown there. From the keyboard, move the map with the arrow keys (+ and − zoom) and press **Pin the middle of the
map**.

**Find a place** takes:
- **A town**, from the list that comes with LineageBox (towns of over 5,000 people): type the start of its name and
  pick it, or add the state or country after a comma to tell towns of one name apart (`Springfield, IL`,
  `Paris, France`).
- **Coordinates**, as a map app shows them: `40.7128, -74.006`, `40.7128 N 74.006 W` or `40°42′46″N 74°0′22″W`.
- **A map's link**, pasted in from Google Maps, OpenStreetMap, Apple Maps or Bing: the pin goes where the link points.
  A short share link (`maps.app.goo.gl/...`) doesn't hold the spot: open it, then copy the long link from the address
  bar.
- **An exact address**, or a village too small for the list: press **Look it up on OpenStreetMap** under the box (or
  Enter, when no town in the list has that name). This sends what you typed, and nothing else, to OpenStreetMap's
  Nominatim, only when you press it. If OpenStreetMap knows the street but not the house number, the pin goes on the
  street: drag it to the house. An admin can turn this off in Settings → Map; the rest needs nothing from the internet.

A place found by its name keeps that name: photos put at a village too small for the list are called by it, not by
the nearest bigger town, and those put at an address by its town (not its street). Dragging the pin to the very spot
keeps the name; a click somewhere else is a spot of its own, called by its nearest town. Photos placed by a click, or
by their GPS, within 2 km of a place someone named, and nearer to it than to any town in the list, are called by that
name too, so a trip's photos clicked onto the map follow the one put there by name.

![Putting a photo on the map: finding a town, dragging the pin to the spot, and Save this place](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/put-on-map.webp)

A trip from place to place is a **journey**: put its photos in an album, in the order you traveled, and the album
draws the way you went on a map of its own, stop by stop ([journeys](Journeys)). **Journeys**, in the box at the
map's top right, draws them on this map as well, each leg with an arrow showing which way it went; click a line for
its stops and a way into it. Picking years leaves the journeys with a photo from those years.

**Many photos at once.** Most photos have no GPS, so places are usually given by hand. Tick photos on any page of
photos — a folder, a year, a search, a tag, a person — and press **Put N on the map** in the bar at the foot:
the map opens and asks for one place for all of them. **Select all** first places a whole folder's or a whole
search's photos in one go; on an album, **Select photos** and then **Select all** places every photo in it. One
**Undo** in the message takes the lot back. A place given this way wins over the photos' own GPS and
over a place one of them was given before, so it is also the way to put a batch right.

Which place a photo shows: one put there by hand wins (a phone's GPS can be wrong), then the camera's GPS, then the
nearest folder, up from its own, that is placed by hand or whose name gives a place (a name's place only once
it has been looked up: see **Map** under [Browsing](#browsing)). Places put there by hand go into
the photo's XMP sidecar, when those are on ([other photo programs](Other-photo-programs)), and into the file itself
only when an admin asks on its page; a folder's, only for its photos the camera gave no position.

---

[← People and the family tree](People-and-the-family-tree) · [User guide](User-guide) · [Historical papers →](Historical-papers)
