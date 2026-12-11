# Video Boost behavior

## 1.1.8 (Photos 8.3)

Reclaim's upload step (and Recover storage, which shares it) passes Photos' upload-cancellation enum to the upload task.
PPE found that enum as the one class using `CANCELLED_BY_OPTIMISTIC_ACTION` and `ACCOUNT_STORAGE_FULL`. Photos 8.3 added a
second enum with both (it starts with `CANCELLATION_TYPE_UNKNOWN`), so the match was ambiguous and the enum, the upload task
class and their two members stayed missing: 178 of 182 symbols, and the upload step could not run. The rule now also needs
`NOT_CANCELLED`, the right enum's first constant (one class on 7.99, 8.0 and 8.3). EXECUTED on a Pixel 8 Pro with Photos
8.3.0.1035852144: one rescan, 182 of 182 symbols, `missing []`. NOT RUN: a real Reclaim or Recover storage run on 8.3
(it deletes the cloud copy before re-uploading).

## 1.1.7

The upload router needs a captured native device profile (the phone's real model, maker and build ID, read before the
backup identity is applied). Up to 1.1.6 it also required that model to be "Pixel 8 Pro", so the router never started on
other phones. That check is gone: which uploads are routed is still decided per item (Photos' own Video Boost job hint and
the media checks below), so a phone without Video Boost recordings routes nothing. EXECUTED on a Pixel 11 Pro: router
installed, diagnostics show Video Boost uploads ✓ Compatible and "Uploads as Pixel 11 Pro". NOT RUN: a real Video Boost
upload on the Pixel 11 Pro.

## 1.1.6 (Photos 8.2)

PPE gives a verified Video Boost job its own batch media-item queue: a new instance of Photos' creator class that then
takes the original queue's items. Photos 8.2 added a reference field to that class that only the queue's owner sets
after construction, and the finalization task checks it with `Preconditions.checkState`. The private queue had it null,
so every Video Boost finalization threw `IllegalStateException` on the media-item RPC thread and Photos crashed on each
upload retry. Now every instance reference field that the constructor leaves null is copied from the original queue
(no member names are used; on 7.99 to 8.1 there is no such field and nothing is copied). The log line
`Video Boost upload: private queue took the original's wiring; fields copied N` shows when it happens. EXECUTED on a
Pixel 8 Pro with Photos 8.2.1.1030128190: the pending Video Boost upload retried, logged `fields copied 1`, reached the
native identity step and Photos did not crash.

## 1.1.1

Only the raw **VB-02.MAIN** upload of a Video Boost recording is sent with the phone's own
identity; covers and all other uploads use the Pixel XL identity, and Reclaim reuploads follow the
Backup setting. In 1.1.0 the captured real model was overwritten with "Pixel XL" once the Reclaim
page opened or a scan ran, so later Video Boost uploads were sent as Pixel XL. 1.1.1 captures the
model once. Every Video Boost upload logs `Video Boost upload: native model <model>`, and
**Compatibility & diagnostics** shows a **Video Boost identity** row (captured model, last upload,
status) so a regression after a Photos update is visible.

Development build **1.2.2-dev / 28** restores the profile entry and full settings
page on Photos **7.98.0.1007591100 / 52591217**. DexKit 2.3.0 discovers and installs a
read-only native Video Boost state observer. Backup identity, selective upload routing
and Storage Reclaim remain gated to **7.97.0.1000520730 / 52549361**; on 7.98 they are
inactive. The settings page shows this limitation and disables the reclaim action.
No upload, deletion or reclaim was initiated by this compatibility check.

The previously validated 7.97 behavior is described below.

Development build **1.2.1-dev** repairs reupload and adds progress to automatic [Video Boost Storage Reclaim](VIDEO_BOOST_RECLAIM.md).
After explicit selection and confirmation, it verifies a full-quality recovery copy,
deletes only the selected cloud original and its Trash copy, then reuploads the same
bytes. The replacement loses its Video Boost processing flag. The scan uses cached
cloud metadata. The established upload routing described below is unchanged.

Ordinary uploads retain the process-start Pixel XL baseline. Verified temporary
Video Boost uploads use captured real-device headers/client information. Global
Build values never toggle per upload. The upload router does not alter video bytes or force
processing flags; Google Photos owns the upload protocol and cloud workflow.

## Eligibility and scope

Routing requires the supported Photos/API/ABI gate, a captured native device
profile (any model since 1.1.7; 1.1.6 and earlier required a Pixel 8 Pro), master and detection controls, Photos' native **BLANFORD** job hint,
a trusted `content://media` asset, strict **VB-02.MAIN** filename grammar,
nonempty video/mp4 metadata and actual compiled ARM64 BF decision 2.
Filename candidates alone never authorize native identity.

The bounded MediaStore scan groups VB-01/02/03 candidates by recording ID, up to
500 rows. This diagnostic scan is separate from upload authorization. The native
observer hooks uxk.c(caly):uxi, preserves its return value, and decodes NeedsUpload,
Uploading, Processing, ReadyToPlay and PermanentlyFailedProcessing. Its status is
the last recognized process state, not a per-file job/completion tracker.

## Native boundaries

All six signatures, return types and instance modifiers are checked before
activation. Hooks use stable IDs and PROTECTIVE mode. Before startup spoofing,
the module captures actual model, manufacturer and build ID. It then installs the
normal Pixel XL baseline. The host-generated Cronet user agent is built on the first
upload (not at startup) with the actual model and build ID, byte-identical to the one
built before the baseline was installed (checked 2026-12-06).

| Boundary | Scoped behavior |
|---|---|
| ccdb.c(cccq,ccai):void | Reset reused provider context and mark eligible new upload |
| cdbs.a():Map | Copy marked uploader headers and replace only User-Agent |
| ccdb.j(ccbx,cccx):void | Retain verified job and opaque operation token after native finalization |
| ccad.c(ccbu,Runnable):void | Give verified job a private native queue; preserve session, job and callback |
| bnwx.g():cqfs | Clone matching singleton request/client; retain all media entries and other metadata |
| ccdb.f(cccx,String,cccj):ccbx | Restore eligible resumed-upload context; retain marked in-flight identity |

Synchronized weak maps follow provider, job, token and request-owner lifetimes.
Correlation uses immutable native **cqfp.e upload tokens**, never media
fingerprints. Tokens are not decoded, logged, exported or rewritten. The immutable
client snapshot follows the request owner across native RPC retries. Missing
tokens and unknown mixed batches pass through unchanged. The private queue keeps
ordinary items out of a native-identity finalization batch.

Disabling controls prevents new decisions; marked in-flight operations retain
their native identity through finalization. Covers, processed outputs and other
ordinary inputs are not routed as temporary raw assets.

## Verified results

Genuine manual and automatic temporary uploads completed with remote Blanford
format 1 and native routing events. Ordinary generated JPEG controls completed
with matching reported size/dimensions and zero charged bytes. The automatic
test verified native backup on / queue complete and left backup enabled.

The later independent two-recording comparison found:

| Module | Original charged bytes | Boosted charged bytes |
|---|---:|---:|
| Disabled | 11,401,750 | 8,176,531 |
| Enabled | 0 | 7,039,859 |

Both completed native format-2 outputs decoded fully at 2160×3840 AV1, with
128 and 134 frames and clean end-of-stream. Original means the retained unboosted
VB-01.COVER version, not temporary raw VB-02.MAIN. Temporary raw quota does not
determine the final boosted output charge.

The user identified capture-time module states. The agent independently checked
the selected quota records and decoded outputs; Original quality labeling remains
user-reported. See [independent validation](../report/INDEPENDENT_VALIDATION_0.6.1.md)
and the [evidence index](EVIDENCE.md) for provenance and limits. Live failure/retry/
cancel injection and simultaneous ordinary/Boost network uploads remain untested.
