# Third-party notices

PT Relay is distributed under GPL-3.0-only. Complete corresponding source is included in the source distribution. No upstream author endorses this extension.

## Media service design reference

PT Relay drew on [mirrorb/minfo](https://github.com/mirrorb/minfo) ([reference revision](https://github.com/mirrorb/minfo/tree/a2cb3de9950780807aeedd65c223544444f94739)) for media reports, disc analysis and screenshots.

## Optional media service image

- MediaInfo CLI 26.10: [official corresponding source](https://mediaarea.net/en/MediaInfo/Download/Source); MediaInfoLib: [pinned source and license](https://github.com/MediaArea/MediaInfoLib/tree/5b7083d89033467a5266243c39846a0046e59451); ZenLib: [pinned source and license](https://github.com/MediaArea/ZenLib/tree/1f1a288b1497e1c4fee319b9c7210642d59a2577). The image includes the three license notices and does not use Debian's older dynamic MediaInfo library.
- go-bdinfo `69b06c7c9f7d5c392713bf3c2dc5db99ae4ff173`: [source and license](https://github.com/autobrr/go-bdinfo/tree/69b06c7c9f7d5c392713bf3c2dc5db99ae4ff173). Built from the pinned Go module; the image contains its COPYING. These programs run as independent executables and are not bundled into the browser extension.

## EasyUpload

- Repository: https://github.com/xheiop/easy-upload
- Snapshot: `198ad8a873f77fbeb87eb5eaf3abeb293a23d517` (7.0.18)
- Copyright (c) 2021 Rick Lee
- License: MIT, reproduced in `vendor/easy-upload/LICENSE`.
- Modifications: native extension entry point, isolated-world adapter execution, privileged request broker, local task storage, private-metadata cleaning, restricted page bridge, full site selection, and unconditional TangPT export prohibition. Existing source is bundled locally, never fetched at runtime.

## Auto-Feed

- Repository: https://github.com/tomorrow505/auto_feed_js
- Snapshot: `a760348a9f8c9d7379b2b6d4e14f6b35e4afcd68` (2.1.1.5)
- Author: tomorrow505; contributors acknowledged in `vendor/auto-feed/auto_feed.user.js`.
- License: GPL-3.0, reproduced in `LICENSE`.
- Modifications: build-time extraction of resource parsing and upload-form branches; original tools, UI, remote download clients, update mechanisms and automatic torrent downloads are not executed. Replaced cross-page URL serialization with tab-bound local tasks. Legacy file attachment is replaced by the extension cleaner. TangPT cannot export through this engine.
- Version 1.0.1 bypasses CyanBug's legacy positional textarea writer and regex-based description/MediaInfo splitting. The extension fills the named fields from the normalized resource instead.

## Bundled runtime libraries

Dependencies are pinned by `package-lock.json`. Their original license texts are included in `dist/licenses` by the build: jQuery (MIT), DOMPurify (Apache-2.0 OR MPL-2.0), CryptoJS (MIT), parse-torrent (MIT), buffer (MIT), path-browserify (MIT), and their transitive dependencies. Build tooling is not remotely executed by the installed extension.
