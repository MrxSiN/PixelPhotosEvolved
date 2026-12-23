# People & Contacts (1.2.0-dev)

Link a Google Photos face group (People & pets) to a phone contact and use the group's featured face photo as the
contact's picture. Photos' account menu > Pixel Photos Evolved > **People & Contacts** (under Library Manager).
The module needs **Google Photos and Google Contacts** in its scope: Google Contacts is the app that writes the photo.

Generator: `build/tools/ui192.py` (strings `build/tools/ui192_strings.py`). Everything below was checked on the Pixel 8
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
- Photos declares **no WRITE_CONTACTS**. Code running in the Photos process may not write contacts, and PPE does not try.
- The PPE APK has no activities, services or providers of its own (its manifest only has `<application hasCode>`); an
  own component with its own contacts permission would need component support in the XAX Android target first.

Google Contacts declares and holds WRITE_CONTACTS, and it is the module's second scope (`META-INF/xposed/scope.list`:
`com.google.android.apps.photos`, `com.google.android.contacts`). **Sync contact photo** starts `ACTION_EDIT` on the
linked contact's lookup URI, for a result, aimed at Google Contacts, with the photo bytes in the extra
`io.github.mrxsin.pixelphotosevolved.people.PHOTO` (empty bytes = remove the photo). In Google Contacts one hook on
`Activity.onCreate` (exception mode protective) handles that extra:
- it acts only when `getCallingPackage()` is `com.google.android.apps.photos`. The system sets that from the caller's uid
  for a request started for a result, so another app cannot use the hook (checked: the same intent sent from `adb` is
  logged "photo request not from Google Photos, ignored" and the photo stays as it was);
- it picks the contact's raw contact (a Google account's first, else a local one such as the profile, else the first),
  checks that the bytes decode as an image, and writes them as that raw contact's Photo row (`data15`, primary and super
  primary; an existing Photo row is updated, an empty request deletes it). The Contacts Provider makes the thumbnail and
  display photo in the same call and the change syncs like an edit in the app;
- it sets RESULT_OK and finishes the activity before it is shown.

The user's tap on **Sync contact photo**, **Restore original photo** or the confirmed **Sync all** is the consent for each
write. Back on the page, PPE reads the contact's `photo_id` and `photo_file_id`: only a change there counts as success
("Photo synced"); otherwise the row says "Photo not applied".

Why not the Contacts editor: Google Contacts 4.94 drops a Photo row passed as `ContactsContract.Intents.Insert.DATA` in
both its quick editor and its full editor (checked: the editors open without the new photo, and the profile's photo ids
did not change after Save). Without Google Contacts in the module's scope, Sync therefore opens that editor and the row
ends at "Photo not applied". When Google Contacts is not installed, any other editor gets the photo as `Insert.DATA`
(NOT RUN). `ACTION_ATTACH_DATA` makes the user pick the contact again, so it is not used.

**Automatic sync** (writes without a tap) is not added; the page reports it as not available. A linked person whose
featured photo URL changed since the last sync is marked **Featured photo changed** and is in **Needs sync** and **Sync all**.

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
5. The pending apply is recorded and the request goes to Google Contacts, which writes the photo and returns.
6. Back in Photos (`ActivityLifecycleCallbacks.onActivityResumed`, registered once): the page reloads and the photo key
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
- The contact picker is a sheet too: the person's name, a **Search contacts** field that filters names, numbers and
  emails as you type, and two-line rows (name, then the suggestion or a phone number or email).
- Diagnostics and **Remove all links and backups** sit at the end of the page.

## Diagnostics on the page

- People data: Compatible with the number of face groups, or Not compatible when Photos' table does not answer.
- Contacts access: Allowed, or "Contact permissions required" (the **Allow contacts access** button in the summary card
  opens Photos' own permission dialog).
- Contact photos: written by Google Contacts, with a reminder that it must be in the module's scope.
- Automatic sync: not available (Photos cannot write contacts).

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
