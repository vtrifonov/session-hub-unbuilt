# Notifications and remote approval keys

- **NOTIFY-1** (MUST) (inferred) Push when a fresh, conflict-free session starts waiting for an approval, an answer or quota recovery and stays waiting for a short confirmation period; push once per wait, with a per-session cooldown and a global burst cap.
- **NOTIFY-2** (MUST) (inferred) Treat sessions already waiting at hub startup as a baseline and never announce them; count a failed send as announced and never retry it.
- **NOTIFY-3** (MUST) (inferred) Keep question text, tool names, arguments and transcript content out of every push payload; payloads carry generic text and an opaque link only.
- **NOTIFY-4** (MUST) (inferred) Fetch any rich banner text from the phone afterwards with a single-use, device-bound token of a few minutes, over the private listener only.
- **NOTIFY-5** (MUST) (inferred) Subscribe web push only from the phone's private HTTPS origin after installation to the home screen and an explicit tap, accept endpoints only on the browser vendors' push hosts, and send a test only to the device that asked.
- **NOTIFY-6** (MUST) (inferred) Send native push first and skip web push for a device whose native push was accepted or ambiguous; send web push only when the native send was definitely refused or never reached the service.
- **NOTIFY-7** (MUST) (inferred) Open the waiting conversation on tap, and hold the last delivered target per device in memory for a couple of minutes so only that device can claim it once.
- **NOTIFY-8** (MUST) (inferred) Enroll a phone approval key only through a separate single-use ticket, a hardware-backed key whose fingerprint the owner compares, and a typed confirmation at an interactive terminal on the computer; cap the number of keys and remove them with revoke-key and revoke-all.
- **NOTIFY-9** (MUST) (inferred) Accept a remote approval only when it is signed by an enrolled key over the session, tool call, input digest, mode and timestamp, is fresh, and matches a live re-read of the dialog; the server refuses risky tools, subagent calls, protected paths and inputs that cannot be shown in full.
- **NOTIFY-10** (MUST) (inferred) Keep a process-wide approval kill switch that fails closed on any unrecognized value while declining and answering keep working.
- **NOTIFY-11** (SHOULD) Remove a subscription only when the push service reports it gone or invalid, and keep it on transient errors.
- **NOTIFY-12** (SHOULD) Tag each wait separately, so a second wait on the same session alerts instead of silently replacing the first banner.
- **NOTIFY-13** (SHOULD) Give waiting pushes a lifetime of about an hour, so phones that just locked still receive them.
- **NOTIFY-14** (SHOULD) Strip escape and invisible characters from rich text, redact token-shaped secrets and cut it to a fixed length.
- **NOTIFY-15** (MAY) Let the operator decline or choose an option from the expanded banner after a fresh biometric check; a watch may decline or choose but never approve.
- **NOTIFY-16** (MUST) (inferred) Give each push target kind (waiting session, owner question) its own link pattern and fixed alert line on the native push, accept only those patterns, and fall back to the session list for anything else.
- **NOTIFY-17** (SHOULD) Let an already open page handle a notification tap in place, and never land a tap on a triage card tab.

## Excluded

- An approve control in the browser.
- A third-party relay for pushes.
- Broad always-allow rules from the phone beyond a narrow single-rule case.
