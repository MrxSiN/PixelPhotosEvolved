## 1.2.0 (in development)

### New
- **People & Contacts** (account menu, under Library Manager). Lists the face groups of People & pets with their featured
  face photos, and links one to a contact (or to your own profile). **Sync contact photo** sets the featured photo as the
  contact's picture, at the size the Contacts app keeps; Google Contacts writes it, so add **Google Contacts** to the
  module's scope (it acts only on requests from Google Photos). PPE then checks that the contact's photo really changed
  before it says "Photo synced". The contact's original photo is kept on the phone the first time, and **Restore original
  photo** puts it back. People whose featured photo changed after the last sync are marked and are in **Needs sync** and
  **Sync all**. Name suggestions (same or similar name, never linked without your pick), search, and filters for linked,
  not linked, needs sync and problems. **Automatic sync** (off by default) updates the contact photo after you link a person
  or when the featured photo changes, while Photos runs. **Back up links** and **Restore links** keep your links and the
  original photos in a file you choose. The row is hidden while Google Contacts is not in the scope.
  Without contacts access, Android's permission dialog appears when the page opens. Nothing is sent
  anywhere; links stay in Photos' private storage. See [People & Contacts](docs/PEOPLE_CONTACTS.md).
  The page is built in Google Photos' own Material 3 Expressive style: a summary card with Linked, Needs sync and Problems
  tiles, one-tap Link and Sync buttons on each row, a sheet per person that shows the face and the contact picture side by
  side, and a contact picker with pictures, suggestion cards, search as you type, and an animation that joins the two faces.
  Its sheets close with a swipe down. **Automatic sync**, links backup, diagnostics and **Remove all links and backups** are
  behind the overflow button at the top right.
- **Calling card opens the right person.** For a contact with a synced photo, **Calling card** > **Google Photos** in Phone by
  Google goes straight to that person's photos. Start from Google Contacts or from **Calling card** in the person's sheet.
  Add **Phone by Google** to the module's scope and open People & Contacts once. See
  [People & Contacts](docs/PEOPLE_CONTACTS.md#calling-card-straight-to-the-persons-photos).
- **Recover storage has its own page** (account menu, under Library Manager). It lists every photo and video that uses
  account storage, with photos/videos filters, sorting and thumbnails, and re-uploads the ones you select. Progress, Pause,
  Resume and history for these items are on this page, also for jobs started in Library Manager. See
  [Recover storage](docs/RECOVER_STORAGE.md).
- **Video Boost has its own page** (account menu, under Backup). The detection switch and Video Boost Storage
  Reclaim moved there from the Backup page. The page has the Recover storage design and looks for videos by itself, so
  there is no **Scan** button. See [Video Boost Storage Reclaim](docs/VIDEO_BOOST_RECLAIM.md).

### Changes
- **Pages open at their top.** A page opened from a scrolled menu started scrolled down and then jumped.
- **One page transition.** Backup, Library Manager, People & Contacts, Compatibility & diagnostics, Recover storage and Video Boost open and
  close with the same 300 ms motion, starting at the tap, like Google Photos' own pages.
- **The Video Boost page is for Video Boost only.** It no longer shows or resumes Recover storage jobs, and
  its history lists Video Boost videos only. One job still runs at a time; starting a second one says which page to finish.
- **A new Recover storage job from Library Manager keeps the previous job's results in the history.**

## 1.1.9 (in development)

### Changes
- **Works on Android 13 and newer, not only Android 17.** At start PPE required Android 17 (API 37) exactly, so on
  Android 16 and older every feature stayed off even when every Photos class was found
  ([#14](https://github.com/MrxSiN/PixelPhotosEvolved/issues/14)). It now needs Android 13 (API 33, the lowest version the
  APK installs on) or newer and a 64-bit ARM phone. Each feature still checks the Photos classes it uses, and Safe Mode
  still switches PPE off after a crash loop. Google Photos itself needs Android 12L or newer, so phones older than that
  (such as the original Pixel) cannot run current Photos at all.

### Fixes
- **Diagnostics said "Compatible" on phones where PPE did nothing.** On an unsupported Android version PPE still ran a
  read-only Video Boost check and the Video Boost status row reported its result, although no feature was on
  ([#14](https://github.com/MrxSiN/PixelPhotosEvolved/issues/14)). PPE now checks the phone first and does nothing else
  when it is not supported, so every row says Not compatible; the Android row now shows Compatible or Not compatible too.
  On such a phone each feature row now says it needs Android 13 or newer on 64-bit ARM (it blamed the Google Photos
  version), and the Module row says Not active (it said Active).
- **Slower Photos start on unsupported phones.** The DexKit scan, and a second DexKit instance for that check, ran
  before the phone check ([#15](https://github.com/MrxSiN/PixelPhotosEvolved/issues/15)). On an unsupported phone PPE
  now scans nothing.
- **One missing Photos class could switch off unrelated features until Photos updated.** The second part of the
  DexKit scan (member lookups, backup snapshot names, map and album helpers) stopped at the first missing class, and the
  incomplete result was saved as final ([#16](https://github.com/MrxSiN/PixelPhotosEvolved/issues/16)). Each part now
  runs on its own; a scan with missing symbols is used for that start and tried again on the next two starts before it
  is saved. The saved result also expires when PPE is updated, as the 1.1.6 notes promised.
- **Five DexKit rules depended on obfuscated member names** ([#17](https://github.com/MrxSiN/PixelPhotosEvolved/issues/17)),
  against the project's own rule. They now use strings, signatures and protobuf field numbers; on this Photos version
  they find the same classes as before.
- **Safe Mode counted every Photos crash, not only PPE's** ([#18](https://github.com/MrxSiN/PixelPhotosEvolved/issues/18)).
  Three unrelated Photos crashes within a minute switched PPE off. Only crashes with PPE code on the crash stack now
  count; others pass to Photos untouched.
- **The policy helper was started again on every decision when it could not run**
  ([#19](https://github.com/MrxSiN/PixelPhotosEvolved/issues/19)). After the first failure PPE logs it once and keeps
  its policy decisions off (Photos' own behaviour) until Photos restarts.

### Testing
On the Pixel 8 Pro (development phone): Android 17 (API 37), Google Photos 8.4.0.1038368332 (52841751), Vector 2.2,
build 1.1.9-dev (versionCode 47) compiled with XAX 890a96c. Each issue was forced with a test-only build or a change on
the phone, then the normal build and PPE's settings were restored. Details are in
[report/build-1.1.9-dev.json](report/build-1.1.9-dev.json).

Done on the phone:
- **Photos 8.4.0:** DexKit found all 184 classes and members, and all 92 member lookups; later starts read the saved
  table.
- **#14 / #15:** a test build that treats this phone as unsupported (minimum raised to API 38) logged only "Unsupported
  Android version or CPU (needs Android 13+ and 64-bit ARM)", with no DexKit scan. Diagnostics showed Android ✗ Not
  compatible, Module Not active, and every feature "Needs Android 13 or newer on 64-bit ARM".
- **#16:** a test build with one Photos class made impossible to find, symbol table cleared. Starts 1 and 2: "DexKit
  scan incomplete (1 of 3 / 2 of 3, retried next start), 181 entries; missing [#build #cow coti]"; start 3 saved it;
  start 4 read it from the cache. Only Video Boost uploads showed Not compatible; every other feature stayed Compatible.
- **#17:** on the same Photos build, the 1.1.8 rules found 182 entries; the 1.1.9 rules find the same 182 with
  identical results, plus 2 new ones.
- **#18:** three Photos crashes forced with `am crash` within 25 seconds were not counted and PPE stayed on. A test
  build crashing from PPE's own code three times turned Safe Mode on, and the sheet named "Pixel Photos Evolved code,
  3 of 3 crashes".
- **#19:** with execute permission removed from the policy helper, PPE logged "Permission denied" and "policy decisions
  fail closed until Google Photos restarts" once, and Photos kept running without a crash. With the permission back,
  the policy self-tests passed again.
- **Supported phone:** diagnostics show Module Active and every feature ✓ Compatible with Google Photos
  8.4.0.1038368332, as before.

Not tested yet:
- A real Android 13 to 16 phone (the Android check was tested only by raising its minimum).
- The Pixel 11 Pro (release validation phone) and the release-signed APK.
- Real Reclaim or Recover storage runs on Photos 8.4 (they delete cloud copies).

Known limit: since #18, a crash PPE causes only indirectly, inside Photos' own code with no PPE code on the stack, no
longer counts toward Safe Mode.

## 1.1.8

Works with Google Photos 8.3.0.1035852144.

### Fixes
- **Video Boost Reclaim and Recover storage could not re-upload on Photos 8.3.** Photos 8.3 added a second
  enum with the same cancellation names PPE used to find the upload task's cancellation type, so that lookup was no
  longer unique and stayed missing (178 of 182 symbols). PPE now also matches the enum's first constant, which only the
  right one has. All 182 symbols are found again; the symbol table is rebuilt once after updating.
- **Library Manager search found nothing for most album names.** Photos 8.3 keeps an album's name only in a newer
  field and leaves the old one empty, and the search still read the old one. Searching "2020 Genting Highlands" or any
  album you made showed no items; albums others shared with you were still found. The search now reads the new field
  and falls back to the old one.
- **Add to album left out your shared albums.** The album sheet listed only private albums, so an album you own and
  share (such as "2020 Genting Highlands") was missing. It now also lists shared albums you own or can add to, as
  Photos' own Add to album does.

## 1.1.7

Works with Google Photos 8.2.1.1030128190.

### Fixes
- **Every feature showed "Unavailable" on some phones, and Device showed "Unknown".** PPE started its features from a
  hook on Android's empty base `Application.onCreate`. When Google Photos was compiled before Vector was installed (or
  Vector's dex2oat wrapper failed), Android inlined that empty call and the hook never ran, so nothing started, although
  the PPE entries in the account menu still appeared. PPE now hooks the `onCreate` of Photos' own Application class
  (read from Photos' manifest at runtime), which Android cannot inline. If that class cannot be found, PPE logs it and
  uses the old hook.
- **Backup hooks could be skipped for the same reason.** On such a phone Android had also folded the small Photos method
  that PPE hooks to mark a backup snapshot into its caller. After installing the backup hooks, PPE now has Vector run the
  few Photos methods those hooks act on uncompiled, so the hooks always run.
- **Video Boost uploads only worked on the Pixel 8 Pro.** A leftover check compared the phone's model with "Pixel 8 Pro",
  so the Video Boost upload router never started on any other phone. The check is gone; PPE still routes only uploads
  that carry Photos' own Video Boost marker.
- **Unlimited Original Quality showed "Not compatible" on non-Pixel phones and Pixels older than the Pixel 8**
  ([#8](https://github.com/MrxSiN/PixelPhotosEvolved/issues/8)). The backup self-check also required the Pixel 2023 feature
  flag and a native Pixel generation other than the Pixel XL's, which only a Pixel 8 or newer has. Backup itself worked;
  only the check failed. The check now looks only at what PPE changes: the backup offer, the reported model and the
  Pixel XL feature.
- **Add to album was missing on some Photos 8.2.1 builds** ([#8](https://github.com/MrxSiN/PixelPhotosEvolved/issues/8)).
  One 8.2.1 build (versionCode 52721946) dropped a constant argument from Photos' add-to-album parameters, so 9 album
  symbols were not found. PPE now matches the method with or without that last argument and calls it with the arguments
  it takes. The symbol table is rebuilt once after updating.
- **Compatibility & diagnostics said "Disabled" for features that work.** The page checks whether each feature can work
  with your phone and Photos version, so a feature you turned off now still shows **✓ Compatible**. Features that cannot
  work show **✗ Not compatible** (was "Unavailable"), matching the line under the feature's name.

## 1.1.6

Works with Google Photos 8.2.1.1030128190.

### What's new
- **Safe Mode.** If Google Photos crashes 3 times within a minute, Pixel Photos Evolved switches itself off before its
  hooks install, so Photos keeps working. The next time Photos opens, a sheet says which feature was running just before
  each crash (the **likely cause**, with how many of the crashes it explains), the error, thread, Photos, module and
  Android versions and the stack trace. **Copy report** and **Report on GitHub** fill in an issue for you. You can turn
  the module back on, turn it on without the feature that crashed, or keep it off.
- **Faster start.** Pixel Photos Evolved adds about 7 ms to Google Photos' start instead of 21 ms or more: the Video Boost
  upload identity is now prepared on the first Video Boost upload instead of at every start.
- **One feature's miss no longer turns off the others.** When a Google Photos update moves something PPE looks for, only
  the features that use it switch off; Library Manager and the Video Boost status check no longer depend on lookups they
  never use. If the lookup itself fails, PPE no longer falls back to the previous Photos version's results: the affected
  features stay off (and say so in the log), and after 3 failed starts PPE stops retrying until Photos or PPE is updated.

### Fixes
- **Opening Backup could crash Google Photos when PPE could not match the Photos version**
  ([#5](https://github.com/MrxSiN/PixelPhotosEvolved/issues/5)). The notice's details read a status that was not set yet.
- **The Backup page said Video Boost uploads were off when they were not.** The "PPE could not match this Google Photos
  version" notice now shows only when the Video Boost upload hooks could not install either.
- **Uploading a Video Boost video crashed Google Photos 8.2.** Photos 8.2 gives its media-item queue a link that only
  its owner sets, and PPE's private Video Boost queue did not have it, so every Video Boost upload crashed Photos and the
  retry crashed it again. The private queue now takes that link from Photos' own queue. Uploads of other items were not
  affected.
- **Recover storage saved a new copy on the phone on every run for items it could not reclaim**
  ([#5](https://github.com/MrxSiN/PixelPhotosEvolved/issues/5)). For an edited (or compressed) item Google Photos only
  has the edited version, so Step 2 can never get the original. After PPE's own download proved that, Photos' download
  task still ran: it saved another device copy every run and waited 5 minutes for a match that could not come. Now the
  item is excluded at once with the reason shown on the item ("Google Photos only has an edited or compressed version of
  this item, not the original"), Photos' download task is not started, and nothing is deleted.

## 1.1.5

### What's new
- **See what Reclaim is doing, item by item.** The Progress card shows the current item's seven steps and a checklist of
  what is already proven (where the original came from, same SHA-1 as Google's original, safe copy kept, old cloud copy
  removed, uploaded again). History is now **Items**: done / skipped / left at a glance, filter chips with counts, and
  every item with its state, step bars and status; the item being downloaded shows its download bar. Tap an item for its
  step timeline, hashes, safe copy location and attempts, and to **Skip** or **Retry** an item that has not started.

### Fixes
- **Recover storage could stop for good at Step 2/7 (Downloading)** ([#5](https://github.com/MrxSiN/PixelPhotosEvolved/issues/5)).
  One item whose download never finished stopped the whole queue, and Resume started again at that same item. Step 2
  now downloads the original itself first (timeouts, 3 tries) and uses it only when it is the original byte for byte
  (SHA-1 equals Photos' dedup key, same size); Photos' own download task is the fallback. If the download still fails, that
  item is skipped with its reason in the journal (nothing was deleted for it) and the queue goes on; Resume retries skipped
  items, and after 3 failed runs an item stops holding up Resume and new Recover storage jobs. Later steps still stop the
  job on any failure.
- **Reclaim page and thumbnails were slow, and a thumbnail could be another photo's.** An item whose keys Photos no
  longer had was looked up by file name, a scan of the whole library database for every row. Only Video Boost names use
  that lookup now; with 400 items a run took about 18 s before and 7 to 9 s after. Progress text is written to the journal
  at most once a second while a job runs.

## 1.1.4

Works with Google Photos 8.1. **Library Tools** is now **Library Manager**.

### What's new
- **Smart Filter 2.0.** New filters: Kind (screenshots, creations, favorites), Camera (make and model, read from each
  item's own record), Location (has / missing) and Uploaded (last 7 days ... over a year ago); Albums adds "In 2 or more
  albums". A **search** bar at the bottom, as in Photos, finds file names, dates (`2024-05`), album titles and camera names.
- **Find duplicates.** Exact copies, same name and date, and visually similar photos (a cached difference hash of each
  photo taken within a minute of another), side by side with the suggested best version. RAW + JPEG pairs are never
  suggested; nothing is selected for you, and at least one item of every group stays.
- **Export.** What the filters match, as originals, into one folder, year / month folders or one folder per album, with
  manifest.csv, manifest.json, SHA256SUMS.txt and a report of failed files. Pause any time; it resumes where it stopped,
  even after Photos is closed. Useful as a checked copy before Recover storage.
- **Recover storage.** Select items in Library Manager and tap **Recover storage** (after Download as ZIP). It shows how
  many of them use your account storage and how much, then **Re-upload** sends them through the Reclaim engine (download,
  delete the cloud copy and its own Trash copy, upload again with your Backup setting, check the new copy's storage use),
  or **Move to trash** deletes them. Re-uploaded copies leave their albums, shared links and edits behind.
- **Albums like Photos** for the album filter and Add to: All / Shared with me / My albums, Photos' sorts (Last modified,
  Album title, Most recent photo) and a grid or list view. Albums other people shared with you are included.
- **Info sheet:** People and Albums open Photos' own pages. The viewer's album chip shows "+N" for more albums.
- **Pull to refresh** replaces the Refresh button.

### Fixes
- **Library Manager opened slowly** (up to 10 s and more with every item shown). It now keeps its own small snapshot of
  Photos' records and refreshes it in the background only when they change: about a second with 32,000 items.
- **Dialog buttons** (Add to album, Trash, Delete from device) were nearly invisible on the dark dialog.
- **Albums made on the phone** could not be opened from Info (Photos refused their local key).
- **Reclaim finalization on Photos 7.99 and later.** The last step of Reclaim and Recover storage could fail with an
  account-check error: PPE looked for Photos' owner check under an old class name. It is now found on the phone.
- **Reclaim waits for the delete.** A job no longer stops with "Delete not finished yet" while Photos is still syncing
  the delete (up to 30 seconds).
- **Move to trash of cloud-only items** (Duplicates, the viewer's Trash, Recover storage) failed: PPE asked Photos to
  trash a device copy that did not exist. Items with no copy on the phone are now trashed from the account only.
- **Library Manager counted items in Photos' trash** as library items, so a trashed duplicate stayed in the list. Trashed
  items are now left out, and Duplicates refreshes a moment after Move to trash.
- **Find duplicates > Similar photos is about 5 times faster the first time:** about 3½ minutes instead of about 18 for
  25,000 photos. Later scans only check new photos, as before.
- **Less work per animation frame.** Library Manager's animations (fades, slides, the scrubber and the day pill) no
  longer create throwaway objects on each update, and unused code is left out of the module.
- **Pull to refresh no longer blocks the filter chips.** After a pull let go before it refreshed, the chips could not be
  scrolled sideways.
- **Recover storage toast** says "1 item" for one item and where progress is: Backup > Video Boost Storage Reclaim.

## 1.1.3

Works with Google Photos 8.0 and adds **Library Tools**.

### Fixes
- **Android 13 crash (#2).** Opening the Pixel Photos Evolved card closed Google Photos on Android 13:
  the module called `Character.toString(int)`, which Android 13 does not have. It now builds the text
  another way, and every build is checked so that it calls nothing newer than Android 13.
- **Photos 8.0.** Photos 8.0 renamed one field PPE used to find a class, and PPE then turned every
  feature off. That class is now found without member names.
- **Video Boost uploads on 8.0.** The phone's own User-Agent was not applied to Video Boost uploads on
  Photos 8.0, because the router looked up its upload context under a field that 8.0 moved.
- **No fixed Photos names.** Every Photos class, method and field PPE uses is now found on the phone
  (DexKit rules, field types, protobuf field numbers). A missing one turns off only its own feature.

### What's new
- **Pixel Photos Evolved section** in the profile menu, with **Backup**, **Library Tools** and
  **Compatibility & diagnostics**.
- **Library Tools.** Your whole library, filtered by type, storage, size, date and album, with the
  total size and the account storage each selection uses (#1). It reads Photos' own cache on the
  phone and changes nothing until you act.
- **Grid and viewer** like Google Photos: day headers, pinch to change columns, select by holding.
  The viewer has the date and place, the album, Share, Edit, Add to, Trash and Download, and an Info
  sheet with People, Albums and the place. Swipe the sheet down to close it.
- **Add to album** and **Download** (originals or one ZIP) for selected items.

### Not included yet
- Deleting or re-uploading ordinary photos and videos to free storage (only Video Boost Reclaim
  does this).
- The favourite star and the map in the Info sheet.

## 1.1.2

Works with Google Photos 7.99.

### Fixes
- **Photos 7.99.** Photos 7.99 moved one class PPE looks up, and PPE then turned every feature off,
  including Unlimited Original Quality. PPE now finds that class in 7.99.
- **Updates no longer turn off backup.** Like Pixelify, the Pixel XL identity only changes Android's
  device information, so PPE now applies it on every Photos version. Video Boost routing still checks
  its own Photos classes before it starts. Features that need a Photos class PPE can't find stay off
  on their own.
- **Reclaim upload names.** The Reclaim uploader's method names are now found by their shape instead
  of being fixed to one Photos version.

## 1.1.1

Video Boost uploads work as intended again, Reclaim finishes reliably, and the Reclaim page is
redesigned in the Material 3 Expressive style.

### Fixes
- **Video Boost uploads.** After the Reclaim page was opened or a scan ran, Video Boost uploads were
  sent with the Pixel XL identity instead of the phone's own, so Google treated them as unlimited
  Original quality uploads. The phone's real model is now captured once at startup and kept.
  Each Video Boost upload logs the model it was sent with.
- **Reclaim finishing.** A reclaim could stop after the upload with "Something went wrong" when
  Photos' account check on the server reply failed. PPE now accepts that check for its own write,
  so the new copy is recorded and linked to the video on the phone.
- **Reclaim page crash.** Opening the page could close Google Photos. Fixed.

### What's new
- **Compatibility & diagnostics** has a **Video Boost identity** row: the model Video Boost uploads
  are sent as, the model of the last upload, and whether it matches the phone.
- **Summary.** Storage in use as a large number, with the selected size next to it. One line below
  shows how many photos and videos the scan checked, or a status that matters.
- **Scan.** **Scan Video Boost**, with a wavy indicator while scanning.
- **Videos.** Shown once a scan finds videos that use storage. **Newest**, **Oldest**, **Largest**
  and **Smallest** sort the list; each video is its own card with a larger thumbnail.
- **Selection.** **Select all**, **Deselect all** and **Invert selection** sit next to **Reclaim
  selected** in the bottom bar, which shows only while you pick videos. The overflow menu is gone.
- **Confirmation.** A new dialog with the amount to free, the four steps and the cautions.
- **Progress.** The card shows the current video's thumbnail, step and bytes. Its circular
  indicator fills during download and upload and spins on the other steps. **Pause** and
  **Resume** are in the card.
- **History.** Date and size, "On device" on its own line, and a short result ("Cloud copy
  replaced." or "Not completed."). Thumbnails come from the phone, or from the cloud copy when the
  phone has none.
- **About reclaim** is two short lines. New text is translated into all ten languages.

## 1.1.0

Support for Google Photos 7.98, a rebuilt Video Boost Storage Reclaim, ten languages, and a module
that keeps working across Photos updates.

### What's new
- **Google Photos 7.98 support.** Unlimited Original Quality, Unlimited Storage Saver, Video Boost
  uploads and Storage Reclaim all work on Photos 7.98.0.1007591100.
- **Survives Photos updates.** PPE finds the Photos classes it hooks with DexKit at runtime, so most
  Photos updates need no new module build. If something can't be found, Photos keeps its own
  behaviour and **Compatibility & diagnostics** shows what is unavailable.
- **Video Boost Storage Reclaim, rebuilt.**
  - Scan for boosted videos that use storage, select them, and reclaim. PPE downloads each video,
    deletes the cloud copy (also from Trash) and uploads it again with your Backup setting.
  - A confirmation dialog explains each step, a progress card shows the current video and step, and
    a history list keeps past results.
  - A safe copy stays on the phone until each video is done, and an interrupted run can be resumed.
- **Ten languages.** English, 简体中文, 繁體中文, Español, Português, Русский, 日本語, 한국어,
  Bahasa Indonesia and Bahasa Melayu. PPE follows the phone language or the per-app language set for
  Google Photos.
- **Restart now.** Changing the backup mode offers a one-tap restart of Photos instead of a manual
  force-stop. It isn't offered while Reclaim is running.
- **Cleaner settings.**
  - No back arrow.
  - Pixel model is greyed out while Unlimited Original Quality is on.
  - The Video Boost description is corrected.
  - Shorter labels throughout.

### Fixes and performance
- The PPE card now appears in the profile menu when Photos is in any language, not only English.
- About 7% less CPU in Photos' first seconds after launch:
  - A redundant compatibility scan no longer runs at every start.
  - Repeat policy checks are cached instead of starting a process each time.
  - A per-label resource lookup was removed from the main thread.
- The Brainfuck policy is now built by current BBC (BFX format 2), with output identical to before.

### Requirements
Android 17 (API 37) ARM64, libxposed API 102 (tested with Vector 2.2), Google Photos
7.98.0.1007591100 (tested). Scope: `com.google.android.apps.photos`. After installing or updating,
force-stop Google Photos and open it again.

Reuploaded videos lose their Video Boost tags and links. Google decides backup eligibility and how
storage is counted, on its servers. Check your account storage after enabling a backup option.

## Retained 1.0.0 release notes

First stable release of Pixel Photos Evolved: unlimited backup and Video Boost controls for Google Photos, inside Google Photos itself (profile picture → **Pixel Photos Evolved**).

### Features
- **Unlimited Original Quality** — Pixel XL (2016) identity inside Google Photos only.
- **Unlimited Storage Saver** — identity of a selected older Pixel (Pixel 2 to Pixel 5a). Mutually exclusive with Unlimited Original Quality.
- **Video Boost** — Video Boost recordings upload with the phone's real identity so Google can process them; other backups keep the backup identity.
- **Compatibility & diagnostics** — module, system and per-feature compatibility, with optional diagnostic logging.

### Requirements
Android 17 (API 37) ARM64, libxposed API 102 (tested with Vector 2.2), Google Photos 7.97.0.1000520730. Scope: `com.google.android.apps.photos`. Force-stop Google Photos after enabling.

Google decides backup eligibility and storage accounting on its servers. Check your account storage after enabling a backup option.
