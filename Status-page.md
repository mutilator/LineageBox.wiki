The **Status** page shows:

- what the worker is doing now, and its recent activity;
- how far the descriptions are, with the pace and the time left;
- what is waiting at each stage;
- downloads (face models, Ollama models, Whisper models);
- red notes when something needs attention, such as Ollama not answering or a model that can't look at pictures;
- **Storage**: how full each disk is that holds the watched folders or LineageBox's data folder, and how much of it
  is photos and videos, removed files waiting in the Removed folders (emptying them gives that back), LineageBox's
  previews and catalog (measured once a day), and other files. It turns red when less than a tenth, or less than
  20 GB, is free.
- **Backups**: the last good nightly copy of the catalog (when, where, how big, how many are kept), and a red note
  when a copy failed or none has been made for two days.
- **Alerts**, at the top when there are any: the newest of the admins' alerts from New for you (damaged files, a disk
  nearly full, a service with a problem, a newer version).

It refreshes itself every 10 seconds. The numbers link to their photos (all with GPS, all dated by file time, each
format), and pointing at a line says what it counts. **Check now** starts a worker pass at once.

---

[← Cleanup](Cleanup) · [User guide](User-guide) · [Settings page →](Settings-page)
