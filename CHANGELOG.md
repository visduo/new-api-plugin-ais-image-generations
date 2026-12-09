---
changelogVersion: 1
plugin: "visduo_ais-image-generations"
version: "3.5.0"
locale: "en"
translations:
  zh-CN: CHANGELOG.zh-CN.md
---
# Changelog

## [3.5.0]

### Added

- Generate images with `68-gemini-nano-banana-3-as` and `82-gemini-nano-banana-3-as`.

### Removed

- Drop the retired Adobe and superscaled model families (`66-`, `70-`, `72-`, `83-` and `86-` prefixes) from the supported model list.

### Migration

- Remove the retired model IDs from channel model mappings and price tables, and add the two Nano Banana 3 models before enabling them.
