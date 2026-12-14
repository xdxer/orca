# DingTalk connector live-verification evidence

Screenshots from an isolated Orca dev profile (one test agent, Scout) and a dedicated test robot in a test organization, zh UI.

Redactions, applied in the page before capture unless noted:

- The paired owner's DingTalk name is shown as `Owner`.
- The machine name is shown as `this-mac`, or cropped out with the composer (05).
- The QR code is blurred (03); the pairing code is masked in the image (04).
- The Client ID in 06 is made up; DingTalk rejected it with the wrong secret.

`logs/` holds the DingTalk side of the same conversations as read back with `dws chat message list` (ids removed), and a diagnostics export.
