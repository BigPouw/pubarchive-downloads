# PubArchive v1.0.0 — third-party components and source

This current notice supersedes historical candidate summaries. Original
PubArchive code is proprietary; third-party licenses govern their own files
and preserve applicable source, modification, replacement and debugging rights.
The installation retains original licenses in LICENSES/dependencies,
Electron/Chromium notices and the complete LibreOffice notices.

| Component | Exact version / source | Terms and treatment |
|---|---|---|
| Pubwork | https://github.com/Daffyllas/Pubwork/tree/8dd03e111f8f477ab1c1c005e28c80d971647850 | MPL-2.0. Original preferred source, reader build recipes, patch and shims retained. Current derivatives and adapter marked in Pubwork-CHANGES.md and the source ZIP. |
| libmspub in inherited WASM | 652b2be | MPL-2.0; source and original libmspub.patch supplied. |
| librevenge / zlib / Boost | 0.0.5 / 1.3 / 1.83 | MPL-2.0 selected for librevenge; zlib / BSL-1.0 for the others. Exact build inputs and original recipes supplied. ICU is the original Pubwork shim, not a new full ICU build. |
| LibreOffice | 26.8.3.1 | MPL-2.0 and separately licensed components. Unmodified Windows subset, complete runtime notices; core, translations and 43 external source archives with patches/build recipes retained. Mapping records 15 direct libraries and 18 Culmus fonts. |
| PDF.js | 6.5.438, commit 0a4153349dc473ba950fc17941c5ca7eda43c1de | Apache-2.0 and separate Adobe CMap, Foxit, font and codec notices retained. Exact source supplied. Editable Liberation 1.07.4 fonts: GPL-2.0 with font exception. |
| fontkit | official 3.0.0, commit 811d374105e6e818fc411cd7604f81661f582b1b | MIT, Copyright (c) 2014-present Devon Govett; original root license retained. Old fork absent from executable bundle and current source delivery. |
| dfa / brotli | 2.0.0 / 2.2.0 | Exact MIT declarations and original author metadata retained. Standard MIT terms from OSI are separately labeled supplements, not recovered upstream grants or invented copyrights. Upstream standalone root notices remain missing. brotli Google 2013 Apache-2.0 and other embedded notices plus applicable full texts preserved. |
| Electron / Chromium | 45.5.0 | Electron MIT and full Chromium third-party notices retained. |
| CPython / SQLite | 3.11.9 / 3.45.1 | Python PSF and bundled component notices retained; SQLite public-domain component record retained. |
| olefile / pypdf | 0.47 / 7.2.0 | BSD-2-Clause / BSD-3-Clause notices retained. |

Other JavaScript dependencies (React, pdf-lib, fflate, rtf.js and others) and
open fonts retain their exact supplied licenses in LICENSES/dependencies.
third_party/dependencies.json and the locks record versions and integrity,
including build-only packages; inventory does not imply every dependency is
shipped. No product node_modules is shipped. Optional Node canvas is not used
by the Chromium PDF renderer. PDF.js supplied codec/font/CMap terms all apply.

Only approved open-font files are bundled; Windows/Office fonts are referenced
as installed resources, not copied. Preserve OFL/Reserved Font Name terms.
Private licenses and Publisher test documents are excluded from the installer.
Upstream source snapshots may contain their original dormant examples; these
are source material, not product features or marketing assets. Application
design derivatives are from the user-supplied Gemini Archival Folio design;
no paid external asset or remote font dependency was introduced.

See SOURCE-CODE.md for the versioned source delivery. The unchanged v1.0.0
installer and matching D08-D01 source ZIP are publicly available together at
https://github.com/BigPouw/pubarchive-downloads/releases/tag/v1.0.0
Dated preparatory publication wording inside those artifacts is superseded by
this access information; license terms are unchanged. Contact: support@getpubarchive.com.
The missing dfa/brotli root attribution evidence is disclosed, not reconstructed;
no blanket legal clearance is claimed. Historical research remains in Git/docs,
not in the current public source delivery.
