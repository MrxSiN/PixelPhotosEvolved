# People & Contacts (1.2.0-dev)

Link a Google Photos face group (People & pets) to a phone contact and use the group's featured face photo as the
contact's picture. Photos' account menu > Pixel Photos Evolved > **People & Contacts** (under Library Manager).
The module needs **Google Photos and Google Contacts** in its scope: Google Contacts is the app that writes the photo.
Without Google Contacts the row is not shown (see [When the row is hidden](#when-the-row-is-hidden)).
**Phone by Google** is optional and used for one thing: with it, the calling-card editor opens the linked person's photos (see
below). It needs no permission from PPE, and every other part works without it.

Generators: `build/tools/ui192.py` (strings `build/tools/ui192_strings.py`), then `build/tools/ui194.py` for the options
sheet and the calling card, then `build/tools/ui195.py` for the page motion, swipe to dismiss, the provider writer, automatic
sync, the hidden row and the links backup, then `build/tools/ui196.py` for the shared page timing, the switch in the options
sheet and the contact picker, then `build/tools/ui197.py` for the permission dialog. Everything below was checked on the Pixel 8
Pro with Google Photos 8.4.0 (versionCode 52841751) and Google Contacts 4.94 on 2026-12-19, unless it says NOT RUN.

## What Photos keeps about face groups

Photos' own database `databases/gphotos<account>.db`, table `search_clusters`, rows with `type = 0` (people and pets).
On the test library: 809 rows, 569 with `visibility = 1` (the others are hidden faces), 201 named, 11 pets.

| Need | Where | Notes |
|---|---|---|
| Stable identifier | `cluster_media_key` (`AF1Qip...`, `UNIQUE`) | The group's server key. Mappings use it, never the name. |
| Name | `label` | Empty for unnamed groups. |
| Pet | `is_pet_cluster` | Pets get no name suggestions; manual linking works. |
| Featured face photo | `iconic_image_uri` | An `lh3.googleusercontent.com` face crop. `=s<px>-c` gives a square crop of that size (checked: 96, 512, 1024 px). Without the account's token every size answers HTTP 403 with a placeholder image, so PPE fetches it the way Library Manager fetches thumbnails (`ppeThConn`: the token Photos' own account grants for `photos.image.readonly`, used inside Photos and never stored or sent anywhere else). |
| Photo count, order | `search_results` rows per `search_cluster_id` | Named groups first, then by photo count. |
| Hidden | `visibility`, `hide_reason` | Only visible groups are listed. |

The `peopleCache_*.db` files are Google's social-graph cache (sharing suggestions), not face groups. `face_details`,
`pfc_face`, `cluster_kernel` and the on-device clustering tables are empty on this phone: grouping is done by the server.

Not used, and why:
- **Photos' internal face-group repository, image loader and person-page menu.** The database already has the identifier,
  the name and the featured photo, so no obfuscated Photos class is needed, and no DexKit rule was added. A person-page
  menu entry would need verified symbols for that menu (not looked for in this round). The People & Contacts page does
  everything those menu items would do.
- **A deep link to an unnamed person.** `https://photos.google.com/search/<cluster_media_key>` opens Photos' Search page,
  not the person (checked). **Open in Google Photos** therefore uses `/search/<name>` for named groups (a link Library
  Manager already uses) and the People & pets page (`/people`) for unnamed ones.

## Contacts: permissions and who writes

Checked with `dumpsys package` on Photos 8.4:
- Photos declares and holds **READ_CONTACTS** (granted by the user). Reading contacts inside Photos is therefore allowed.
- Without READ_CONTACTS, PPE shows Android's own permission dialog when People & Contacts opens (once per run of Photos), when
  an action needs contacts (link, sync, restore), and from **Allow contacts access**. After two refusals Android shows no
  dialog any more; the message "Contact permissions required" stays, and the user can allow it in Android's app settings.
- Photos declares **no WRITE_CONTACTS**. Code running in the Photos process may not write contacts, and PPE does not try.
- The PPE APK has no activities, services or providers of its own (its manifest only has `<application hasCode>`); an
  own component with its own contacts permission would need component support in the XAX Android target first.

Google Contacts declares and holds WRITE_CONTACTS, and it is the module's second scope (`META-INF/xposed/scope.list`:
`com.google.android.apps.photos`, `com.google.android.contacts`, `com.google.android.dialer`). PPE asks it through a call to
one of Google Contacts' own exported content providers: method `io.github.mrxsin.pixelphotosevolved.people`, argument
`ping` or `write`, extras `uri` (the linked contact's lookup URI) and `photo` (image bytes; empty = remove the photo). No
screen opens. PPE finds the provider at run time: it lists the exported providers of the installed Google Contacts and keeps
the first one that answers `ping`. In Google Contacts one hook on `ContentProvider.call` (exception mode protective) handles
that method and passes every other call on unchanged:
- it acts only when the packages of `Binder.getCallingUid()` contain `com.google.android.apps.photos`. The system sets that
  uid, so another app cannot use the hook ("photo request not from Google Photos, ignored");
- it picks the contact's raw contact (a Google account's first, else a local one such as the profile, else the first),
  checks that the bytes decode as an image, and writes them as that raw contact's Photo row (`data15`, primary and super
  primary; an existing Photo row is updated, an empty request deletes it). The Contacts Provider makes the thumbnail and
  display photo in the same call and the change syncs like an edit in the app.

The user's tap on **Sync contact photo**, **Restore original photo** or the confirmed **Sync all**, or the **Automatic sync**
switch, is the consent for each write. After the call, PPE reads the contact's `photo_id` and `photo_file_id`: only a change there counts as success
("Photo synced"); otherwise the row says "Photo not applied".

Why not the Contacts editor: Google Contacts 4.94 drops a Photo row passed as `ContactsContract.Intents.Insert.DATA` in
both its quick editor and its full editor (checked: the editors open without the new photo, and the profile's photo ids
did not change after Save). `ACTION_ATTACH_DATA` makes the user pick the contact again. Builds before this one started the
editor with an extra that the hook picked up; that needed Photos in front, so it could not work for automatic sync.

## Automatic sync

A switch at the top of the overflow sheet, off by default (preference `people_auto_sync`). When it is on, PPE syncs without a tap:
- links that were never synced, and links whose featured photo URL changed since the last sync (**Needs sync**);
- after a person is linked, when the page loads, when the switch is turned on, and when Photos comes to the front (at most
  every 15 minutes, 5 seconds after the start).

It does not touch a contact photo that was changed by hand or an original that was restored. Each featured photo is tried
once per run of Photos, so a failing one cannot loop (after a network failure it is tried again when Photos has restarted). Every sync follows the steps below, with the backup of the original
first. Photos has to run: there is no background job while Photos is closed.

## When the row is hidden

PPE cannot read the module's scope, so it asks Google Contacts (`ping`) each time the account menu is built. Without an answer
the **People & Contacts** row is hidden and nothing is loaded or synced; links stay stored. The last answer is kept in
`people_contacts_seen`, so the row does not flicker. After Google Contacts is added to the scope it has to restart once (force
stop it, or restart the phone) before it answers.

## Back up and restore links

Overflow button > **Back up links** saves one JSON file where the user chooses, through Android's file picker.
**Restore links** reads such a file. Use it after clearing Photos' data, reinstalling, or on a new phone.

```
{"ppe_people_links": 1, "links": [{"k": face group key, "m": mapping, "p": original contact photo, base64}]}
```

- It holds the links of the account Photos shows. The file contains contact names and photos and is not encrypted: keep it
  private.
- Restore adds links and never replaces one: a face group or a contact that is linked already is skipped. The file is limited to
  64 MB, only the known mapping fields are taken, and an original must decode as an image. An unusable file says "Couldn't
  use this file" and changes nothing.
- A link stays "Photo synced" only when the contact still has the photo of that sync; otherwise it is linked and in **Needs
  sync**. "Original photo restored" stays as it is. The original photos are written back, so **Restore original photo** works
  after a restore.
- The contact is found by its lookup key, as on every load. On another phone that works for contacts synced with the same
  Google account.

## Mappings

SharedPreferences `ppe_people_v1` in Photos' private storage. Key `<account id>|<cluster_media_key>` (one Photos account's
links never show for another). Value (JSON):

| Field | Meaning |
|---|---|
| `lk`, `cid` | Contact lookup key and contact id. The lookup key finds the contact again after its id changes; both are refreshed on every load. |
| `cn` | Contact name, for display only. |
| `st` | 0 linked, 1 synced, 2 waiting for Contacts, 3 not applied, 8 original restored. "Contact no longer available", "Featured photo changed", "Contact photo changed manually" and "Contact permissions required" are worked out on each load and never stored (a contact that comes back is found again). |
| `url`, `h` | Featured photo URL and SHA-256 of the image bytes last applied. |
| `pf` | The contact's photo key (`photo_id:photo_file_id`) after that apply: a different key later = **Contact photo changed manually**. |
| `pu`, `ph`, `pb`, `pt`, `rk` | The pending apply: URL, hash, photo key before, time, and whether it is a restore (`rk` 1). |
| `bk` | Original photo: `f:<file>` in `files/ppe-people/`, or `none` (the contact had no photo). Absent = not backed up yet. The same value is also kept per contact under `bk|<account>|<sha256(lookup key)>`, so linking the same contact again later finds the original instead of saving the face photo as one. |
| `t` | Last successful sync (ms). |

Rules: one contact per face group and one face group per contact (linking a contact that is already linked elsewhere is
refused). Picking the same contact again keeps the state; a different contact starts fresh. Unlink removes only the
mapping; the contact and any backup stay. **Remove all links and backups** deletes every mapping (all accounts) and
`files/ppe-people/`; Photos and contacts are not changed.

## Sync, step by step

1. The current row's mapping and contact (by lookup key). Contact gone: "Contact no longer available".
2. The featured photo at twice the Contacts Provider's display-photo size (the provider scales it down once) (`DisplayPhoto.CONTENT_MAX_DIMENSIONS_URI`, 720 px
   when it does not answer), `=s<2px>-c`. Not HTTP 200, not an image, or smaller than 64 px: "Featured photo unavailable".
3. SHA-256 of the bytes. Same hash as the last apply and the contact's photo unchanged: "Contact photo is up to date".
4. First sync of this contact: its current full-size photo is saved to `files/ppe-people/<account>-<sha256(lookup key)>.jpg`
   (`none` when it has no photo). An existing backup file of that contact is never overwritten. If saving fails, the sync
   stops ("Couldn't back up the current contact photo").
5. The pending apply is recorded and the request goes to Google Contacts, which writes the photo and answers.
6. The page reloads and the photo key
   decides between "Photo synced" and "Photo not applied". A "not applied" row is checked again on every load for 10
   minutes and turns into "Photo synced" if a write arrives late.

**Sync all** asks first ("Sync n contacts?"), then syncs each linked person in **Needs sync** (never synced, or featured
photo changed), one after another. **Restore original photo** writes the saved original back the same way; if the contact
had no photo, its photo is removed. A restore is verified the same way and then shows "Original photo restored"; such a
row is not in **Needs sync**, so Sync all does not put the face back over the original.

All work runs on one background thread per page (never two at once); every worker is guarded, so a failure is logged and
never ends Photos. Logs (`PixelPhotosEvolved`, in both apps) carry counts and states only, never names, numbers or keys; a
failure logs only the exception's class (`People & Contacts failed: <class>`), because messages can contain a contact URI.
Sync, Restore and Link say "Contact permissions required" when Photos may not read contacts.

## Calling card: straight to the person's photos

For a contact with a synced photo, **Calling card** > **Google Photos** opens that person's photos instead of the overview.
**Calling card** in the person's sheet opens the contact in the contacts app with the hint "Tap Calling card, then Google
Photos"; starting from Google Contacts works the same. PPE picks no photo and saves no card.

Phone's **Google Photos** button does not open the Photos app. It opens Phone's own `GooglePhotosBottomSheetActivity`,
which gets the library from Google's server and lists the named people under **People & pets**.

1. **In Photos**, every load of the People & Contacts page writes `{contact name: face group name}` for the links in state
   "Photo synced" to `<cache>/<path>/ppe-people.json`, where `<path>` is the first `cache-path` of Photos' own
   `FileProvider`, read from its metadata at run time. Contact names are trimmed, with single spaces, in lower case. Two
   linked contacts with one name, unnamed groups and names used by two groups are left out. Phone alone gets read access
   (persistable, so it survives a restart once Phone has used it). Without synced links the file is deleted.
2. **In Phone**, one hook before `OnboardingFlowActivity.onCreate` reads the contact's name from field 1 of the launch
   argument (`OnboardingFlowArgument`, protobuf) and looks it up on a background thread. The launch is not changed.
3. A hook after `GooglePhotosBottomSheetActivity.onCreate` acts only when the calling-card editor started the sheet and the
   name was found. It reads the sheet's own accessibility nodes (public `AccessibilityNodeInfo` calls, no obfuscated
   names) and taps the person's tile. If the person is not among the first tiles it opens the people list and pages
   through it. It works from the tiles' structure, not their language, and stops at the first hit, at the end of the list,
   when the sheet closes, or after 150 steps. **Back** goes to the people
   list, then to the overview, and nothing is opened again.

Every hook is contained: without the file, the grant or a match, Phone behaves as it does without PPE.

Limits: Open the People & Contacts page once after installing, and after a restart if Phone had not used the file yet. The
match is by name on both sides, so another contact with exactly the same name opens the same person. The links are those of
the account Photos shows; Phone's sheet uses the account of the contact card. If Android clears Photos' cache, open the
page again.

## Suggestions

In the contact picker your own profile ("Me") comes first, labelled **Your profile**. Then contacts whose name matches the
face group's name: **Same name** (equal after Unicode NFKD, accents dropped, lower case, single spaces), then **Similar
name** (one name contains the other, both at least 3 characters). A phone number or email is shown under each contact, so
contacts with the same name can be told apart. Nothing is linked until the user picks a contact. Pets and unnamed groups
get no suggestions. Matching runs on the phone.

## The page

The page follows Google Photos and Material 3 Expressive: the same lowest-container cards on the sheet surface as Photos'
account menu, Photos' own icons, colours from Photos' theme (so it follows light, dark and dynamic colour).

- A large title with the number of face groups under it.
- A summary card: **Linked**, **Needs sync** and **Problems** as one connected group of tiles (a tile takes its colour only
  when its count is not 0; a tap filters the list), and a large **Sync all** button. **Allow contacts access** appears
  in this card while Photos has no contacts permission.
- A search field and filter chips that show their counts. The selected chip is a full pill, the others are outlined.
- The face groups as one segmented list (24 dp outer corners, 6 dp inner, 2 dp gaps). Each row has the featured face,
  the name, and for a linked group the contact's name, a status pill (primary-container colours for synced, tertiary for
  needs sync, secondary for waiting, error colours for problems) and the contact's picture as a badge on the face.
  The row's quick button links (not linked) or syncs (needs sync); a tap on the row opens its sheet. A filter with no
  match shows "No matching people".
- The row's sheet: the featured face and the contact's picture joined by a link icon, the name, the contact and status,
  the main action as a large button (Sync contact photo, or Link to contact) and the other actions as one group, Unlink
  in the error colour.
- The contact picker is an almost full-height sheet. On top, the person's face in a wavy shape and an open place (or the
  contact linked now) with a link between them; the shapes slide together when the sheet opens and turn slowly. Suggestions are
  large cards with the contact's picture and the reason. All other contacts follow as one list with their pictures, or a letter
  on a colour when there is none. The **Search contacts** field floats at the bottom, above the keyboard, and filters names,
  numbers and emails as you type.
- A contact that belongs to another person is dimmed and has no link button; a tap says so and changes nothing.
- After a pick the contact's picture flies from its place, meets the person's face in the middle, and "Linked to contact"
  appears; then the sheet closes. The link is stored at the tap, not at the end of the motion.
- The overflow button at the top right opens a sheet with **Automatic sync**, **Back up links**, **Restore links**, the diagnostics and **Remove all
  links and backups**, so none is behind the list.
- It is a page of the account menu with the same motion as every other PPE page (Backup, its Reclaim page, Library Manager, Compatibility):
  Material's shared axis, 300 ms in all. The old page leaves in 90 ms, starting at the tap, then the new page is built and enters in
  210 ms; Back reverses it. The list is loaded when the menu opens. The page enters with the first six people, and the rows up
  to 100 are added in small steps after it has arrived, so a long list does not delay it.
- The person's sheet, the contact picker and the options sheet follow a finger pulled down and close past a third of
  their height or on a fast swipe. A list inside scrolls to its top first.
## Diagnostics (overflow button)

- People data: Compatible with the number of face groups, or Not compatible when Photos' table does not answer.
- Contacts access: Allowed, or "Contact permissions required" (the **Allow contacts access** button in the summary card
  opens Photos' own permission dialog).
- Contact photos: written by Google Contacts, with a reminder that it must be in the module's scope.

## Evidence (Pixel 8 Pro, Photos 8.4.0, Google Contacts 4.94, 2026-12-19, build 1.2.0-dev storeRoot 5eeeed7c…)

EXECUTED:
- The account menu shows People & Contacts between Library Manager and Compatibility & diagnostics; it opens the page
  (568 face groups loaded, about 0.4 s).
- Google Contacts with the module in scope logs "Google Contacts photo writer ready".
- Link the phone owner's face group to the profile (Your profile), then Sync contact photo: "Google Contacts wrote the
  photo", "apply verified", row "Photo synced" with the face as the contact picture; profile `photo_file_id`
  …161 → …162. No editor was shown.
- Restore original photo: "restore verified", row "Original photo restored", the original picture back (`photo_file_id`
  …163: the backup written again).
- The same intent from `adb` (not Photos): refused, photo unchanged.
- Without Google Contacts in scope (before it was enabled): the editor opened without the photo, Save changed nothing,
  row "Photo not applied".

NOT RUN: Sync all over several contacts; a contact with more than one raw contact; a read-only account; a contact with
no photo (restore that removes the photo); a deleted or merged contact; a renamed or merged face group; a second Photos
account; Android below 16; the Pixel 11 Pro release build.

## Evidence: the redesigned page (Pixel 8 Pro, Photos 8.4.0, 2026-12-19, build 1.2.0-dev storeRoot 1a198047…)

EXECUTED: the page opens from the account menu and loads 568 face groups ("face groups 568, linked 1, contacts readable 1",
no exception in the log); the summary tiles, chips with counts, segmented rows with the contact badge and status pill,
the diagnostics at the end and the Remove all button render in the dark theme; the Problems tile filters the list and
shows "No matching people"; the row sheet opens with the face, the contact picture, the status and every action; the
contact picker sheet opens from Change linked contact and typing "ash" filters it to three contacts; Back closed the
picker without linking anything.

EXECUTED on the same build, on the profile contact (with the user's approval): **Sync contact photo** from the row's sheet
logged "Google Contacts wrote the photo" and "apply verified", the profile `photo_file_id` went …163 → …164, and the row
showed "Photo synced" with the face as the badge; **Restore original photo** from the sheet logged "restore verified",
`photo_file_id` …164 → …165, and the row showed "Original photo restored" with the original picture as the badge.

NOT RUN on this build: Link and Unlink through the new sheet, and the rows' quick Link and Sync buttons (the same
actions, started from another button); the light theme; a phone without contacts permission (the button
in the summary card); right-to-left languages.

## Evidence: sharper faces (Pixel 8 Pro, Photos 8.4.0, 2026-12-19, build 1.2.0-dev storeRoot 3e47c852…)

Report: faces looked low resolution.
- MEASURED: a featured face URL at `=s0` returns 2133x2560 px (rows 0 and 9; `=s1024-c` 1024x1024, `=s168-c` 168x168).
  The crop is upscaled on the server from a small face region, so detail is limited by the source photo, as on Photos' own People page.
- EXECUTED: page faces now load through People's own loader `ppePcImg` (fetch at 2x the view's pixels through `ppeThFetchD`,
  filtered downscale, full colour). Before, they came from Library Manager's grid loader, which keeps RGB_565 and banded skin tones.
  568 face groups loaded, no exceptions; a 1:1 crop shows no banding and the same detail as Photos' own avatar.
- EXECUTED: Sync on the profile contact fetches `=s1440-c`: "Google Contacts wrote the photo", "apply verified",
  photo_file_id …165 → …166, stored photo 720x720, 48.5 KB (36–37 KB at the 1x fetch). It is still soft because of the source crop.

NOT RUN: memory use with a long list scrolled fast (the loader keeps no cache beyond `ppeThFetchD`'s disk cache).

## Evidence: options sheet, page opening, calling card (Pixel 8 Pro, Android 17, Photos 8.4.0, Google Contacts 4.94, Phone by Google 250, dark theme, 2026-12-23, storeRoot 13b576bf...)

- EXECUTED: screen recording of the page opening: only the title until the load is done, then the whole page fades in; no
  part moves and the remove button is no longer on the page.
- EXECUTED: the overflow button opens the options sheet, also a second time; **Remove all links and backups** asks first, and
  Cancel keeps all links.
- EXECUTED: **Calling card** in the person's sheet opens the contact with the hint. **Calling card** > **Google Photos** opens
  the linked person's photos: started from Photos and from Google Contacts, two people, both outside the first tiles.
  About half a second after the sheet has loaded.
- EXECUTED: Back returns to the people list and the overview; closing and reopening the sheet opens the person again; for a
  contact without a link the overview stays untouched. No card was saved. No module failure in the log.
- EXECUTED: Phone's read access is persistable and persisted after its first use (`dumpsys activity permissions`).
- EXECUTED on the PC, module graph with a simulated sheet: a person near the end of 201 people, a person who is missing, seven
  or fewer people, another language for "More", malformed launch arguments, same names.
- NOT RUN: a phone restart; paging the people list on the phone; an existing calling card; choosing and saving a card; two
  accounts; the light theme; other languages on the phone; Phone by Google not in the module's scope.

## Evidence: page motion, swipe, automatic sync, links backup (Pixel 8 Pro, Android 17, Photos 8.4.0, Google Contacts 4.94, dark theme, 2026-12-23, storeRoot 24fad6c7...)

Every contact write went to the phone owner's own profile, with the owner's approval. "One of 361" compares the photo ids of all contacts
before and after. The items marked * ran on the build before the last one (storeRoot a011cf64...); the last build differs only
in how the file picker's result is received.

- EXECUTED*: screen recordings of the page and of Library Manager, opening and Back: the same slide and easing, and the page enters
  with its list complete.
- EXECUTED*: a pull down closes the person's sheet, the contact picker and the options sheet; a short slow pull does not; the
  picker's list scrolls to its top before the sheet moves.
- EXECUTED*: with Google Contacts not answering (it still ran the previous build) the row is hidden and nothing is loaded. After its restart
  the row is back and the provider answers.
- EXECUTED: automatic sync with the stored featured photo URL of one link changed on purpose: nothing with the switch off*; one of 361
  after turning it on*; one of 361 five seconds after Photos started, without opening the menu.
- EXECUTED: the same without network (sleeping phone): "featured photo unavailable", no contact changed, synced after the next start
  of Photos.
- EXECUTED: Restore original photo and Sync contact photo through the provider, both verified; automatic sync left the restored
  original alone.
- EXECUTED: Back up links: 12 links, equal to the stored ones, and 12 original photos, byte for byte. The build before saved an empty file:
  Android 17 delivers results through `Activity.dispatchActivityResult` with six parameters, not five.
- EXECUTED: Restore links: another JSON file says "Couldn't use this file" and changes nothing; the backup over existing links says "0
  links restored" and changes nothing; after unlinking one person the link came back with its state, contact and original, and no
  contact photo changed.
- NOT RUN: Google Contacts really switched off in Vector's scope; restore after clearing Photos' data or on another phone; a real change
  of a featured photo in Google Photos; automatic sync right after linking a new person; Sync all over several contacts; Android 13 to
  16; two accounts; the light theme; the calling card on this build (its code is unchanged); a call from another app to the provider method.

## Evidence: page timing and the contact picker (Pixel 8 Pro, Android 17, Photos 8.4.0, dark theme, 2026-12-23, storeRoot 6fb08b51...)

Times are from screen recordings, one run per page: first to last visible motion.

| Page | Open before | Open now | Back now |
|---|---|---|---|
| Backup | 357 ms | 314 ms | 292 ms |
| Library Manager | 90 ms out + 400 ms in (set in code) | 90 ms out + 210 ms in (set in code); the page appears 124 ms after the touch, its end is hidden by content that loads | not separable |
| Compatibility & diagnostics | about 458 ms | 288 ms | 281 ms |
| People & Contacts | about 650 ms after the touch | 339 ms | 241 ms |
| Photos settings (stock) | 275 ms | | 350 ms |
| Free up space (stock) | 440 ms | | 374 ms |

- MEASURED: the table. The longest gap between two frames while People & Contacts opens is 57 ms (building the page).
- EXECUTED: Reclaim opens from Backup and Back returns to Backup, then to the menu; a double tap opens one page; two rows tapped at once
  open the first one; Back during the first 90 ms closes the account menu, and the menu and page open normally afterwards.
- EXECUTED: the rows after the first six arrive on their own; **Show more** adds the next ones.
- EXECUTED: the Automatic sync switch in the overflow sheet turns off and on.
- EXECUTED: picker: pictures and letters, scrolling, search with matches and without, swipe down to close, Back closes the keyboard, then the
  sheet. A contact linked to another person is dimmed, and a tap says why and changes nothing.
- EXECUTED: the phone owner's own profile picked again for the person it was already linked to: the link animation played, still 12 links.
- EXECUTED: no crash of Photos in the log during these checks.
- NOT RUN: linking a new contact with the new picker (it would write that contact's photo while automatic sync is on); the light theme;
  TalkBack; a phone with animations switched off; Android 13 to 16.

## Evidence: permission dialog and restore on another phone (Android 17, Photos 8.4.0, Google Contacts 4.94, 2026-12-23, storeRoot a7945996...)

- EXECUTED (Pixel 8 Pro): with contacts access allowed no dialog appears. With it removed and never asked before, the dialog appears when the
  page opens; after a refusal the page stays usable and shows the links as problems; **Link to contact** shows the dialog again; after
  **Allow** all 12 links are back without a problem. No contact photo changed.
- EXECUTED (Pixel 8 Pro): after two refusals Android shows no dialog.
- EXECUTED (build before this one, storeRoot 6fb08b51...): a links backup from the Pixel 8 Pro restored on a Pixel 11 Pro with no
  links and automatic sync off: the same 12 people, each linked to a contact of the same name, and 12 original photos, byte for byte. All 12
  are in **Needs sync**, because the photo ids of the other phone cannot confirm the synced photo. No contact photo changed.
- NOT RUN: the permission dialog on the Pixel 11 Pro; syncing or restoring an original photo there.
