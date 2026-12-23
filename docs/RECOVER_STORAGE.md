# Recover storage page

**Recover storage** in the Pixel Photos Evolved menu (under Library Manager) lists every photo and video that uses
account storage and re-uploads the ones you select, so the new copies use none. It works with any media type Photos
records a charge for. The [Video Boost page](VIDEO_BOOST_RECLAIM.md) has the same design and handles Video Boost videos only.

## What the page shows

| State | Page |
|---|---|
| Looking | The banner's shape spins while PPE takes a fresh snapshot of Photos' records |
| Found | The storage in use, the number of items and Largest or Newest first in the banner; below it All / Photos / Videos filters with their sizes and a thumbnail grid |
| Nothing found | A check mark and **Check again** |
| Running, paused | Items done, the current step, and Pause or Resume |
| Done | The storage freed, and **Check again** |

The banner is small and has one size in every state, and each part has a fixed place in it. The history appears together
with the first result, so nothing on the page is pushed around. Every page of the menu opens at its top.

Tap items to select them, or use select all in the toolbar; it selects what the current filter shows. **Re-upload**
opens a sheet with the selected size, the steps and what is lost. Nothing is changed before **Re-upload** is tapped in
that sheet.

## How it works

- **List.** `sf_lib` rows with `quota_charged_bytes > 0`, one per dedup key. The snapshot is rebuilt each time the page
  looks, because the next step deletes cloud copies. Items whose file name has no known media type are left out, as in
  Library Manager.
- **Engine.** The same seven-step engine and journal as [Video Boost Reclaim](VIDEO_BOOST_RECLAIM.md): download, check,
  delete the cloud copy, upload again, check the result. One job runs at a time.
- **Two kinds of job.** Recover storage items carry `mime` in the journal and Video Boost items do not, also in journals
  from earlier versions. Each page shows, pauses and resumes only its own job, and lists only its own history. Starting
  a job while the other page has an unfinished one shows which page to finish it on.
- **Library Manager.** Its Recover storage action is unchanged, except that its progress is on this page.

The thumbnail grid is built four rows at a time and 48 items at a time (**Show more**). The banner's shapes stop spinning
when the page closes. Motion follows Android's animation setting.

## Evidence: small banner and the Video Boost page (Pixel 8 Pro, Android 17, Photos 8.4.0, 2026-12-23, storeRoot be142f89...)

Filled pages were checked with a **test-only build** (root 6497e779..., and the build before two
spacing changes; not committed). It has the same stand-in for the engine as described below, and its Video Boost page lists the 40
newest ordinary videos.

- EXECUTED (this build): menu order (Video Boost under Backup); Recover storage looking and then empty with **Check again**,
  about 8 s after a cold start with 33,097 items; the Video Boost page with its switch on top, empty state and its seven
  history items; that switch turned off and on again, each value kept after reopening the page; the Backup page without a Video Boost section; Library Manager opening. Installed APK equal to the
  committed one.
- EXECUTED (test-only build): both pages opened from a scrolled menu at their top; looking, found, select all, the sheet,
  running, Pause, Resume and done with the banner at one size and place; the filter **Videos** and Newest; a paused Recover
  storage job, during which the Video Boost page says to finish that job first. Dark theme; light theme at font size 130%.
- MEASURED (test-only build): 0 of 290 frames janky, 99th percentile 16 ms, while flinging the filled Video Boost page.
- EXECUTED: no crash of Photos in the log during these checks.
- NOT RUN: a real re-upload (it deletes cloud copies); a paused
  Video Boost job blocking Recover storage; TalkBack; animations switched off; other languages on the phone; Android 13 to
  16; the Pixel 11 Pro.

## Evidence: first version of the page (Pixel 8 Pro, Android 17, Photos 8.4.0, 2026-12-23, storeRoot 3906bf0f...)

The account on the test phone has no item with charged bytes, so the filled page was checked with a **test-only build**
(root 4db30855..., not committed): items count as charged by their file size (newest 300), and the engine is replaced by a
stand-in that only walks a job through running, paused and done. The engine's download, delete and upload functions and the
journal writes are not in that build, so it cannot change the library.

- EXECUTED (this build): the menu row, the page while looking, the empty state, **Check again**, history with the three
  earlier Recover storage items only, Back to the menu, Library Manager opening. Installed APK equal to the committed one.
- EXECUTED (build before this one, storeRoot b2036833...): the Video Boost page with its seven items only.
- EXECUTED (test-only build): list and total, the filters **All** and **Videos**, Largest and Newest, single selection and
  select all, **Show more**, the sheet and **Cancel**, running, Pause, Resume and the finished state with the freed amount;
  while a Recover storage job runs, the Video Boost page shows only its own history and **Scan Video Boost** says to finish
  the other job first. Dark theme; the list, the sheet and the Video Boost page also in the light theme.
- MEASURED (test-only build): 20 of 4,198 frames janky (0.48%), 99th percentile 17 ms, while filtering, sorting and selecting.
- EXECUTED: no crash of Photos in the log during these checks.
- Found and fixed on the way: a list opened right after the other page could stay empty; the toasts were cut off.
- NOT RUN: a real re-upload from this page (it deletes cloud copies); starting a job from Library Manager with this build;
  a Video Boost job blocking this page; TalkBack; a phone with animations switched off; other languages on the phone;
  Android 13 to 16; the Pixel 11 Pro.
