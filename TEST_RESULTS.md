# PDF Voice V3.0.3 — PDF upload fix

Live diagnosis: the current deployment returned HTTP 200 for the homepage and a valid PDF.js worker. Its dynamic chunk 530.379818581ca4892a.js defined module 7343 as an empty function. The reader called that module's missing validatePDF export when opening any PDF. The public artifacts establish this immediate fault, but not the underlying reason the remote build omitted the module.

Fix: the GridPulse animation, validation, segmentation, parsing and voice selection are included directly in the listening studio browser module. Canonical library files can be maintained using the build-time sync script. The automatic post-build check confirms the reader core, worker and version marker are included in the static export.

Validation:
- Clean npm ci: passed.
- Next.js production webpack build with CI=1 and VERCEL=1: passed.
- TypeScript and five unit tests: passed.
- Static bundle integrity check: passed.
- Chromium browser smoke: Grid effects, invalid upload, two-page PDF extraction, simulated playback/pause/resume/complete/stop, page navigation, 360px and 768px layouts: passed.
- Independent browser checks with real PDF.js and no mocked speech: normal PDF, 12-page PDF, no-text PDF, password-protected PDF, successful recovery, renamed non-PDF, correct version marker and no uncaught page errors: passed.
- Actual new Vercel deployment and audible speech on the user's device have not been tested.
