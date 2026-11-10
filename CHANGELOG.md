# Changelog

All notable changes to this hub are documented here. Dates are `YYYY-MM-DD`.
This project loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]
### Changed
- README: added an answer-first summary, an FAQ (board choice, Coral, LiteRT, AI HAT+, edge vs Physical AI, runtimes, TOPS, ROS 2), and a Companion Guides section; headings no longer carry emoji so anchors stay stable; runtime rows link to their deep-dive pages.
- Hero image: compressed from 961 KB to 171 KB and fixed its aspect ratio; added descriptive alt text.
- All section pages: descriptive titles and a consistent navigation footer linking back to the hub.
- Resources: added the companion guides and other active sister lists; fixed awesome-lint errors.

- Add more quick-win project pages (Coral caveat demo, TFLite-Micro keyword spotting, ROS 2 perception).
- Expand `diagrams/` with rendered architecture images.

## [0.1.0] - 2026-05-31
### Added
- Initial repository skeleton and README with hardware + runtime overview tables.
- `knowledge-roadmap.md` (Phase 0 → Phase 7).
- `renames-and-deprecations.md` covering 2024–2026 changes (LiteRT, Coral, RPi AI Kit, ROS 2 LTS, OpenVINO Model Optimizer/Open Model Zoo).
- Section landing pages: getting-started, concepts, hardware-landscape, runtimes-and-sdks, edge-pipelines, robotics-and-ros2, beginner-projects, deployment-and-optimization, industry-landscape, awesome-resources.
- Hardware deep-dives: Jetson, Raspberry Pi + Hailo, RK3588, Intel/AMD, discrete NPUs.
- Two flagship quick-wins: Raspberry Pi 5 + AI HAT+ live detection; Jetson YOLO detection.
- CI: `awesome-lint` workflow and `lychee` link-check workflow (PR + weekly cron).
- Issue/PR templates and CONTRIBUTING with a strict resource quality bar.

[Unreleased]: https://github.com/Premchand006/awesome-embedded-ai-stack/commits/main
[0.1.0]: https://github.com/Premchand006/awesome-embedded-ai-stack/releases
