# People Media Log — D'Alessio Family Tree

The log of every person on the tree and their images. The tree sources
portrait and album images from [`people-media.json`](people-media.json)
in this repo; this page is the human-readable companion.

Generated Dec 31, 2026 from the PEOPLE and ALBUM data in `index.html`.

## Counts

- People on the tree: **184**
- With a portrait image: **28**
- Without a portrait yet: **156**
- People tagged in album photos: **29**
- Album photos total: **53**

## Photo intake: the Drive drop folder

Cris does not need to touch this repo to add photos. Dump them in the
Google Drive drop folder and Codsworth does the rest:

**📥 Tree Photo Drop — Codsworth grabs from here**
https://drive.google.com/drive/folders/1uRg6s0ovJxZlg6-eOgSduSiLP7A4ocnY
(inside The D'Alessio Family Archive; see the START HERE txt in there)

Workflow: Cris drops photos in that folder, ideally named with the
person's name or with a note of who is in each photo and where it came
from. Codsworth grabs them, logs name + image in `people-media.json`
(portrait / albumImages, imageSource, consentStatus, notes), adds the
approved photos to `photos/` or `photos/album/`, pushes, and verifies
the live tree shows them. Nothing goes live for living people or
minors without recorded consent (see Privacy and consent below).

## How to add or replace a person's image

1. Put the image file in `photos/` for a portrait, or `photos/album/`
   for an album photo. Name it after the person's id, lowercase, no
   spaces: `photos/jessica.jpg`, `photos/album/sestino-rosina.jpg`.
   JPG, roughly square for portraits, under ~500 KB if you can.
2. Open `people-media.json`, find the person by `id` (never rename an
   id — it is how the tree matches the log to the person), and set
   `portrait` to the new path, or add the path to `albumImages`.
3. Fill in the log fields for that person:
   - `imageSource` — who gave the image / where it came from, with date.
   - `consentStatus` — `granted`, `not-asked`, `unknown`, or `declined`.
   - `notes` — anything worth remembering (who else is in it, cropping).
4. Commit/push the image and the JSON together. The tree picks it up on
   next load. The `photo` fields embedded in `index.html` are only a
   fallback if the JSON cannot load, so the JSON is the place to edit.

To remove an image, set `portrait` back to `""` (and note why), rather
than deleting the person's entry. Every person keeps an entry, image or
not, so the log doubles as the missing-photo checklist.

## Privacy and consent

- Living people: only publish an image with their recorded consent
  (`consentStatus: "granted"`, source and date in `imageSource`).
- Children under 18: no image, and no real name on the public tree,
  until a parent confirms. Placeholder entries stay imageless.
- No facial recognition or face matching to identify people in photos.
  A person is tagged only when family has named them.
- Anyone can ask for their image to come down; set `portrait` to `""`,
  mark `consentStatus: "declined"`, and remove the file.

## People with a portrait (28)

| Person | id | Portrait | Album photos |
|---|---|---|---|
| Vincenzo 'Vincent' D'Alessio | `vincent-sr` | `photos/vincent-sr.jpg` | 2 |
| Rosaria Cappelli | `rosario-sr` | `photos/rosario-sr.jpg` | 1 |
| Annina 'Annie' D'Alessio | `annie` | `photos/annie.jpg` | 2 |
| Ettore 'Edward' D'Alessio | `edward` | `photos/edward.jpg` | 2 |
| Giovina D'Alessio | `giovanno` | `photos/giovanna.jpg` | 1 |
| Alfredo 'Alfred' D'Alessio | `alfred` | `photos/alfred.jpg` | 10 |
| Simone Hébert | `simone` | `photos/simone.jpg` | 10 |
| Vincent D'Alessio | `vince` | `photos/vince.jpg` | 9 |
| Sylvia May Dickenson | `sylvia` | `photos/sylvia.jpg` | 1 |
| Gerald D'Alessio | `gerry` | `photos/gerry.jpg` | 14 |
| Lorraine Lucienne Ruest | `lorraine` | `photos/lorraine.jpg` | 19 |
| Judy D'Alessio | `judy` | `photos/judy.jpg` | 4 |
| Andrea Kendall | `andrea` | `photos/andrea.jpg` | 1 |
| Kaitlin Kendall | `kaitlin` | `photos/kaitlin.jpg` | 2 |
| Christina Kendall | `christina` | `photos/christina.jpg` | 1 |
| Dale D'Alessio | `dale` | `photos/dale.jpg` | 2 |
| Gary D'Alessio | `gary` | `photos/gary.jpg` | 1 |
| Melanie D'Alessio | `mel` | `photos/mel.jpg` | 1 |
| Braden D'Alessio | `braden` | `photos/braden.jpg` | 1 |
| Taylor D'Alessio | `taylor` | `photos/taylor.jpg` | 1 |
| Mark D'Alessio | `mark` | `photos/mark.jpg` | 7 |
| Elena Ramirez | `elena` | `photos/elena.jpg` | 1 |
| Cristobal D'Alessio | `cris` | `photos/cris.jpg` | 6 |
| Alexander D'Alessio | `alex` | `photos/alex.jpg` | 2 |
| Augustino 'Augustine' D'Alessio | `augustine` | `photos/augustine.jpg` | 1 |
| Norman D'Alessio | `norman` | `photos/norman.jpg` | 1 |
| Sestino D'Alessio | `sistine` | `photos/sistine.jpg` | 1 |
| Antonietta Cocchi | `rosario-sistine` | `photos/rosario-sistine.jpg` | 1 |

## People tagged in album photos but with no portrait (1)

- Alfred 'Fred' D'Alessio (`fred`) — 1 album photo

Everyone else (155 people) has no image yet; they are all listed in
`people-media.json` with an empty `portrait`, ready to fill in.
