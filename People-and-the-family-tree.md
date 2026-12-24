**On this page:** [Naming faces](#naming-faces) · [The family tree](#the-family-tree) · [A person's page](#a-persons-page) · [Sharing with the family](#sharing-with-the-family) · [New for you](#new-for-you) · [LineageBox on your phone](#lineagebox-on-your-phone) · [Photo frames and TVs](#photo-frames-and-tvs)

## Naming faces

The **People** page lists everyone named, most photos first, with a box to find someone by name, group or relationship
(**×** in it clears it). **No photos**, beside the box, picks out those no photo here shows: people in the family tree
whose photos aren't in the library, people a reading or an import added, and names typed by mistake. They can be opened
and edited like anyone else. **With photos** picks out the rest, and **All** shows everyone again. **Name faces** at its
top asks about the faces still to name, one at a time: the face large, with the whole photo beside it (above it on a
phone) and the face outlined. Recognition learns from the faces you name, so each answer helps it find the rest. (Of a
video's faces of one person, it learns only from the clearest, since a video leaves several looks at the same person,
some of them blurry.)

![Name faces: a face recognized as someone, asking whether it is them, with Yes, Not them and Skip, and the face outlined on its photo](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/name-faces.webp)

- **Is this …?** shows who the face most likely is. **Yes** names it as them; **Not them** says it isn't them, and the
  same face comes back with who else it may be, or a box to type who it is; **Skip** leaves it for later. The keys are
  `y`, `n` and `s` (or `→`), and every button is big enough to tap on a phone.
- The answers about a face have the same words everywhere: **Not them** (it isn't the person it is named, suggested
  or grouped as; on a small face picture it is the **×**), **Don't know** (nobody you know: stop asking; for a group,
  **Don't know them** sets it aside for everyone), **Not a face**, and **Ask the family**. On a group, `d` is Don't
  know them, as it is Don't know on one face.
- A face from a video often has more like it in the same video: the same person turned away, in other light or small.
  They are shown under the face, **ticked**, and every answer you give (a name, **Yes**, **Not them**, **Don't know**,
  **Not a face**) goes to the ticked ones too. Tap a small face to leave it out: it stays unnamed and comes up on its
  own later. The clearest of them is the one asked about, unless someone in the family asked about another of them.
  **Ignore every unnamed face in this video** sets aside all
  those nobody has named yet, for everyone (**Undo** brings them back). Some of them are the same person at a
  glance only, so look before you answer.
- A face nobody looks enough like has a box to type who it is, with the names suggested as you type. **Don't know**
  stops asking you about it; **Ask the family** puts it on everyone's Home under **Who is this?**.
- **Every box for a name works the same way.** As you type, the people whose names fit are listed under it (over it,
  when a phone's keyboard leaves no room below). Click or tap the right one and it is used at once: the face is named,
  or the person added. Where there is more to fill in (adding a relative: what they are to them), it moves on to that.
  Pressing Enter without picking anyone, or **Or someone new** at the foot of the list, adds the name as you typed it:
  someone new, unless it is exactly the name of someone here. So when the person is in the list, pick them from it.
- The faces come in this order: those someone in the family asked about; those in photos with people already named
  that look like someone else (nobody is in a photo twice, so each face is matched to the closest person not yet
  named in that photo); those recognized automatically that nobody has checked, the least sure first; and last,
  groups of faces that look like one person, down to groups of two or three, to name all at once. When a group's
  faces together look like someone already named, it asks **Are these …?** and **Yes** names them all; otherwise the
  folders the photos are in may suggest the name. The buttons at the top go through one kind only. Family members are
  asked only about photos and people they can see.
- **How sure a name is.** A face recognized, or one that looks like someone, says how sure it is: of faces that sure,
  how many are them. It comes from how alike the face is to the person's faces named by hand and how far ahead of the
  next likeliest person they are, measured on faces named by hand, and it never says more than 98%: even of the
  surest, about 1 in 50 is someone else, often a brother or sister. A recognized face that, after more faces are
  named, looks more like someone else is the least sure of its name, so it comes first, and asks about the one it
  looks more like: **Is this …?** says what it was recognized as, **Yes** names it as the one it looks like,
  **No, it's …** keeps the name it was given, and **Neither** says it is neither. The name stays until you answer.
  **Looks like someone** and **Recognized, to check** can say yes to every face at least 98%, 95% or 90% sure at once:
  each then counts as named by you, and recognition learns from it, so pick a bar you trust. **Undo**, in the message
  after, puts them all back.
- A video keeps faces from many frames, so strangers and crowds pile up. On its page, **Ignore the unnamed
  faces** sets aside, for everyone, every face in it that nobody has named or set aside; named and recognized faces
  stay as they are, and **Undo** puts them back.
- **Cleanup → Confirm faces** has the same faces as lists, for going through many at once: **Seen together** (untick
  the faces that aren't them, then confirm; unticked faces are never suggested or recognized as that person again),
  **Photos to finish** (**don't know** sets aside someone nobody knows; on a video, **Ignore every unnamed face in
  this video** sets them all aside at once) and **Unnamed groups** (the **×**, not them, on a face takes out one that
  doesn't belong; **Don't know them** sets aside a group nobody knows; who a group looks like is filled in). Two more
  lists check what was found:
  - **Ages to check:** faces named as someone who can't be them by their age: the photo is dated before they were
    born, or the face looks like a young child's while they were grown up then and the photo's date was set by hand
    or said to be right (otherwise it is under **Suggested dates → Looks too young**). Usually the name is right and
    the photo's date is wrong (see [Dates](Dates)); **Not them** takes the name off, and **Right as it is** stops
    listing one.
  - **Faces missed:** group photos where some faces were found and the AI is sure it sees more people, family photos
    first. **Look for faces again** looks more closely; the photo then leaves the list (**All found** takes it off as
    it is).
- **Cleanup → No faces found** lists the photos where the AI is sure it sees someone but no face was found at
  all, the newest first (hover over one for the description). Tick those with faces to find and press **Look
  again**: the worker looks at them more closely in the background, a few a minute, and recognizes the faces it
  finds. Tick those whose people face away or are too far off and press **No faces to find**: they aren't listed
  again (Undo, or Recent changes, lists them again).
- **How sure the AI is.** A description's count of the people in a photo can be far off (a hundred people at a concert
  with eight in sight), so for these two lists the AI counts again, on its own: how many people, and how many show
  their face. How sure it is comes from the chances it gave each digit of its answer, and a photo is listed only when
  it is at least 80% sure of its count, and not as sure that every face it sees was found (a hand holding something,
  people seen from behind). Each shows its count and how sure, as does the photo's page. It counts only the photos
  whose faces don't add up to their description's count, about a second each on a graphics card, in the describing
  hours (Status shows how many are left), so a list fills as it goes. It is rarely that sure of a group of more than
  three, so Faces missed lists few photos.
- **Every photo is looked at closely** by the worker on its own, in the background, some each pass: the same closer
  look as **Look for faces again**, at twice the size, which finds the small faces the first look misses in group
  photos. A photo where the AI sees people but no face is found is also looked at turned each way: a scan or an old
  photo on its side has its faces found that way, and then shows on **Turned photos**. New faces are recognized where
  they clearly match; a face marked as not a face stays so. A photo looked at closely leaves **Faces missed** and **No
  faces found**. New photos get it a little after they arrive, and **Settings → Faces** says how many are left and
  when to look at every photo again: every 6 months, every year, or only when you ask (**Look again at every photo
  now**). Looking again finds faces in photos turned since, or after an update that looks better.
- Admins' **Find more photos of these people**, on People, names the faces elsewhere that clearly match. The worker
  does it in the background, a minute or so, and the page shows what it found when it is ready.
- A face's look can't tell anyone's age (it takes children for adults), so ages are never used to recognize anyone.
  On the page of someone with no birth date, **Born** may say between which years the photos say they were born, when
  their face looks like a young child's in some of them.
- On a photo, **Fix** next to a wrong name lets you type who the face really is, or pick **not them** to take
  the name off so the face waits to be named. It is never suggested or recognized as the wrong person again. An
  unnamed face that looks like someone not yet in the photo offers their name to click.
- **Check faces** on a person's page lists their named faces, the least alike first, for spotting mistakes, and the
  faces recognized as them, the least sure first, each with how sure: **✓** says one is them (it then counts as named
  by you), **×** that it isn't, and **Yes, the ticked are …** confirms every face left ticked.

Names you give by hand always win: recognition never overwrites them.

## The family tree

Enter only facts on each person's page: parents, children, siblings, partners, sex, and other relationships such as
friends, teachers or pets. Everyday words do ("mom", "kid"), and a family word that looks misspelled is asked about,
because any other word is kept as a label, outside the tree. A couple can be a husband and wife, partners who share a
life without marrying, or a boyfriend and girlfriend, and each of those can be current or former ("ex-wife",
"ex-girlfriend"): say which when you add them, and the page shows it. Only one of them is current at a time; **Mark as a
former partner**, under **⋯** on the partner's card, says they no longer are. Children belong to both of a couple
whether they married or not. Brothers and sisters entered as such share their parents by birth: a parent entered for one
is everyone's, unless they have others entered. A brother with a father of his own is a half-brother, and the mother
stays everyone's. An adoptive or a foster parent is only the child's they are entered for. LineageBox works out the rest
(grandparents, nieces, in-laws, step-family) relative to the person marked **This is me**. Those words work in search,
too.

- The **Family** page shows the family around one person, starting with you; click anyone to put them in the middle.
  **View in classic family tree style** and **A book of this family** are at the top, beside who is in the middle.
  Below the tree, folded away, are everyone by relationship (point at a group to see who is in it, or click it to keep it
  open), friends and pets, groups, and the people not placed yet. Each person's page lists their family from their
  own point of view: their grandparents and grandchildren below the parents and children entered, two generations
  each way, and **The rest of the family** under them opens everyone else, each kind under its own heading
  (great-grandparents, aunts and uncles, cousins, in-laws and so on).

  ![The Family page: 1 Read into the family tree, 2 click anyone to put them in the middle, 3 the classic tree, 4 a book of this family, 5 everyone by relationship, 6 family tree programs, to export or bring in a tree](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/family-page.webp)

- **Not placed yet**, at the foot of the Family page, is everyone with no relationship and no group entered, those
  with no photos first. Open one to say how they're related or to put them in a group. An admin tidying up can take
  someone out of the catalog for good with the **×** on their card; it is offered only for those with no photos at
  all, who are in no part of the family tree and no group, so nothing else is left referring to them — a name typed
  by mistake, or someone a reading or an import added who turned out not to belong. **Undo** in the message that
  follows puts them back.
- **View in classic family tree style** opens the whole line down from one ancestor on a page of its own: drag to
  move around the tree, scroll or pinch to zoom, and **Save as a picture** downloads the whole tree as one large PNG.
  Click someone to put them in the middle; click someone who married in, and the tree changes to the family they come
  from (Back returns to the one before). Double-click someone, or click the one marked, to open their page.
  **Everyone connected**, beside **One line** at its top, shows instead every family linked to this one by parents,
  children and partners on one chart, each person once: those who married in with their own parents and lines, a row
  for each generation. Your own family by blood has the bold frame, and the lines of the families others married in
  from are lighter. A large family makes a wide chart: zoom out, or save it as a picture. **Bloodline**, between the
  two, shows only one person's blood relatives: their ancestors and everyone descended from those, with their
  partners, but not the partners' own parents and families. An aunt's husband is there; his parents aren't. It starts
  with you; click someone to see their bloodline instead.

  ![The classic tree: a click on a grandfather who married in brings his own family's tree, and a click on a grandson brings him to the middle](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/family-tree-clicks.webp)
- **Life events** (births, weddings, moves, graduations, adoption, bar and bat mitzvahs, censuses, probate and more,
  as GEDCOM 7 has them) are on each person's page, with dates as exact as you know them ("about 1950"). For a job, a
  religion, a title and the like, **What** says which. The kinds to add start with **Born**, **Died** and **Married**
  (with a partner), then list every kind from A to Z.
- **Adopted or fostered:** add someone as an adopted son, a foster daughter, an adoptive mother and so on, or change
  **by birth** under **⋯** on a parent's or child's card on their page. Relationships say so ("adoptive mother", "birth
  mother", "adopted son", "foster brother"), and search finds those words. Adoption makes family as birth does (an
  adoptive mother's mother is a grandmother, an adopted son is among the sons); a foster family is family through the
  foster link only ("foster grandmother"). A child can have two birth parents and two adoptive ones, and foster parents
  besides; the tree marks adopted and foster children.
- **Groups** hold people who aren't family: the kids' friends, family friends, a band from a concert. Groups are
  filters on the People page, and searchable. Putting someone in a group asks first whether their own family goes in
  it too: a family friend's wife, children, parents, brothers and sisters, grandchildren and in-laws, those not in it
  yet, each ticked, to untick any who don't belong (**Only …** leaves them all out). Your own family is never on the
  list, not even someone who married into it from theirs. With nobody to ask about, it is done at once.
- **Documents:** mark a photo of a certificate, an obituary or a letter as a document, and link it to the person or
  event it records.
- **Sources** (on a person's page): a book, a website, a census page or a register that bears out what is there, for
  the person or one of their life events, with where in it ("page 12, line 4", or the record's web address). One
  typed again by the same title is the same source. Family tree programs get documents and sources alike.
- **Stories** on a person's page are recordings of the family telling about them: how they met, the farm, the war.
  **Record a story** records with the microphone, or takes a recording you pick; choose **About** to make it a
  story of one of their life events (a wedding's story shows on both partners' pages). Anyone who can see the person
  can record one, up to 30 minutes. Whisper, when it is set up, writes down what is said; whoever recorded a story,
  or an admin, can **correct** its words and title or **take it away** (Undo brings it back for a month). Someone
  with stories can't be removed by mistake: take them away first, or merge the person into whoever it really is.
- **A family book**: **A book of …** on a person's page, or **A book of this family** beside View in classic family
  tree style, makes pages to print or keep as a PDF, a gift for a reunion or a memorial. A person's book has their
  portrait, life story, life events, family, the documents that record them, and their best photos year by year
  (favorites first) with the family's captions; a family's book has everyone descended from that person, a few pages
  each, with a list of contents. **Print or save as a PDF** opens the browser's print window: choose **Save as PDF**
  as the printer. It is made from what you see, as the tree and photos are now.
- **Export** (folded away at the bottom of the Family page, under **Family tree programs**) writes the tree as GEDCOM,
  for Ancestry, FamilySearch, MyHeritage, Gramps and the like: GEDCOM 7.0, or 5.5.1 for older programs. You can include
  each person's portrait (a GEDZIP: the whole photo, with where their face is in it), and leave out living people's
  details and photos for sharing. Life stories go as notes, adoptions as adopted, sources with where in them, and the
  places you put on the map with their coordinates. The documents linked to someone, or to a life event of theirs, go
  along by their title (with portraits, their pictures too). Papers linked to nobody stay out, and so do documents and
  photos only admins see.
- **Import** (admins) brings in a family tree: it reads a GEDCOM file and matches its people with yours, by ID, names,
  birth years and relatives, with the AI's opinion on the unsure ones. You check every match before anything is added,
  and nothing you entered is overwritten unless you choose the file's. **To check**, at the top of the import page,
  lists what may be wrong, with what you can do about each:

  ![To check on the import page: a match to confirm or add as new, one found through the family, and a parent the file and the catalog disagree on](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/import-checks.png)

  - A match that may be someone else: only a first name is the same; their parents, or their children's parents,
    are other people here; the ages can't be (born after their own child, for one); they are in photos named by hand
    from after the file says they died; the import would make someone their own ancestor, or a couple of a brother
    and sister; or one person here is chosen for two in the file. Such a match isn't made by itself. One that is made
    (by you, or found through the family) is marked ⚠ and comes in only once you press **The same person**;
    **Not the same: add as new** undoes it, and that person isn't suggested again. Two in the file who fit one person
    here equally well are both left for you to pick.
  - People the names missed but their families point to: a mother under her married name, a husband known by his
    middle name, matched "through the family" for you to confirm; and the only father someone has here, under
    another name, suggested with **The same person as …**.
  - Where the file and the catalog disagree about someone matched: a birth, death, burial or cremation, a wedding or
    divorce, their sex or their name. Keep what is here, or use the file's (a name changed this way keeps the old one
    as another name). A child who would get another mother or father: keep the one here, put the file's in their
    place, say the two are the same person, or add the file's as an adoptive or foster parent.

  A file saved as UTF-8 or as Unicode (UTF-16) reads as it was written; one in the old ANSEL characters of some 5.5
  programs loses its accents, so save it again as UTF-8 if you can. A date in a year no calendar has (0000, or 9999 for
  "not known") is kept as the file wrote it, but gives no ages. Its sources come in cited where the tree cited them, and
  its places' coordinates put them on the map. Its photos are looked for in your photo folders by file name: one found
  has the person added to it (or, for a record, cites them); one not found is listed on the person's page, under **Files
  another family tree names**, so you can copy it in. A fact LineageBox has no kind for (a description, a custom fact)
  becomes another life event, and a note joins the notes here. When it is done, the page lists where the two disagreed
  and what of the file has no place here.
- **Read into the family tree** (admins; near the foot of the Family page, above family tree programs, or on a
  document photo's page) takes an obituary, a
  wedding or birth announcement, a letter or notes, pasted in or as photos, and the AI lists what it would add: new
  people, other names, life events, parents, partners. Each change is a box to tick. People already in the tree are
  found through their relatives ("his wife Kathy" is the wife the tree has, whatever her first name there), and you
  can pick someone else, add them as new or leave them out. Where the text and the tree disagree, the change is
  offered unticked, with what the tree has. Relatives the text doesn't place (grandchildren whose parents it doesn't
  name), and friends and pallbearers it names, are listed, not added. Your ticks are kept as you click them. Once you
  make the ticked changes, the page shows only what changed, and someone added by mistake can be removed from the tree
  right there; reading it again lists what you left unticked once more. It needs the AI (Ollama) on; it takes a minute
  or two (the page shows an hourglass meanwhile), and a long obituary is read in two halves. If the AI stops answering,
  photos it hasn't copied the text from yet are kept, and **Read it again** goes on with them.

  ![An obituary read into the tree: 1 who each person named is in the tree, 2 the changes for them, ticked, to untick any that are wrong, 3 Make the ticked changes](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/read-into-tree.png)

- **Remove** (under **Edit** at the top of a person's page, for admins) takes someone out of the catalog: added by
  mistake, or a name you don't want any more. Every face named as them loses the name and goes back to the unnamed faces
  (Cleanup → Confirm faces), where it can be grouped, recognized or named as whoever it is; their family links, life
  events and other names go with them. Someone with an account stays until the account is removed. For a few faces named
  wrongly, use **Check faces**; for someone here twice under two names, **Merge**.

## A person's page

Each person's page tells their life, and asks for what it lacks:

- **+ Add to …'s page**, beside their name, lists every way to add to it: their life story, a life event, birth and
  death, another name, a group, the portrait, a relative or friend, a recorded story, a source, and for admins the
  notes. Those already there are ticked. Each opens its form in its place on the page; **Cancel** puts it away.
- **Questions** under their details ask for the few things the page lacks most, most useful first: when they were
  born, who their parents were, where they were born, when they died, their life story, when an event with no date
  was, a recorded story, a source, their portrait. **more ways to add…** opens the list above.
- **Who they are**, at the top: their years beside their name, then when and where they were born and died, their
  name as family tree programs get it, their other names, groups and sex, in words, with how many photos they're in.
  **✎ Edit**, under them, shows the boxes to change all of that in their place, and to rename them; for admins, to
  merge them into someone else or remove them too. Their keys (`b` birth date, `n` rename and so on) open it.
  Each row has its own **Save**. **Close** puts the boxes away, and says first if something typed isn't saved. A birth
  name added under **Other names** makes the name they go by their married name, or one they are also known as, unless
  you have said what kind it is.
- **Their portrait**, beside it: click it (or **Choose the portrait**) to pick, from the faces named as them, the one
  People, the Family page, the tree and exports show: their clearest faces, or a year's. On any photo of them, **☆
  portrait** beside their name makes that face it. Until you choose one, it is their clearest named face.
- **Through the years**, beside **Edit**: their face a year at a time, each photo lined up on the eyes and fading
  into the next. Press **Play** (or `p`), step with ‹ › or the arrow keys (or swipe the face on a phone), or pick a
  year in the strip under it; **Speed** sets how long each year shows, and with a birth date each year says how old
  they were. **Every photo** takes their clearest face each year from any photo (large, facing the camera, sharp,
  named by hand before recognized). **Portraits** takes only photos the AI described as a portrait or a selfie, or
  tagged portrait, selfie or headshot, with nobody else as near the camera: fewer years, but one follows on from the
  next more smoothly. **Another from this year** shows that year's next clearest face, and the browser remembers it.
  Photos with no date of their own, or dated across more than two years, are left out.
- **Life story**: what the family knows of their life, in your own words, shown once there is one. Anyone in the
  family who can see them can write or change it, and an admin can undo it on Cleanup → Recent changes. **Notes**,
  under it, hold where things came from: what reading an obituary added, notes from another family tree.
- **Family**: their parents, then them with their partners and their brothers and sisters, then their children, as
  cards with their faces; click one to open their page. **⋯** on a card changes how they're linked: by birth, adopted
  or foster, a former partner or the one now, the other parent of a child, or not related this way. A parent not
  entered yet is an empty box: click it to add them. Beside them on a wide screen, **Also in the family** has the
  grandparents and grandchildren worked out from these, and the rest of the family when asked.
- **Life, by age**: their life events (with the documents and sources that bear each out) and their photos, grouped
  by how old they were, from their first year on, with photos from before they were born or after they died, and
  those with no date, apart. They come ten years at a time (ages 20 to 29, or the 1940s), the years side by side, each
  as wide as its photos need. Open a group to see its photos; someone with only a few photos has them all open.
  Without a birth date, the groups are years. **✎** beside an event changes or removes it there; events with no date
  yet are listed at the end, under **No date yet**. **+ Add a life event** is beside the heading.
- **Stories**, **Sources** and **Documents**, as above: stories and sources show once there is one.

Keys on a person's page: `b` birth date, `e` add a life event, `1`–`9` change one, `r` add a relative, `l` write the
life story, `u` add a source.

## Sharing with the family

With [family accounts](Family-accounts), relatives sign in with Google or a passkey (the lock of their own phone or
computer, from a link an admin sends them) and see their own branch of the tree and the photos
its people are in. They name faces, add relatives and events, fix dates and upload their own photos. **Who is this?**
on a face asks everyone who can see the photo, and those faces lead their Home page. Admins see every change under
**Cleanup → Recent changes**, with undo.

Members also share: a folder of their uploads, one photo they uploaded, or a tour or album they made, with one relative's
account or with everyone who has one. Whoever it is shared with sees those photos, including those from outside their
own branch, and a shared folder keeps sharing what is added to it later. **Folders** lists a member's uploads, what is
shared with them and what they share; admins find everything anyone shares there too, and can share any folder or tour.

A couple need not share with each other at all: unless an admin turns **Partners see what each other adds** off
(Settings → Family accounts → Couples), two people marked as current partners in the family tree see each other's
albums, tours, journeys and uploads as soon as either adds one.

## New for you

The bell at the top of every page counts what happened since you last looked, and opens **New for you**:

- something shared with you (or with everyone);
- **Who is this?** asked about a face in a photo you can see (not your own questions, and not once the face is named
  or you said you don't know them);
- new photos of your family, once the worker has looked for the faces in them (with a few of them; the line opens
  all of them). A member is told only of photos they can see; their own uploads aren't news to them;
- new documents of your family's history in **Historical**, once they have been read (not ones you uploaded);
- words someone wrote under a photo you uploaded, are in, or wrote on before.

Admins also see **alerts**, which are on the Status page too: photos that look like private papers, files the check
found damaged, a disk nearly full
(again each week while it stays so), a service with a problem (the AI's model missing, describing or transcribing
failing, videos that can't be converted, a backup that failed), Ollama not answering for three days, and a newer
version of LineageBox.

What each person sees is checked when the page is shown, against what they may see then: a share that was stopped, a
photo an admin hid or a comment taken away no longer shows. Opening the page marks everything on it as seen; each
account has its own. Without family accounts the house has one list, as an admin. Nothing is emailed or sent to
phones: it is all on this page. Lines older than 90 days are deleted.

## LineageBox on your phone

Over HTTPS ([remote access](Remote-access-and-HTTPS)), a phone can put LineageBox on its home screen like an app, with no app
store: in Chrome on Android, the menu → **Install app** (or **Add to Home screen**); on an iPhone, Safari's Share →
**Add to Home Screen**. It then opens without the browser's bars, and starts faster: the site's own script, styles
and icons are kept on the phone. Pages and photos are always fetched from LineageBox, so signing out, or an account
switched off, works as it always has; with no connection, a page says LineageBox can't be reached.

On Android, once installed, and with family accounts, LineageBox is in the gallery's **Share** menu: pick photos or
videos, share them to LineageBox, and Upload opens and sends them into your uploads folder. A photo shared again is kept
once (Upload says it is already here). Over plain http at home nothing of this is offered, and every page works as
before.

## Photo frames and TVs

An old tablet, a smart TV's browser or a Home Assistant dashboard can show memories, a tour or an album full screen,
one photo
at a time with a slow fade, its date and caption small at the foot, and videos playing silently. It asks for its
photos again every half hour and keeps going while LineageBox restarts; where the browser allows it (over HTTPS) it
keeps the screen on, and elsewhere set the device's screen never to turn off. A tap or click anywhere on it (or → on a
keyboard) shows the next photo at once, to look through them all before you share its link.

- **On a device someone signs in on**, open `/photo-frame` for your own memories (this week in earlier years, then
  the best of other years), or **As a photo frame** on a tour's page.
- **On a device nobody signs in on**, an admin makes a link under **Settings → Photo frames**: a name, what it shows
  (memories as one account sees them, or the whole library's; a tour, as whoever made it sees it; or an album, in its
  order and with its captions), how long each
  photo stays, and whether it works only on the home network (ticked unless it's for another house). The link is shown
  once, with a QR code a tablet's camera can open; in Home Assistant, put it in a **Webpage** card. A link opens its
  frame and the photos on it, nothing else of the site, and never shows a photo hidden from family members. **Turn
  off** stops it at once; the list says when each was last used and from where.

  ![A new photo frame link, shown once, with its QR code](https://raw.githubusercontent.com/mutilator/LineageBox/main/docs/screenshots/photo-frame-link.png)

---

[← Getting around](Getting-around) · [User guide](User-guide) · [Finding photos →](Finding-photos)
