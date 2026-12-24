Changes here apply without a restart. They are kept in the catalog, so the web UI and the worker both see them, and
they win over `.env` and config files. On a new LineageBox, [the first steps](Getting-around#the-first-steps) on Home point to the
parts to set first (the watched folder, the AI). Light or dark is not here: each browser chooses its own, under
the round button at the top → Colors.

The menu at the side shows one part at a time (on a phone, it is above the settings):

- **Folders:**
  - **Watched folders:** browse the photos and press **Watch**, or paste a network path. **Stop watching** hides a
    folder's photos but keeps their descriptions and names in case it comes back. A folder that had photos and
    lists none is taken for one whose disk is away, with a red note, and its photos stay on the pages: **I emptied it**
    says that they are gone.
  - **Scanning:** how many photos are read at once, and folder names to skip. A slow disk or share does better with
    fewer.
  - **On the network:** the network paths for **Copy network path**.
  - **Set in the config file:** the photo folders, the catalog folder and the network allow list. They are set only in
    the config, so a mistake on the page can't lock anyone out.
- **Reorganize folders:** moves every photo, video and recording in the watched folders into a folder for its year and
  month (`2016/2016-07`), by the date LineageBox has for it, keeping its name (a second of that name in the same month
  gets ` (2)`). Ticked, **Folders by kind** puts `Photos`, `Scans` (scanned prints), `Videos` and `Recordings` at the
  top, each with its years and months; a photo whose date gives only the year goes in the year's folder, one with none
  in `Undated`. **See where everything goes** shows the new layout, how many files move and a few examples, and moves
  nothing. A photo's own files go with it (its sidecars, Google Takeout's `.json`, a video's 720p copy, a Live Photo's
  clip); every other file goes to `Other files`, under the path it had, and the emptied folders go. The family's
  uploads, historical papers, the Removed folders, ignored folders, a disk mounted inside, and folders with photos the
  worker hasn't read yet stay as they are. Two more, ticked to begin with: **Take away empty folders** removes every
  folder with nothing in it, also those that were empty before; **Delete junk** deletes what other programs leave in
  photo folders that holds nothing of yours (`Thumbs.db`, `desktop.ini`, macOS's `.DS_Store` and `._` files, Dropbox's
  marks, thumbnail caches such as `.thumbnails` and `@eaDir`) rather than keep it in `Other files`, for good. With
  nothing to move, **Tidy now** does only those. LineageBox moves the files itself, so nothing is read again and nothing
  is lost: names, tags, dates and captions stay, what the old folder names said (a date, an event, a place, who is in
  it) and hiding or sharing a folder still go for its photos, and search finds them by those names. It takes minutes;
  the page shows how far it is, and the worker doesn't look through the folders meanwhile. **Put back** undoes the
  latest one that moved files, but for files moved or removed since (junk deleted stays deleted). Other programs and
  backups that know the photos by where they are will find them moved.

  ![Reorganize folders: 1 See where everything goes, 2 the new layout, with how many files move and a few examples, 3 Reorganize now](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/reorganize-folders.png)

- **Schedule:** how often to look for new photos, and when the AI may describe: any time, certain hours and days, or
  paused.
- **AI, speech and faces:** **AI (Ollama)** and **Speech in videos, recordings and stories (Whisper)**: on or off, the
  address, the model, how many at a time, and a connection check; for speech, the **language spoken** (auto, for
  Whisper to tell from the speech, or a code such as en). **Faces:** on or off, and how often to look closely at
  every photo again (every 6 months, every year, or only when you ask), with how many are left.
- **Map:** looking up place names with OpenStreetMap's Nominatim. It is off until you turn it on, because it sends the
  place names (and nothing else) to nominatim.openstreetmap.org. It looks up a few a minute and each name only once, as
  Nominatim's [usage policy](https://operations.osmfoundation.org/policies/nominatim/) asks. That policy allows light
  use only: turning it on is your decision, and an install with thousands of place names, or many installs sharing one
  service, should use another Nominatim (`[places] url`, [configuration](Configuration-reference)). **Look up addresses**
  (on) is the button under the box that [puts photos on the map](Finding-photos#putting-photos-on-the-map): it sends an address
  only when someone presses it.
- **Other photo programs:** XMP sidecars beside the photos (off until you turn them on), and bringing in the names,
  tags, captions and dates other apps left with the photos, with what came in so far ([other photo
  programs](Other-photo-programs)).
- **Tours:** the kinds of tour.
- **Cleanup:** the Blank and blurry cut-off, and how sure Turned photos must be.
- **Browsing:** how long to point at a photo before it shows larger (0 turns that off).
- **Address and HTTPS:** host names, the reverse proxy and the HTTPS certificate ([remote access](Remote-access-and-HTTPS)),
  and whether passkeys can be set up.
- **Updates:** whether to look for a newer version once a day.
- **Usage reports:** what LineageBox may tell its project about itself once a day, a box for each part: how it is set
  up, how big the library is (as ranges), what is used, the AI models, the computer, problems and updates, and the
  country (unticked to begin with). Never anything about your family. Nothing is sent until an admin presses
  **Save** there once; until then the menu shows **Usage reports** to admins. **See exactly what the next report
  holds** shows it word for word, and **Delete what was sent** asks the service to delete every report from this
  LineageBox ([usage reports](Telemetry)).
- **Backup:** the nightly copy of the catalog, on unless you turn it off: where it goes (a folder in the data folder
  unless you name another, such as a second disk or a folder Dropbox or Google Drive keeps in sync), how many to keep,
  and **Back up now**. **Download everything** gives one zip of the family's work (the tree, names on faces, dates,
  tags, captions and comments, the words of documents) that any other program can read ([export](Export-format)); restoring
  a copy is in [installation](Installation-guide#updating-and-backups).
- **Photo frames:** links for a tablet, a TV or a Home Assistant dashboard that show memories, a tour or an album
  without anyone signing in, each with **Turn off** ([photo frames](People-and-the-family-tree#photo-frames-and-tvs)).
- **Family accounts:** **Accounts and sign-in** (with each account's passkeys and passkey links), and **Codes for
  signing in at home**, when accounts are used ([family accounts](Family-accounts)).

---

[← Status page](Status-page) · [User guide](User-guide) · [Keyboard shortcuts →](Keyboard-shortcuts)
