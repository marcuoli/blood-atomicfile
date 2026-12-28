# Security

Use GitHub private vulnerability reporting for sensitive reports. Include the revision, platform and a minimal synthetic example. Omit secrets and personal data.

Use application-controlled paths in trusted directories. Replacement has last-writer semantics. There is no destination fingerprint, transaction journal or power-loss guarantee. Never retry a replacement as a fallback for failed create-only publication.
