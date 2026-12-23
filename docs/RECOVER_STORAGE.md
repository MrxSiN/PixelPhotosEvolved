# Recover storage page

**Recover storage** in the Pixel Photos Evolved menu (under Library Manager) lists every photo and video that uses
account storage and re-uploads the ones you select, so the new copies use none. It works with any media type Photos
records a charge for. The [Video Boost Storage Reclaim page](VIDEO_BOOST_RECLAIM.md) handles Video Boost videos only.

## What the page shows

| State | Page |
|---|---|
| Looking | The hero shape spins while PPE takes a fresh snapshot of Photos' records |
| Found | The storage in use, a photos/videos bar, All / Photos / Videos filters, Largest or Newest first, and a thumbnail grid |
| Nothing found | A check mark and **Check again** |
| Running, paused | Items done, the current step, and Pause or Resume |
| Done | The storage freed, and **Check again** |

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

The thumbnail grid is built four rows at a time and 48 items at a time (**Show more**). The hero shapes stop spinning
when the page closes. Motion follows Android's animation setting.

## Evidence (Pixel 8 Pro, Android 17, Photos 8.4.0, 2026-12-23, storeRoot 3906bf0f...)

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
