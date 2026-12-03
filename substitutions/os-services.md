# Substitution: operating-system services

## What the original used

The desktop operating system's per-user service manager to keep the hub running across logins, its secret store to hold the prompt-history key through a small locally compiled helper, and its menu bar for the desktop client.

## What any replacement must provide

- A per-user background service that restarts on login and on crash, installable and removable by a script with a preview.
- A secret store that keeps a symmetric key out of files and process arguments, and fails fast instead of blocking on an interactive prompt when unattended.
- A status surface on the desktop for the glanceable client.
- For heavy jobs: the short-term load average, and process lookups that return a start time as well as an ID, so a reused process ID is never taken for a live holder; atomic file creation for slot records.

## Known alternatives

A user-level init system with a desktop keyring on other systems; a tray icon in place of the menu bar.

## How to tell the replacement is right

Reboot and log in: the hub is running without a terminal open. Lock the secret store: sending reports history unavailable instead of hanging.
