# BOS audit: Fakh Patches / LinkedIn (2026-12-17)

Upstream: amfakh/fakh-patches v2.32.2, GPL-3.0, based on heyymichii/michii-patches.
LinkedIn: com.linkedin.android, APKM from APKMirror, supported 4.1.1264-4.1.1287, 53 patches.

Checked LinkedIn extension code:
- No tracker/analytics SDK, no advertising ID reading, no update checker in the LinkedIn extension.
- Network only: media/document download from licdn.com and lnkd.in short-link resolving, both user-visible features.
- Clipboard writes only on copy-text / diagnostics-report user action; share-link sanitizer rewrites copied/shared links.
- Disable analytics + Block device fingerprinting stop LinkedIn analytics/ad ID and Microsoft Fraud Protection fingerprint.

BOS changes:
- GmsCore support patch default OFF (needs microG RE; default-on would break Google sign-in without it).
- Anonymous profile viewing in-app switch default OFF (opt-in only).
- Material You in-app switch default OFF (opt-in appearance change).
- Ghost mode was already default OFF in-app.

Warnings:
- Patched LinkedIn violates LinkedIn ToS; account restriction/ban is a real risk (another patch project removed LinkedIn after its test account was banned). Anonymous/Ghost increase that risk; leave them off unless wanted.
- Whole Fakh bundle also contains patches for ~29 other apps, including premium unlocks for unrelated apps. They are merged into BOS All Patches as-is (same as hxreborn); do not select patches for apps you do not use.
- Not device-tested by Orion. Sign in with email/password; Google sign-in needs GmsCore patch + microG RE.

Privacy defaults pass (2026-12-17, v2.32.3): GmsCore support default OFF for every app
(13 patches, incl. LinkedIn); LinkedIn Anonymous profile viewing / Ghost mode /
Material You patch default OFF (in-app switches already OFF); Fix push notifications
(Firebase certificate spoof, detikcom + KOMPAS.com) default OFF. Disable analytics /
Hide ads stay default ON. patches-list.json regenerated defaults to match source.

Second privacy pass (2026-12-17, v2.32.4): LinkedIn Expand lnkd.in links patch + feature default OFF; Material You patch + in-app feature default OFF for every app (Confluence, FOMO, Genius, GitHub, Goodreads, Jira, LinkedIn, Muslim Pro, Radio Indonesia); GitHub Show contribution graph / Graph accent color / Show fork count / Delete branches / File icon theme patches + features default OFF; DopamineTV Spoof device ID + Disable integrity check default OFF; IDN Allow Developer options default OFF. All remain opt-in. patches-list.json defaults updated to match source.
