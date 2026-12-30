# SleepyLlama release presentation

Use this as a guide for future reviewed releases, not as a claim that one exists now.

1. Embed the approved artwork at an immutable public commit, e.g. `![SleepyLlama release cover](https://raw.githubusercontent.com/Degenerate-Apps/SleepyLlama/<COMMIT_SHA>/docs/media/cover.jpg)`.
2. Include a short friendly one-line summary, then the actual version, status (stable or prerelease), platform and verified exact package names.
3. List the changes and remaining limitations from the actual release candidate. Distinguish visual blanking/dimming from hardware power or brightness, avoid unsupported compatibility or performance claims.
4. Describe install/portable instructions, the verified signature and checksum flow, explicit update confirmation, safe restore/exit and rollback, and what was actually tested. Distinguish signed release metadata from Windows Authenticode signing; do not encourage bypassing protections.
5. Link exact verified CI results and any source revision. Never alter earlier release assets, signature files, digests, tags or workflow results merely to refresh presentation.
6. Only include actual public, synthetic or intentionally consented screenshots with clear captions. Never publish owner monitor IDs, personal settings, device details, credentials, private app source/artwork, or private logs.

No public production updater key, endpoint or release is configured by this document.
