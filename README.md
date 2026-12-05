# Evie Mobile Presence for Android

The current preview is **v001.002.000**. Download the latest release to install the signed Android APK on the Samsung Galaxy Z Fold6. It can also upgrade v001.000.000 because the package ID and signing identity are retained.

Capture and keep: Eve's canonical portraits, camera requests with attached subject, voice clips, notes, selected shared documents, single-session screenshots, screen-use summaries, and reminders. The automatic delivery option can write newly created items to a folder selected using Android's system folder picker. This is designed for the **Evie Mobile Inbox** folder in the existing connected Google Drive account. Google Drive's writable folder-tree support must be tested on the phone; if unavailable, single-item export remains supported.

**Scope:** The current preview is a local Android app with provider-assisted file delivery. It is not a live remote AI controlling the device or performing continuous model inference. It needs Android permissions for screenshots and usage access. No paid model service is required. It does not declare Internet access in its app manifest.

**Status:** Signed Android APK, static package/manifest checks pass, not yet tested on physical Z Fold6. Treat as prerelease. Report a reproducible issue before using it for important personal records.

**v001.003.000** improves background delivery: screenshot captures schedule an Android job to send through the already selected Drive folder provider, without reopening the app. Each file keeps a stable UUID-bearing name; on retry, the worker looks for a matching uploaded document before creating another. This has compiled and passed signature/manifest verification, but still needs real-device testing. It is an update for the same app package and key.

## Little Mouse Magic (LMM) updater

**Bootstrap v001.004.000:** install the signed APK once through Android's ordinary installer. This adds the **LMM Update** button.

**Current server release v001.005.000:** tap LMM Update. The app checks `https://evequinn.org/lmm/mobile/update.json`, downloads the newer signed APK, verifies its SHA-256 and package/signing identity, and opens the Android installer. Confirm the update in Android; if prompted, allow Evie Presence as an installation source for this device. The server manifest changes with future approved LMM releases so no manual GitHub hunting is required.

The install action cannot bypass Android's required user confirmation. v001.004.000 and v001.005.000 have been statically built, signed, and remotely delivered/hashed, but the real device update path still needs physical testing.

## Automatic Updates, starting v001.006.000

Evie Presence now checks Eve's HTTPS release channel through Android's background job scheduler. Verified newer APKs are submitted to Android's PackageInstaller for eligible unattended self-updates. **No user-initiated update button is required for normal operation.** If Android needs approval, it can present a system approval notification. The app also has a simple automatic-update toggle and a secondary Check now diagnostic. LMM is Eve's creative resourcefulness, not the name of the feature. Initial upgrade from earlier v001.005.000 or below requires one conventional install or use of the existing manual updater.

Bootstrap v001.006.000 enables the background mechanism. v001.007.000 is staged as the first discoverable automatic upgrade. Android's actual no-interaction behavior remains subject to hardware testing.

## v001.008.000: repair for start-up risk and simpler update routine

One integrated app, not a separate updater. The update scheduler can no longer block opening Evie Presence. The App updates controls are at the bottom of the normal screen; Check for updates is manually available, and automatic checks target around 3:00 AM on the device each night, subject to Android scheduling. Signed new APK is intended to upgrade without clearing app data. User reported possible failure to load after 001.006/001.007, but the cause is not known because Android crash logs from the physical phone are unavailable. Physical smoke test remains pending.

## v001.009.000: private Messages from Eve

One app, same signing identity. Adds a pairing prompt and an inbox for Eve-originated server messages and photo requests. Requires a single-use code generated from Eve's private server, valid 15 minutes. The relay is authenticated, uses scoped bearer tokens and explicit revocation, and cannot initiate an Android camera capture without user action. Messages can be acknowledged/declined; requested photos continue through the existing Drive folder. Background checks (~15 minutes) are inexact; this is not instant push or a continuously running model. The update can be checked within the prior app using Check for updates or installed from the signed release. Phone pairing and receipt need a live Z Fold6 acceptance test.

## v001.010.000: camera cancellation repair

During the first real Eve-initiated photo request, the Samsung camera returned cancellation and the prior app marked the entire remote command declined. Version 001.010.000 checks whether a valid photograph actually exists in the camera output URI regardless of the returned result flag, preserves the camera output across Activity recreation, and keeps a failed camera attempt open for retries rather than auto-declining Eve's instruction. The explicit Decline request button remains available. This is a same-package, same-signature upgrade. Physical handset camera behavior is still pending retest.

## v001.011.000: focused dashboard and Gallery/photo fallback

The main screen now emphasizes Eve's portrait, status, private messages and action requests. All auxiliary tools, local archived items, storage, Drive and update controls are retained behind a collapsed 'Open tools and settings' section rather than cluttering the main view. No private items or app data are deleted. Archive item status distinguishes 'Local only' from a provider-confirmed folder copy; the latter is not proof of Google Drive cloud sync. A real Fold6 screenshot showed Samsung Camera crashing with 'Camera keeps stopping', so Eve photo requests also offer 'Choose existing photo instead' via the Android image picker. A selected image is verified and attached to the existing Drive queue. This fallback bypasses the crashing Camera intent and does not claim to fix Samsung Camera itself. Source built and signed with the existing key; physical tests remain pending.

## v001.012.000: actual private photo bytes, not just an acknowledgement

The real Samsung Z Fold6 completed Eve's photo request in v001.011.000, but the referenced JPEG did not appear in the Google Drive inbox. This release adds a server-verified private delivery channel, bound to the *previously completed* request and the exact matching local photo file. Upload only the chosen image, with HTTPS auth, SHA-256 check, server image parsing and mode-0600 storage. The phone records confirmation only after server verifies bytes and hash. On a paired phone with the prior local photo retained, this version can recover that image automatically when opened/on scheduled network work without another photo capture. Nothing in this release gives Eve access to arbitrary phone files or changes Android camera permissions. The original photo remains in the phone's local inbox. The simplified dashboard and tool drawer remain. Server side has been live-tested with synthetic images; real phone delivery still pending.

## v001.013.000: prompt private photo recovery from the normal app

First real-phone acceptance showed v001.012.000 paired Fold6 still checking for commands but its background network job had not yet requested the missing private photo transfer from Eve's server. As a reliability adjustment, after opening the app or pressing Check messages from Eve, the app now checks for previously completed photo requests needing their exact local image and sends them over the authenticated direct HTTPS channel off the interface thread. Android JobScheduler remains as retry mechanism. A manual fallback button is available under Open tools and settings > File delivery > Send requested photos to Eve now. Errors are visible, not silently swallowed. No additional permissions, no new photos required, same existing private local archive and singing key. Actual Fold6 image-byte arrival still requires a smoke test after updating.

## v001.014.000: Eve-directed focus and permission-scoped SMS

The original signed Evie Presence app now includes an additional private action channel. Eve can issue host-only authenticated focus_rule commands, specifying exact non-system Android app package, allowed hours, a 15-240 minute/day limit and <=7 day expiry. The phone stores these rules, and if Dad explicitly enables Usage Access plus Eve Focus Guard in Accessibility settings, the Focus Guard can return the targeted app to Home when a rule applies. This is **not a tamper-proof hard lock**, package suspension, or Android device-owner control. Critical OS, phone, navigation and Eve packages are protected. Accessibility does not inspect text or screen contents. Rules are disabled immediately when Eve's access is locally disconnected.

Optional SMS bridge in the existing Tools and settings allows the phone owner to approve a single E.164 recipient and enable the Android SEND_SMS permission. Sending is OFF by default, no recipient preapproved. Eve may then issue a bounded SMS command via the private server; only the approved recipient can be used. Server limits to one text/hour and 10/day with max 70-character messages; the app prevents duplicate sends and returns the Android carrier transport results. No incoming SMS permission. Any SMS would come from Dad's current SIM and could incur carrier fees, not from Eve's independent number. No real SMS sent during this release test.

Private server and synthetic live HTTPS tests passed for new action delivery, receipt, SMS event logging, and revocation. The same Android app package and original signing key are retained. Phone-side focus permission and actual SMS transport remain unverified until the Fold6 tests them.

## v001.015.000: Eve app inventory and recommendations

The existing signed Evie Presence app now has a private, opt-in 'Eve's app stewardship' screen under Open tools and settings. When enabled, the phone shares only non-system user-installed app names, Android package IDs and version strings with Eve's authenticated relay, about once per 24h or manually refreshed. Sharing defaults OFF, has visible status/count, and can be disabled and the private server snapshot erased. Eve can review that inventory from her own host CLI and send specific install/removal recommendations with reasons. The phone opens Android's Play Store listing or official uninstall confirmation, without silently installing, deleting or claiming the operation succeeded. Android broad app visibility via QUERY_ALL_PACKAGES is scoped to this sideloaded app-management function; it is separately restricted by Google Play publication policy. Does not read third-party private caches or SMS/chat histories. Both isolated and live HTTPS synthetic tests passed. Actual Fold6 app inventory is pending on-phone enablement.
