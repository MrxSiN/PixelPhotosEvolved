# Status — 1.1.9-dev / 47

**1.1.9-dev** (versionCode 47; [build-1.1.9-dev.json](build-1.1.9-dev.json)): issues #14 to #19; Safe Mode counts only
crashes with module code on the stack (#18). XAX module SDK moved to 890a96c.

- **Pixel 8 Pro, Photos 8.4.0.** EXECUTED: symbols and members `missing []`; three Photos crashes not counted; three PPE
  crashes (test-only build) turn on Safe Mode with the sheet. Test-only builds: an unsupported phone (#14/#15) scans
  nothing and diagnostics say Not compatible everywhere; a missing class (#16) turns off only Video Boost uploads, retried
  twice, then saved. An unrunnable policy library (#19) is logged once and Photos keeps running.
  NOT RUN: an Android 13 to 16 phone, Pixel 11 Pro.

## 1.1.8 / 46

**1.1.8** (versionCode 46; [build-1.1.8.json](build-1.1.8.json)) supports Photos 8.3.0: the upload-cancellation enum rule
is unique again (182 of 182 symbols; Reclaim and Recover storage could not re-upload), Library Manager search matches album
names (names are in `collections.title_text`; `title` is now empty), and Add to album lists the user's shared albums.
Same toolchain pins as 1.1.7.

- **Pixel 8 Pro.** EXECUTED: one DexKit rescan, 182 of 182 symbols, Members 92 of 92, backup probe passed; search "Genting" 108 items, "Kahwin" 888 (both 0 before); Add to album shows
  "2020 Genting Highlands"; an add to a shared album was tested by the owner. NOT RUN: a real Reclaim or Recover storage run on Photos 8.3 (deletes cloud copies);
  the release APK on the Pixel 11 Pro at the time of tagging.

## 1.1.7 / 43

**1.1.7** (versionCode 43; [build-1.1.7.json](build-1.1.7.json); the first v1.1.7 tag was withdrawn to fix [#8](https://github.com/MrxSiN/PixelPhotosEvolved/issues/8)) fixes phones where every feature showed Unavailable
(start-up hook now on Photos' own Application class; backup hook callers deoptimized), lets Video Boost uploads route on
any phone with a captured native profile, and makes Compatibility & diagnostics show compatibility only. Same toolchain
pins as 1.1.6. Issue #8: the backup probe no longer requires a Pixel 8 or newer, and the album rules accept the 3-parameter
add-to-album factory of Photos 8.2.1 build 52721946 (Pixel 8 Pro and Pixel 11 Pro: 182 of 182 symbols, probe passed, Add to album resolved; the
3-parameter build itself NOT RUN).

- **Pixel 11 Pro.** EXECUTED (1.1.7-dev, debug-signed): Device Pixel 11 Pro, every feature Compatible, start-up log equal
  to the Pixel 8 Pro's (symbols 182 of 182, 11 hook callers deoptimized, backup probe passed). NOT RUN: a real Video
  Boost upload on the Pixel 11 Pro.

## 1.1.6 / 42

**1.1.6** (versionCode 42; [build-1.1.6.json](build-1.1.6.json)) adds support for Google
Photos 8.2.1.1030128190, fixes the Video Boost upload crash on 8.2 ([VIDEO_BOOST.md](../docs/VIDEO_BOOST.md)) and adds
Safe Mode. Built with XAX b9108b7 (release 0052) and BBC b1c7e0f ([toolchain.lock.json](../toolchain.lock.json)).

- **Video Boost upload fix.** EXECUTED on the Pixel 8 Pro: the stuck upload retried, logged `fields copied 1`, reached
  the native identity step, and no crash followed.
- **Safe Mode.** A crash handler records each crash (time, the module feature that ran within 10 s, deepest cause,
  message, thread, stack). 3 crashes within 60 s set a loop flag; on the next start the module turns itself off before
  its hooks install and shows a sheet on the first resumed activity. EXECUTED with `am crash` ×3: switch-off logged,
  sheet shown with likely cause "Unknown" (no module activity before an adb crash), Copy report (Photos' "Report
  copied" toast), stack trace toggle, and "Turn back on" (restarts Photos, module runs). EXECUTED with three crash
  records written into the settings (Video Boost uploads, 600 ms before each crash): the sheet names "Video Boost
  uploads", 3 of 3; the stack trace arrow flips; Report on GitHub opens the GitHub app's new-issue form with the title
  and report filled in (not submitted); Keep off closes the sheet, keeps the module off and clears the records; "Turn
  on without Video Boost uploads" turns the module on with `detect_video_boost` off and restarts Photos. Text checked
  on screen in all 9 languages (per-app locale; Photos needs one launch after a locale change before it applies).
  NOT RUN: a real crash caused by a module feature (the 8.2 Video Boost crash no longer happens).
- **Hooks on Photos 8.2.1.** EXECUTED on the Pixel 8 Pro (2026-12-06): fresh DexKit scan 182 of 182 entries, members
  92 of 92, nothing missing; startup hooks installed (Video Boost router, identity, Video Boost state observer, backup
  offer; backup probe and policy self-tests passed); account-menu section; Compatibility & diagnostics (every feature
  Compatible); Library Manager (32,409 items, MP4 filter, duplicates 327 groups); Video Boost Storage Reclaim page and
  scan (75,284 checked, 1 candidate). NOT RUN: a Reclaim run (it replaces cloud copies) and a new Video Boost recording
  upload (the upload path was EXECUTED earlier the same day).
- **DexKit discovery.** Per-feature gates: Library Manager / album jobs need the 18 base keys their code reads (was all
  79), the Video Boost status gate needs none (its observer verifies its own match). A scan that throws leaves the table
  empty (fail-closed) instead of reusing the previous Photos build's table; 3 failed starts cache that result until Photos
  or the rule set changes. The cache key carries a hash of every discovery function. X rules share one class-data query
  per class and kind. Each fresh scan logs per-rule times. EXECUTED: with one backup key removed from the cached table, only the
  backup offer hooks stayed off (Video Boost router and observer installed), the Backup notice showed and a tap did not
  crash (issue #5); with the notice now limited to a failed Video Boost router too, the same test showed no notice; a forced rescan restored 182 entries. NOT RUN: a scan that throws (DexKit could not be made to fail on
  this phone). MEASURED fresh scans 1.1–5.5 s for both the previous and this build on the same phone: no difference shown
  within that noise. Cached start: the table loads in 0–3 ms.
- **Startup.** MEASURED with a timing probe (not shipped), cached table, 3–4 cold starts each: the module's main-thread
  work in `Application.attach` 21.4–40.0 ms before, 6.6–7.8 ms after; the Cronet user-agent build (9–10 ms) now runs on the
  first Video Boost upload. EXECUTED: the agent built late equals the one built before the identity swap, byte for byte
  (Pixel 8 Pro model and build ID).
- **Toolchain.** XAX 0052 (b9108b7): store and unsigned APK byte-identical to the 0050 build; MEASURED `build.py` 636 s
  against 92 s for 0050 on the same carrier. BBC b1c7e0f: policy outputs byte-identical. XAX 0050: store and unsigned APK byte-identical to the 28ddb81 build. BBC c8c6a89: `libppepolicy.so`
  and policy store byte-identical; the BFX is re-emitted as format 3 (same body).

## 1.1.5 / 41

**1.1.5** (versionCode 41) fixes Recover storage stopping for good at Step 2/7 ([issue #5](https://github.com/MrxSiN/PixelPhotosEvolved/issues/5)):
Step 2 downloads the original itself and accepts it only when its SHA-1 equals Photos' dedup key; a failed download skips
that item (nothing deleted) and the queue goes on. The Reclaim page shows every item's state, steps and proof. Build:
[build-1.1.5.json](build-1.1.5.json); details in [VIDEO_BOOST_RECLAIM.md](../docs/VIDEO_BOOST_RECLAIM.md).

## 1.1.4 / 40

**1.1.4** (versionCode 40) supports Google Photos 8.1.0.1020990585 and turns Library Tools into **Library
Manager**: new filters, a search bar, Find duplicates, Export, Recover storage, pull to refresh and a faster
first duplicate scan. Build: [build-1.1.4.json](build-1.1.4.json). The sections below were written while it was the
1.1.4-dev build.

**1.1.3** (versionCode 39) supports Google Photos 8.0.0.1011730683 and ships Library Tools, the
Photos-style viewer and the Android 13 fix for issue #2. Build: [build-1.1.3.json](build-1.1.3.json).

**1.1.4-dev** (versionCode 39, development build) redesigns
the top of Library Tools and speeds it up. Details in [LIBRARY_TOOLS.md](../docs/LIBRARY_TOOLS.md).

- **Layout.** Busy bar under the title, then the summary card (size, "Showing n of m", photos /
  videos bar, Photos / Videos legend that is the type filter), then one controls row: clear (only
  while a filter is on), chips Storage, Size, Format, Megapixels (photos) or Duration and Resolution
  (videos), Albums, and a fixed sort button. Chips change in place with M3 Expressive motion; menus
  are Expressive (tonal selected row). EXECUTED on the Pixel 8 Pro (screenshots, screen recordings).
- **Filters.** Type is Photos' own type codes (photos include panoramas and animations). New Format
  filter (format families found in the library). Date taken and "Storage unknown" removed: no row of
  either test account has a NULL `quota_charged_bytes` (75,058 rows). EXECUTED on device; 40 MP or
  more returned 422 items, equal to the database count (MEASURED).
- **Busy bar.** Shown for every query; when the data is there it fills to the end and folds away.
- **Performance.** MEASURED on the Pixel 8 Pro unless noted:
  - first read 11.3 s -> 3.9 s with a dropped page cache, 0.35 s warm (memory-mapped reads);
  - per filter change, totals + rows statements instead of one window-aggregate statement:
    83 -> 30 ms (PC, warm); a Photos / Videos toggle reuses the cached totals;
  - main thread per filter change: chip row 23-27 -> 1-4 ms, card 16-27 -> 4-10 ms, grid built in
    2 ms slices instead of 123 ms at once; missed frames per filter change 2-3 of ~120;
  - resource-name lookups cached for the whole module; reflective method lookups cached.
- **Fixes found on the way.** Grid day headers split one day into "Monday" and "Mon, Nov 9"
  (elapsed hours instead of calendar days); the build's API gate now also fails on framework members
  the SDK does not have.
- **Toolchain.** Built with XAX at the pinned 65bce1e (the local checkout had moved; 56/56 lock hashes
  checked). Latest commits checked on 2026-11-15 and recorded in toolchain.lock.json; pins unchanged.
- NOT RUN: other languages on device, the album picker sheet, pinch zoom, the BBC policy vector check
  (the policy library is unchanged). Release notes and READMEs are not updated for a release yet.

**1.2.0-dev** (versionCode 39, development build) adds **Library Tools** on Google Photos 7.99:
the profile card becomes a **Pixel Photos Evolved** section with **Backup** (the existing page,
renamed), **Library Tools** (one Smart Filter page with a storage summary and an album filter) and **Compatibility &
diagnostics**. The tools read Photos' on-phone metadata cache, show media in a Photos-style grid with
their own viewer, and can download selected originals or a ZIP. See
[LIBRARY_TOOLS.md](../docs/LIBRARY_TOOLS.md) and [build-1.2.0-dev.json](build-1.2.0-dev.json).
Album writes and deletion are not built. Release notes and READMEs for a 1.2.0 release are not
updated yet.

### Google Photos 8.0 (8.0.0.1011730683, `52642450`)

- **Cause of "PPE could not match this Google Photos version".** 8.0 renamed the field that held
  `ccbz` (`o` -> `p`), so the name-pinned DexKit rule `M`ccbz`ccdb`f`o`?` failed, and `cccb`
  (found through `ccbz`) failed with it. Every feature was gated on all symbols, so backup identity
  was switched off too.
- **ccbz.** Found without member names: it is the only class that declares an abstract
  `void (long, long, long, boolean)` method (7.99 `bntb`, 8.0 `bpfe`). A cold DexKit scan on 8.0
  resolves all 85 symbols.
- **Backup gate by hook.** The backup offer hooks install when their own symbols resolve, and the
  Backup page warning and toggle lock depend on whether those hooks actually installed, not on
  every symbol. Checked on the device: no warning on 8.0; with a backup symbol removed from the
  cache the warning appears.
- **Upload and Reclaim.** All 207 reflective lookups (backup, Video Boost upload, Reclaim upload,
  cancel and finalization) resolve against the 8.0 dex with the live symbol table. A Video Boost
  recording upload and a Reclaim run have not been exercised on 8.0.
- **Issue #2 (Android 13 crash).** `Character.toString(int)` (API 34+) is replaced by
  `StringBuilder.appendCodePoint`, which exists on every supported API level.
- **Not ported:** Library Tools "Add to album" resolves fixed 7.99 names and stays hidden on 8.0.
- **Toolchain (2026-11-12).** XAX `65bce1e` and BBC `d18339c`: the module store and both APKs, and the policy
  `.so`, `.bfx` and `.xax`, are byte-identical to the previous toolchain's.
- **Performance (2026-11-20), EXECUTED on the Pixel 8 Pro:** cold start 179 ms to first frame, symbol cache 4 ms, hook
  installation about 20 ms; Library Manager flings p50 5 ms / p99 12 ms, 0.18 % janky (unchanged by the float-setter
  caches, whose savings are counted from the code, not measured). Details: docs/LIBRARY_TOOLS.md.
- **Toolchain (2026-11-19).** XAX `28ddb81` (release 0038) and BBC `d40aede` (release 0037), EXECUTED: the 1.1.4-dev store and unsigned APK are byte-identical with XAX `fa6d2ed`, `7248ff4` and `28ddb81`; the rebuilt policy BFX is identical and the android-arm64 executable matched the previous one on 6,000 of 6,000 device vectors (Pixel 8 Pro). BBC `24d127f` (XAX 0038 pin) needs a rebuilt bbc.exe and is NOT RUN.
- **Toolchain (previous).** Built with XAX `ed1961b` (its Python reference compiler now lives in
  `compiler/reference/`; store and APK are byte-identical to the `054262b0` build) and BBC `240c658`.
  The new policy executable matches the previous one on 6,000 device vectors; on-device self-tests pass.
- **Reclaim History thumbnails.** Four causes fixed: the cloud fetch was unauthenticated (HTTP 403), rows
  kept the address of the deleted safe copy, parallel lookups shared one database connection, and the
  page queried the signed-out account database until a scan ran. Lookup is now by the entry's keys
  (indexed), then by any copy of the same video (name before `.VB-`). Videos with no copy left in Photos
  keep the placeholder.
- **Library Tools** has a page title like Backup.
- **Photos members found by DexKit, not by name.** The 77 reflective lookups in the backup, upload, Reclaim
  and trash hooks that used literal obfuscated member names now read names the DexKit scan resolves from
  member rules (shape plus an anchor: a string the method uses, a member it calls, a kept class that calls
  it or writes the field, a field it is copied into, an enum constant name). On 8.0 all rules resolve in
  the same scan (about 1 s in total) to the names the code used before, except the upload-queue method
  8.0 renamed, which now resolves to its new name. Literal fallback names, the pinned symbol table of an
  old Photos version and the device profiles' enum field letters were removed; a member that is not found
  stays missing and its feature fails closed.
- **Add to album** works again on 8.0: its 17 classes and 11 members are found by DexKit rules (strings
  such as `AddToCollectionParams{accountId=`, kept classes, and signatures of found classes). The
  selection sheet shows the action and the album row; no album was changed during testing.
- **Video Boost router without literal names (2026-11-12).** The 25 field and method names the upload router
  hooks read or wrote are now found at runtime: by the declared type of a field on a class the scan already
  found (header provider, request, builder, Context, List), by an enum constant (`BLANFORD`), by three DexKit
  member rules (original Uri, the item's request getter, its result pair; new anchor `r:@CLASS` = read by a
  kept class), and protobuf fields by field number from the message's own message info. The router installs
  only when every name resolves and logs them (`Video Boost router fields: hdr=o req=d ...`).
- **Fixed: Video Boost User-Agent never applied on 8.0.** The router stored the native header context under
  the uploader's field `n`, which on 8.0 is no longer the header provider that the headers hook looks it up
  by (`o` is). The key is now the uploader's field of the header provider's type. Not yet exercised with a
  Video Boost recording upload.
- **Still literal:** three `ppeDM(object.getClass(), "a")` calls, two method-name comparisons and one class
  name (`amcw`) in the Reclaim owner check.

## 1.1.2 / 38 (previous release)

**1.1.2** (versionCode 38) supports Google Photos 7.99.0.1007655401 (`52617560`). Build:
[build-1.1.2.json](build-1.1.2.json).

- **Cause.** In 7.99 the two strings that identified the Reclaim uploader class (`ccxa`) are in two
  different classes, so DexKit missed it. Every hook required every symbol, so the log showed
  `missing [ccxa]` and `Unsupported Photos / Android / ABI`, and PPE did nothing.
- **Startup gate.** Startup now checks only Android 17, 64-bit and arm64-v8a before it applies the
  Pixel XL Build identity, the system feature flags and the Video Boost router, as Pixelify does.
  Hooks that use Photos classes keep their own checks. A test with `ccxa` removed from the symbol
  cache still installed the identity and the router.
- **ccxa.** A new DexKit rule finds the one class that declares `ccbt m(cccq)` (7.99: `bmkr`).
  Its upload and cancel method names (7.98 `z`/`A`, 7.99 `d`/`e`) are found by their shape.
- **Not yet exercised on 7.99:** a Video Boost recording upload and a Reclaim run.

## 1.1.1 / 37

**1.1.1** (versionCode 37) fixes Video Boost upload routing and Reclaim finalization, adds a Video
Boost identity row to Compatibility & diagnostics, and redesigns the Reclaim page. Build:
[build-1.1.1.json](build-1.1.1.json). Screenshot: [reclaim-1.1.1.png](../docs/screenshots/reclaim-1.1.1.png).

- **Video Boost identity.** The startup capture of the phone's model ran again on every Reclaim
  scan and page build in the 7.98 port, after the Pixel XL identity was applied, so Video Boost
  uploads went out as Pixel XL. It now runs once. On the device a VB-02.MAIN upload made after a
  Reclaim scan logged `native model Pixel 8 Pro`; two module-on recordings had free covers and
  charged boosted videos, two module-off recordings had charged covers.
- **Reclaim finalization.** Photos' MediaActorVerifier rejected some reupload replies
  (`NON_MATCHING_GAIA_BACKEND_GAIA_ID_INVALID`). It is now accepted only on the thread running
  PPE's own write. Six test videos were reclaimed to 0 charged bytes, each stored once.
- **Not yet exercised on the device:** the new confirmation dialog, the progress card thumbnail and
  byte-based indicator, the equal-width sort row and the owner-check hook during a reclaim. They
  are the first things to check in the next version.

## 1.1.0 / 36

**1.1.0** (versionCode 36) is the release build of 1.5.0-dev: the same module, with the version name
set to 1.1.0. Build: [build-1.1.0.json](build-1.1.0.json).

## 1.5.0-dev / 36

**1.5.0-dev / 36** adds nine UI languages (简体中文, 繁體中文, Español, Português, Русский, 日本語,
한국어, Bahasa Indonesia, Bahasa Melayu) using standard Android resources. It also fixes the profile
card, which never appeared when Photos ran in a language other than English. A device log review led
to four optimizations:
- the 586 ms startup DexKit compatibility scan no longer runs when every symbol is resolved;
- policy results are memoized instead of forking a process per probe;
- the per-TextView `getIdentifier` call on the main thread is gone;
- translated strings are cached.

A backup mode change now offers **Restart now**, which closes and reopens Photos in one tap. This
was checked on the device for Original → Storage Saver → Original.

In an A/B of 10 cold starts per build, Photos used 7.3% less CPU in its first 8 s (−1.17 s). Launch
time and memory were within noise.

Checked in English, Simplified Chinese and Japanese: settings, Reclaim, diagnostics, backup probe and
self-tests. The READMEs are now available in all ten languages. See the
[languages and performance report](i18n-perf-1.5.0.md) and [build](build-1.5.0.json).

## 1.4.1-dev / 33

**1.4.1-dev / 33** removes the last classes pinned to Photos 7.98. New DexKit rules find the
router's stage-4 client-info class and its protobuf message, and the backup-offer caller. On 7.98
every symbol now comes from DexKit (`pinned fill 0, differ 0`): 1671 ms on the first start, 2 ms
from the cache. The backup probe passes. The Reclaim page gains shorter labels, a Material 3
confirmation dialog, a per-video progress card and a history list. The dialog was opened and
cancelled on the device with no crash. A full reclaim run with the new progress and history views
has not been done yet. See the [DexKit report](dexkit-1.4.1.md) and [build](build-1.4.1.json).

## 1.4.0-dev / 32

**1.4.0-dev / 32** resolves obfuscated Photos classes at runtime with DexKit instead of
pinning them to one Photos build. Version-independent rules, validated on 7.97 and 7.98, resolve
75 of 78 classes. On 7.98 the first scan takes 528 ms with 0 disagreements against the verified
names, and later starts use a 1–2 ms cache. The backend gate is now "all required symbols
resolved". Three classes were still pinned to 7.98 (fixed in 1.4.1).

## 1.3.2-dev / 31

**1.3.2-dev / 31** removes ten unused or redundant functions (dead code, the hidden back button,
a duplicate button factory and a redundant guard): 263 → 252 functions. No behaviour change
is intended. All 228 lookups resolve on 7.98, and the device regression passes (startup hooks,
backup probe, settings, diagnostics, Reclaim scan, selection, viewer, back). See
[build](build-1.3.2.json).

The policy executable is now built by current BBC (BFX format 2). It matches the retired
BFX-1 build on 21,480 device vectors and passes the in-app self-tests.

**Reclaim works on 7.98.** The test video went from 37,104,159 charged bytes to a re-uploaded
copy with 0 charged bytes. The first upload attempt timed out; Resume completed it. See the
[reclaim report](reclaim-7.98-1.3.2.md).

## 1.3.1-dev / 30

**1.3.1-dev / 30** removes the page back arrow (system back is kept, and stays above the
account sheet). Pixel model is greyed out while Unlimited Original Quality is on, and the
Video Boost description is corrected. Video Boost Storage Reclaim is rebuilt: overflow menu,
summary card, scan toggle, thumbnail rows with real metadata, empty states, and a bottom
action bar pinned on screen. Checked on 7.98 in light and dark themes; no reclaim was run. See
the [UI report](ui-1.3.1.md) and [build](build-1.3.1.json).

## 1.3.0-dev / 29

Development build **1.3.0-dev / 29** ports every backend hook to Photos
**7.98.0.1007591100 / 52591217**. Backup identity, Unlimited Storage Saver, the Video Boost
router and state observer, and Storage Reclaim are active again. The backup offer probe passes
for Pixel XL and Pixel 5. A read-only Reclaim scan read 74,145 cached records. Diagnostics shows
the right version, descriptions follow Photos' punctuation, and Reclaim uses Photos'
MaterialButton. No upload, deletion or reclaim was run. 7.97 is inactive in this build. See the
[port report](port-1.3.0.md), [symbol map](symbols-7.98-1.3.0.json) and
[build](build-1.3.0.json).

## Earlier development builds

- 1.2.2-dev / 28 (Photos 7.98 profile/settings and DexKit discovery): [profile report](profile-1.2.2.md)
- 1.2.1-dev / 27 (Photos 7.97 reclaim recovery and progress): [reclaim report](reclaim-1.2.1.md)

## Retained release and backend evidence

Verified on 2026-10-23, UTC+08:00. Pixel 8 Pro, Android 17 API 37 /
CP3A.261005.005 / 16271449; Photos 7.97.0.1000520730 / 52549361;
Vector 2.2 / 3080 / API 102.

| Area | Current evidence |
|---|---|
| 1.0.0 release | Package io.github.mrxsin.pixelphotosevolved, versionCode 24; v2 signature verified; loaded by Vector with policy self-tests and backup probe passing and settings preserved, checked 2026-10-26; module code unchanged from 0.6.6 |
| Build | 69-function canonical module (0.6.1); installed APK matches delivered artifact; unsigned APK and ARM64 input reproduce exactly; API 102 static check and v2 signature pass |
| Source constraint | Only Brainfuck/canonical XAX source; conventional tooling external; all retained paths scanned |
| Compiled checks | 42 classifier/gate/state/label vectors; 60 router invariants; 400 concurrent host operations |
| Brainfuck policy | Unchanged bytes: 18,187 independent offline vectors and 128 exact packaged ARM64 device vectors retained from 0.4; fresh BBC output matched |
| Startup identity | Exact Photos/API/ABI gate; 13 Build fields, 45 property reads, five additive 2016 flags; real model captured before spoof; backup probe passes |
| Selective Video Boost | Native BLANFORD hint + trusted MediaStore metadata + strict VB-02.MAIN + compiled BF policy 2; six exact hooks, private finalization queue, opaque operation-token correlation |
| Native upload evidence | Genuine manual and automatic raw uploads completed with remote format 1; native headers/client prepared; Pixel XL probe still passed afterward |
| Completed output | Two independent local/remote format-2 matches; both 2160Ã—3840 AV1 files fully decoded on-device, 128 and 134 frames, clean end-of-stream |
| Per-item quota | Disabled original/boosted: 11,401,750 / 8,176,531 charged bytes. Enabled: 0 / 7,039,859. Capture-time module states confirmed by user |
| Ordinary backup | Generated JPEGs uploaded manually and automatically with matching reported dimensions/size and zero charged bytes; prior generated MP4 checks retained |
| 0.6.5 Storage Saver | Pixel 2, 3 XL, 3a XL, 4 XL, 4a, 5 and 5a identities applied on-device; Photos client eligibility confirmed for Pixel 2 to Pixel 5; Pixel 5a not eligible per Photos (PIXEL_2021_MIDYEAR); uploads and quota untested |
| 0.6.5 settings | Photos type scale; Unlimited Original Quality / Unlimited Storage Saver (mutually exclusive) with model picker; Video Boost section with latest status; shared-axis transitions |
| 0.6.4 settings | Pixel Launcher Evolved-style segmented tiles; Backup, Video Boost and Compatibility & diagnostics only; master switch and Editing removed; diagnostics page with module, system and per-feature compatibility; checked 2026-10-26 |
| 0.6.4 package | App label, description, adaptive icon and versionName packaged from module/res with aapt2; shown in App info |
| 0.6.3 settings | Own profile card above Your data with a distinct icon; rewritten production copy; status lines separated; Back/reopen, single entry, persistence, light/dark and 1.3 font scale checked 2026-10-26 |
| 0.6.3 startup | Module loads, no FATAL/ANR; identity trace logging reduced from 7 lines to 1; backend code paths unchanged |
| Settings | In-Photos controls, native/router status, Back/reopen, persisted enabled controls and single profile entry checked on 0.6.1 |
| Backup mode | Earlier manual test used backup off; later automatic test verified Backup on / queue complete and left backup enabled |
| Themes / rotation | Successful 0.4 UI/recreation checks retained; not repeated for 0.6.1 |
| Native editing | Magic Eraser and Photo Unblur saved separate copies with Pixel XL active on 0.4; original JPEG hash unchanged; not repeated for 0.6.1 |
| Hot reload | Unsupported by pinned SDK application profile; restart Photos |

## Limits

The final quota check uses Photos' per-item remote metadata, not an independent
account-meter reconciliation. Original quality for the enabled original remains
user-reported; the agent independently checked original quota and reported size.
There was no fresh cloud-download byte comparison or visual enhancement assessment.
The native ReadyToPlay enum was not captured in the final recheck; native
format-2 records and complete output decoding establish completion.

Live retry/cancel/failure injection, simultaneous ordinary/Boost network uploads,
HEIC, and other modern editing workflows remain untested. Host concurrency tests
do not substitute for simultaneous network tests. The native observer reports
the last state in the process, not a per-file cloud job tracker.

The manual 0.6.1 recording has pre/post-upload unchanged-original evidence. The
automatic recording uploaded before its monitor baseline; only post-upload hash
stability is claimed for that recording. Decoding the final two boosted outputs
was read-only and left their hashes unchanged.

See the [evidence index](../docs/EVIDENCE.md),
[Video Boost implementation](../docs/VIDEO_BOOST.md), and
[independent result](INDEPENDENT_VALIDATION_0.6.1.md). Baseline reports describe
their older builds and support only the explicitly retained checks above.
