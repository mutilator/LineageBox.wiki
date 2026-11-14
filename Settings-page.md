Changes here apply without a restart. They are kept in the catalog, so the web UI and the worker both see them, and
they win over `.env` and config files. On a new LineageBox, [the first steps](Getting-around#the-first-steps) on Home point to the
parts to set first (the watched folder, the AI). Light or dark is not here: each browser chooses its own, under
the round button at the top → Colours.

The menu at the side shows one part at a time (on a phone, it is above the settings):

- **Folders:**
  - **Watched folders:** browse the photos and press **Watch**, or paste a network path. **Stop watching** hides a
    folder's photos but keeps their descriptions and names in case it comes back.
  - **Scanning:** how many photos are read at once, and folder names to skip. A slow disk or share does better with
    fewer.
  - **On the network:** the network paths for **Copy network path**.
  - **Set in the config file:** the photo folders, the catalog folder and the network allow list. They are set only in
    the config, so a mistake on the page can't lock anyone out.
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
  service, should use another Nominatim (`[places] url`, [configuration](Configuration-reference)).
- **Other photo programs:** XMP sidecars beside the photos (off until you turn them on), and bringing in the names,
  tags, captions and dates other apps left with the photos, with what came in so far ([other photo
  programs](Other-photo-programs)).
- **Tours:** the kinds of tour.
- **Cleanup:** the Blank and blurry cut-off, and how sure Turned photos must be.
- **Browsing:** how long to point at a photo before it shows larger (0 turns that off).
- **Address and HTTPS:** host names, the reverse proxy and the HTTPS certificate ([remote access](Remote-access-and-HTTPS)),
  and whether passkeys can be set up.
- **Updates:** whether to look for a newer version once a day.
- **Backup:** the nightly copy of the catalog, on unless you turn it off: where it goes (a folder in the data folder
  unless you name another, such as a second disk or a folder Dropbox or Google Drive keeps in sync), how many to keep,
  and **Back up now**. **Download everything** gives one zip of the family's work (the tree, names on faces, dates,
  tags, captions and comments) that any other program can read ([export](Export-format)); restoring a copy is in
  [installation](Installation-guide#updating-and-backups).
- **Photo frames:** links for a tablet, a TV or a Home Assistant dashboard that show memories, a tour or an album
  without
  anyone signing in, each with **Turn off** ([photo frames](People-and-the-family-tree#photo-frames-and-tvs)).
- **Family accounts:** **Accounts and sign-in** (with each account's passkeys and passkey links), and **Codes for
  signing in at home**, when accounts are used ([family accounts](Family-accounts)).

---

[← Status page](Status-page) · [User guide](User-guide) · [Keyboard shortcuts →](Keyboard-shortcuts)
