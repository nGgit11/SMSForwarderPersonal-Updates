# SMS Forwarder Personal downloads

Application source remains private. This repository contains signed APK downloads and public update metadata only.

## Current release 1.15

[Download version 1.15](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/download/v1.15/app-release.apk), or open the installed app's **Settings > App updates > Check for updates**. On older versions, Check for updates is directly in Settings.

Update over your existing release installation without uninstalling to retain destinations, overrides and history. If Android asks for installation permission, allow it, return to the app and tap Install downloaded update again. A debug build cannot accept these release-signed updates.

## Changes in version 1.15

Version 1.15 (19) fixes a Salmon sign-in code that Important only previously skipped. The app now recognizes common login and sign-in labels, including spaced and hyphenated forms. Recognized branded codes use the existing short OTP format and send priority.

Important only also recognizes more sign-in failures, device changes, card charges and reversals, and account debits. The original wording remains available on the source phone.

Update in place to keep your settings. Request a fresh Salmon code to check delivery on your receiving phone.

## Changes in version 1.14

- GCash device-link OTP wording now uses short code copies and authentication queue priority.
- What to forward is visible on Home and Settings: Normal filtering, Important only, Battery only and Forward all.
- Important only requires a supported code or specific account/security, payment, load/subscription or service event from any sender. Saved contacts and sender overrides do not bypass it; explicit brand blocks still apply.
- Battery only suppresses SMS and missed-call alerts; low-battery alerts require their own enabled switch and selected destination.
- Forward all bypasses content filters, blocked brands and repeat suppression. Existing message formatting, routes and stop/expiry/uncertain-send protections still apply.
- New default filters cover borrowing/credit invitations, app/voting campaigns and generic safety reminders.
- Mode changes discard excluded unsent work; changing back does not automatically replay it. Submitted SMS cannot be recalled.
- Diagnostics includes the selected mode and code-detection/short-copy flags without OTP values.

Update in place to retain settings. Normal filtering remains selected on upgrade; choose Important only to save SMS credits. Enabled call/battery alerts remain active in Important only. Originals stay on the source phone.

Unit tests, debug/release lint, instrumentation APK compilation and signed packaging were validated. No live SMS delivery or device instrumentation is claimed. Request a fresh GCash OTP and check the actual destination phone; carrier receipts do not prove recipient visibility.

## Changes in version 1.13

Recognized branded authentication messages now default to a short copy such as OTP: 123456 (SSS OTP). The code retains leading zeroes and case; the short sender label removes dotted/link-shaped punctuation. Boilerplate, links and extra footers are omitted. Originals remain on the source phone. Settings > Forwarding & SIM lets you disable Short OTP texts from branded senders or enable the separate all-senders option.

Shortening requires one unambiguous supported code. Ambiguous messages keep the complete fallback format. Existing sender-specific compatibility, filtering, blocks, routing, remote STOP, expiry and uncertain-send protections remain in place.

Authentication work is prepared and dispatched before routine queued messages, including authentication beyond the normal batch limit. New authentication arrivals can defer remaining routine sends; an SMS already submitted cannot be interrupted. Old prepared or submitted messages are not automatically reformatted or resent.

The SSS manual comparison suggests content-sensitive filtering after submission, but does not identify the responsible operator or receiving layer. Carrier receipts still do not prove recipient display. The minimal format reduces possible trigger text and fits one SMS segment; actual receipt needs a fresh phone test.

Unit tests, debug/release lint, Android test APK compilation, signed packaging and signing-identity verification passed. No device was connected for instrumentation or live SMS testing. Update in place and request a fresh SSS code, then check the intended recipient.

## Changes in version 1.12

Settings > Low-battery alerts adds an opt-in SMS warning to one number you choose. It uses the global Sending SIM preference atpreparation; one active SIM uses its actual slot. Save the enable switch, destination and optional final-reminder setting before testing.

The first warning is eligible at 15% or below while not actually charging: Notice: phone battery 15%. Charge ASAP! One final reminder defaults on and becomes eligible 24 hours after the first send attempt if still low and not charging: Final reminder: phone battery 10%. Charge ASAP! Both use the current percentage and fit one SMS segment. There is no third warning in the episode. Observed recovery above 30% resets the limit.

Battery readings reuse existing background queue work, normally scheduled every 15 minutes. No continuous service or extra permission is added. A connected charger does not suppress an alert if Android reports that the battery is not actually charging. Android power controls can delay checks, and a phone that has powered offcannot send a reminder.

Check battery now shows the real percentage, charging state and preview without sending SMS or changing the warning limit.Settings/diagnostics show the last check and submitted count; exported reports omit the destination.

Limits survive restarts and log clearing. Pending warnings recheck battery, settings and destination before sending. Turning the feature off or changing its destination cancels unsent warnings and starts a fresh limit; disabling only the final reminder keeps the first warning eligible. Global stop and remote STOP prevent sending. Unknown outcomes cannot be manually replayed. Delivery reports still do not prove recipient visibility.

Unit tests, debug/release lint, test APK compilation, signed packaging and signing-identity verification passed. No device was connected for instrumentation or live battery/SMS tests. Update in place, enable the feature, save one preferred number, and start with Check battery now.

## Changes in version 1.11

Missed-call settings now offer a daily summary for unknown callers, defaulting to 19:00 local time when call alerts are enabled. Saved Contacts continue to receive individual alerts. Contactspermission is required to distinguish them; individual alerts continue if lookup is unavailable.

Custom time accepts 18:30 through 23:59 inclusive. Unknown calls captured at or after the cutoff are included in the next evening's report. AM/PM follows the call time. Each destination with calls receives only this short format: Notice: Unknown Calls - 8 times (AM), 3 times (PM). No names, numbers, Phone footer or zero-count report are included.

Counts survive app restarts and retain existing call deduplication. The summary follows captured destination routes and the global Sending SIMpreference at preparation. Settings shows pending counts; diagnostics includes the selected time and AM/PM totals.

Enable all missed-call alerts controls both individual alerts and summaries independently of SMS forwarding. Turning it off discards pending call counts and unsent alerts. Turning only daily mode off restores individual unknown-call alerts for future calls and discards pending counts/unsent summaries. Remote STOP discards old counts too. Already submitted messages cannot be recalled.

Android background controls can delay the evening job. Unprepared overdue counts wait for the next evening; a prepared but unsent report expires at midnight to avoid an old report adding another SMS on a later day. Check failed/uncertain reports in Messages & delivery before retrying. No old SMS is automatically resent.

Unit tests, debug/release lint, Android test APK compilation and signed packaging passed. No device was connected for instrumentation or live scheduling tests. Update in place, keep Contacts/Phone/notification access allowed, then test a saved caller and an unsaved caller before the evening cutoff. Existing EastWest OTP compatibility remains in place.

## Changes in version 1.10.1

EastWest OTP wording compatibility defaults on under Settings > Forwarding & SIM. For exact sender EASTWEST withan unambiguous numeric code, it omits only the leading NEVER SHARE YOUR OTP. sentence from the forwarded copy. The remaining text stays complete under existing selected formats, web-link and punctuation settings. Source originals remain unchanged; keep codes private.

This follows a successful manual comparison in which removing that sentence made the forward visible. The previous complete joined message had already been submitted with carrierreceipts, so the responsible filtering layer remains unconfirmed. Changed segment boundaries or transient delivery differences cannot be ruled out.

The switch restores original wording for future preparations. Other banks and different/embedded warnings are unaffected. The sample preview and diagnostics show when the adjustment applies, without exporting codes. Short-code mode retains priority. Existing routes, blocks, calls, expiry and remote-stop protections remain in place.

Update in place without uninstalling, then request a fresh EastWest code and check the intended recipient. No old sent, delivered, uncertain or already-prepared messages are automatically resent or reformatted. Actual receipt still needs phone validation. Unit tests, debug/release lint, Android test APK compilation and release signature checks passed; no phone/emulator was connected for live tests.

## Changes in version 1.10

- Advertising campaigns now catches clear lifestyle/treatment and seasonal marketing, including the supplied GoRocky example.
- Settings > Blocked brands stops every message from selected original branded sender IDs, including OTPs/payments. This explicit block wins over Always forward and important senders, and cancels remaining unsent work.
- Subscription activation/expiry/renewal and service-restoration notices receive stronger protection across providers. Payment protection remains in place.
- EASTWEST defaults to complete joined SMS; generic security adviceno longer triggers numbered OTP splitting. Explicit transport preferences and Tonik compatibility remain available.
- Forwarding & SIM has expandable sender-specific format settings. Optional short-code and short-important-notice lists default empty, retain full source originals and support compatibility tests. Unknown/ambiguous wording stays complete.
- Try a sample estimates SMS segments. Joined display still costs multiple segments when required; the complete reported Globe warning remains three typical GSM segments. An optional recognized short security reminder can reduce its length.
- Blocked captures with outgoing history cannot be replayed through Filtered. Diagnostics include capture time/route metadata and format counts without message bodies or custom sender lists.

The supplied missing payments, expiry notice, outage update and both EastWest parts were already submitted and had carrier delivery reports. Recipient display still requires testing; these reports do not prove filtering or visibility. SMS routing and missed-call behavior are unchanged.

After updating, test one fresh EastWest OTP and a new payment/subscription notice on the intended destination. If needed, use Forwarding & SIM > Formats for selected senders to try the optional short formats. Add GoRocky in Blocked brands only if no message at all from that sender should pass. Old messages are not automatically resent.

## Changes in version 1.9

- Per-SIM ringing-state tracking supplements notification metadata to route missed-call alerts to the matching saved SMS destination. The global Sending SIM preference still controls sending.
- Unknown or conflicting incoming-SIM evidence is labeled SIM unknown and uses the selected fallback. Diagnostics show state evidence and fallback use.
- Duplicate summary, child, enriched and reminder notifications are suppressed using retained call history. Distinct observed ringing sessions remain separate.
- Dotted contact names are preserved in generated call alerts. Ordinary SMS web-link filtering remains enabled.
- No new Android permissions or database migration. Update in place to keep settings and history.

After updating, open Settings > Missed-call alerts and choose Reconnect listener. Clear old Phone notifications, miss one call to each source SIM and verify one alert at each matching destination. Actual SIM/OEM behavior still needs phone validation. If routing falls back, export a new report promptly.

## Changes in version 1.8

- Missed-call status shows listener connection, Phone notifications seen, missed notifications recognized, unique alerts saved and the latest reason. Reconnect listener and a separate missed-call log help diagnose failures without exporting caller text.
- Capture supports Phone notifications with missing categories/timestamps and fresh single-call summaries. Old, aggregate and ongoing notifications produce skip reasons. The prior report proved connection but did not identify the rejection condition, so actual phone testing remains necessary.
- Received voucher/reward notices are protected before promo words; invitations to earn a future voucher remain filterable.
- New Network and SIM offers rules cover order-today, WiFi sales, load/top-up and GB/UNLI marketing. Product names alone do not block confirmed transactions. The category can be disabled, and sender overrides retain priority.
- One Save report& diagnostics entry replaces duplicate Settings links. Diagnostics has one Save diagnostic report button beside Clear all logs, expandable sections and newest-first events. Current section headers remain reachable while scrolling.
- Log clearing preserves core message/delivery records, pending queue work, settings and duplicate protection.
- Messages & delivery separates Captured, Queued, Delivery and Filtered. Opening Queued or returning to it automatically rechecks eligible work, respecting global stop and uncertain-send protections.
- Recheck & queue on a filtered messageapplies current rules without allowlisting its sender. Use it for the earlier Maya voucher if still within expiry; old messages are not automaticallyresent.

After updating, clear old Phone missed-call notifications, open Missed-call alerts, request Reconnect listener and miss a fresh single call. Compare Seen, Recognized and Saved counts, then actual receipt and Messages & delivery. If it still fails, export a new report promptly; version 1.7 lacked the necessary rejection events.

No new permissions are added. The database upgrade preserves records. Existing forwarding destinations, sender overrides, remote STOP/START and compatibility options remain intact.

## Changes introduced in version 1.7

Missed-call alerts now offer **Follow incoming SIM**. Identified SIM 1 calls use the saved SIM 1 SMS destination; identified SIM 2 calls use the SIM 2 destination. Missing/conflicting metadata uses your selected fallback. All alerts use the global Sending SIM preference; one active SIM follows the existing first-destination behavior. Some Phone apps omit SIM metadata, so test both routes on your device.

**Remote stop & start** is optional and off until configured in Settings. Save two different ten-character printable secrets, or generate random ones. Commands are ordinary SMS to either SIM number in the source phone:

```text
SFSTOP <STOP secret>
SFSTART <START secret>
```

Use one space after the command label and replace the placeholder with your exact secret. Letters, numbers, symbols and printable Unicode are supported; secrets are case-sensitive. The short command label is additional to the ten-character secret. RCS/chat does not trigger this receiver.

STOP turns global forwarding off and discards earlier unsent SMS/call alerts. START resumes future forwarding with existing routes and sending SIM. The command receiver remains active while forwarding is off. A shared sending lock and persistent stop cutoff prevent old queue work or late failure callbacks from reviving discarded sends. An already-submitted SMS cannot be recalled.

START must have a fresh SMS timestamp after the most recent applied command and arrive within ten minutes. Wait a few seconds after STOP before sending a newly composed START. Duplicate receipts and older START timestamps are rejected. Static secrets can be reused by anyone who knows them.

Only salted verification hashes are stored. Once configured, command messages are withheld from app forwarding/history even when incorrect, malformed or disabled. No acknowledgement SMS is sent. Reports omit secrets and verifiers.

The source phone must receive SMS and be allowed to run. Network delay, force-stop, uninstalling or revoked SMS permission can prevent remote control. Android Messages and the sending phone may retain command copies. Keep the START secret away from a destination phone that may be lost, and replace a lost destination before resuming. This controls forwarding; it is not a remote wipe.

No new Android permissions are added. Existing forwarding destinations, sender overrides, Tonik and long-message settings remain intact. Test STOP, a wrong START, a fresh valid START and both call routes before relying on the feature.

## Changes introduced in version 1.6

- Improved credit/cash-advance and starter-pack promo filtering. Authentication, actual transaction notices and successful subscriptionconfirmations remain protected.
- Optional seven-day suppression of repeated non-critical branded text on the same incoming SIM and destination. Different codes and important confirmations are exempt. Existing sender overrides retain priority.
- HIFIN added to the visible verification-sender defaults, alongside AUTHMSG, TWVerify, VerifyTWL, VONAGEVFY, PIN and NOTICE. Defaults can be disabled and additional exact IDs added.
- Settings separated into focused pages, with Save report at the top of Diagnostics.
- Optional short numeric verification-code format, off by default. Read warnings and expiry on the source phone when using it.
- Optional missed-call SMS alerts, off by default. Select a saved destination in Settings, enable alerts and grant Android notification access. Caller details depend on the Phone app, and SMS charges apply.
- New content-free diagnostic fields for repeated messages, short-code formatting and missed-call configuration.

Tonik compatibility, native joined long messages, web-link removal and existing destination settings remain available. Accepted messages are not automatically resent. Unknown/new brands still receive content-based protection and conservative forwarding. Sender-list membership is forwarding priority, not proof of identity or a complete OTP-provider directory.

## Delivery and phone testing

The reported Lazada attempts were captured but received a negative carrier report; HIFIN received a successful carrier report while the user reported no visible message. Filtering improvements and optional formatting do not guarantee recipient display.

Check actual receipt on bothAndroid and iPhone. Request fresh authentication messages; do not replay expired codes. For missed calls, test a new missed call after enabling the feature and access, then verify alerts stop when disabled. Hidden caller details, group-summary-only dialers and manufacturer restrictions can limit alerts. Old calls are not scanned, and no call-log permission is used.

Android grants broad notification access, but this feature processes only Phone-app missed-call notifications. Other apps' notifications are ignored. Queued call alerts expire after one hour and are cancelled before dispatch if alerts are disabled or access is revoked.

Unit tests, debug/release lint, Android test APK compilation and signed release packaging passed. Noconnected phone/emulator was available to execute device tests. Real carrier acceptance and recipient visibility require phone testing.

## Verification and earlier releases

The app checks APK SHA-256, package, announced version and installed signing identity before opening Android's installer. Each release includes checksum metadata.

[Live update metadata](https://raw.githubusercontent.com/nGgit11/SMSForwarderPersonal-Updates/refs/heads/main/update.json)

- [1.13 short branded OTPs and authentication priority](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.13)
- [1.12 low-battery alerts](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.12)
- [1.11 daily unknown-call summaries](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.11)
- [1.10.1 EastWest OTP wording compatibility](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.10.1)
- [1.10 campaigns, brand blocks and message formats](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.10)
- [1.9 missed-call SIM evidence and duplicate fixes](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.9)
- [1.8 capture diagnostics and message review](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.8)
- [1.7 remote control and incoming-SIM call routing](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.7)
- [1.6 filtering,repeated offers and missed calls](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.6)
- [1.5 verification senders and link removal](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.5)
- [1.4.1 OTP compatibility and receipt wording](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.4.1)
- [1.4 notifications and configurable filters](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.4)
- [1.3.1 OTA validation](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.3.1)
- [1.3 baseline](https://github.com/nGgit11/SMSForwarderPersonal-Updates/releases/tag/v1.3)

For a problem, save a diagnostic report and note the approximate time,sender ID and actual recipient outcome. Do not share OTP values, private messages or phone numbers.
