The **Status** page shows:

- what the worker is doing now (and when the AI last described a photo), and its recent activity;
- **Work in progress**: each kind of work (reading new files, finding faces, looking closely at every photo for
  faces, sharpness, the damage check, the search, descriptions, transcripts, chapters, video copies), with a bar of
  how far it is, how many of how many, and the time left at the pace of the last day. The worker notes what is left
  as each pass starts and ends, so the pace counts the hours between passes too; a pass or two after a start it can
  tell. **Not moving lately** means it is waiting for its turn after other steps. The AI's work and transcripts say
  what they wait for instead: the describing hours (with the next start), Ollama or Whisper not answering, a model
  that can't look at pictures, or that they are paused or off; the video copies say when folders are read-only for
  LineageBox. A line above the rows says when the AI's work and transcripts run;
- downloads (face models, Ollama models, Whisper models), while there are any;
- red notes when something needs attention, such as Ollama not answering, a model that can't look at pictures or a photo
  folder that can't be read;
- **Storage**: how full each disk is that holds the watched folders or LineageBox's data folder, and how much of it
  is photos and videos, removed files waiting in the Removed folders (emptying them gives that back), LineageBox's
  previews and catalog (measured once a day), and other files. It turns red when less than a tenth, or less than
  20 GB, is free.
- **Backups**: the last good nightly copy of the catalog (when, where, how big, how many are kept), and a red note
  when a copy failed or none has been made for two days.
- **Alerts**, at the top when there are any: the newest of the admins' alerts from New for you (photos that look like
  private papers, damaged files, a disk nearly full, a service with a problem, a newer version).

It refreshes itself every 10 seconds. The numbers link to their photos (all with GPS, all dated by file time, each
format), and pointing at a line says what it counts. **Check now** starts a worker pass at once.

---

[← AI assistants](AI-assistants) · [User guide](User-guide) · [Settings page →](Settings-page)
