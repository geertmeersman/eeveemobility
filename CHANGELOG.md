# Changelog

## [v1.0.5](https://github.com/geertmeersman/eeveemobility/tree/v1.0.5) (2026-12-21)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v1.0.4...v1.0.5)

**Merged pull requests:**

- fix: add async\_remove\_entry to clean up store when config entry is deleted [\#221](https://github.com/geertmeersman/eeveemobility/pull/221) ([geertmeersman](https://github.com/geertmeersman))
- fix: set minimum HA version 2026.12.0 in manifest, remove VERSION file [\#219](https://github.com/geertmeersman/eeveemobility/pull/219) ([geertmeersman](https://github.com/geertmeersman))

## [v1.0.4](https://github.com/geertmeersman/eeveemobility/tree/v1.0.4) (2026-12-08)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v1.0.3...v1.0.4)

**Merged pull requests:**

- fix: replace deprecated UNDEFINED with Undefined from homeassistant.helpers.typing [\#218](https://github.com/geertmeersman/eeveemobility/pull/218) ([geertmeersman](https://github.com/geertmeersman))
- ci: combine PR workflows into single pr.yml [\#217](https://github.com/geertmeersman/eeveemobility/pull/217) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove redundant DISCORD\_WEBHOOK from step-level env [\#216](https://github.com/geertmeersman/eeveemobility/pull/216) ([geertmeersman](https://github.com/geertmeersman))
- fix: use env var for Discord webhook conditional [\#215](https://github.com/geertmeersman/eeveemobility/pull/215) ([geertmeersman](https://github.com/geertmeersman))
- chore: remove Discord references from README [\#214](https://github.com/geertmeersman/eeveemobility/pull/214) ([geertmeersman](https://github.com/geertmeersman))
- chore: skip Discord notification if webhook secret is not set [\#213](https://github.com/geertmeersman/eeveemobility/pull/213) ([geertmeersman](https://github.com/geertmeersman))
- fix: add maintainer badges and full changelog link to release template [\#212](https://github.com/geertmeersman/eeveemobility/pull/212) ([geertmeersman](https://github.com/geertmeersman))
- fix: get version from draft release instead of semver-action [\#211](https://github.com/geertmeersman/eeveemobility/pull/211) ([geertmeersman](https://github.com/geertmeersman))
- Add local brand assets [\#196](https://github.com/geertmeersman/eeveemobility/pull/196) ([frenck](https://github.com/frenck))

## [v1.0.3](https://github.com/geertmeersman/eeveemobility/tree/v1.0.3) (2026-10-23)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v1.0.2...v1.0.3)

**Closed issues:**

- Integration blocking Home Assistant Core from writing to core.restore\_state [\#178](https://github.com/geertmeersman/eeveemobility/issues/178)

**Merged pull requests:**

- fix: let release-drafter determine version via semver-increment, remove semver-action [\#210](https://github.com/geertmeersman/eeveemobility/pull/210) ([geertmeersman](https://github.com/geertmeersman))
- fix: add Release prefix to release name template [\#209](https://github.com/geertmeersman/eeveemobility/pull/209) ([geertmeersman](https://github.com/geertmeersman))
- fix: migrate release-drafter to new format, remove deprecated version-resolver [\#207](https://github.com/geertmeersman/eeveemobility/pull/207) ([geertmeersman](https://github.com/geertmeersman))
- fix: add semver-increment patch to Maintenance and Documentation categories [\#206](https://github.com/geertmeersman/eeveemobility/pull/206) ([geertmeersman](https://github.com/geertmeersman))
- chore: only trigger release drafter on custom\_components changes [\#204](https://github.com/geertmeersman/eeveemobility/pull/204) ([geertmeersman](https://github.com/geertmeersman))
- chore: update release drafter template, remove beta release and dev-current workflows [\#203](https://github.com/geertmeersman/eeveemobility/pull/203) ([geertmeersman](https://github.com/geertmeersman))
- feat: add workflow to auto-label PRs without custom\_components changes as skip-changelog [\#202](https://github.com/geertmeersman/eeveemobility/pull/202) ([geertmeersman](https://github.com/geertmeersman))
- docs: move features section below badges [\#201](https://github.com/geertmeersman/eeveemobility/pull/201) ([geertmeersman](https://github.com/geertmeersman))
- docs: improve README with detailed sensor and platform information [\#200](https://github.com/geertmeersman/eeveemobility/pull/200) ([geertmeersman](https://github.com/geertmeersman))
- docs: add downloads \(latest release\) badge to README [\#199](https://github.com/geertmeersman/eeveemobility/pull/199) ([geertmeersman](https://github.com/geertmeersman))
- chore: add local brand assets [\#198](https://github.com/geertmeersman/eeveemobility/pull/198) ([geertmeersman](https://github.com/geertmeersman))
- chore: add semver fallback for missing tags in release workflows [\#197](https://github.com/geertmeersman/eeveemobility/pull/197) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump EndBug/add-and-commit from 10 to 11 [\#195](https://github.com/geertmeersman/eeveemobility/pull/195) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/stale from 10 to 11 [\#194](https://github.com/geertmeersman/eeveemobility/pull/194) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: update funding configuration, improve issue template, and enha… [\#193](https://github.com/geertmeersman/eeveemobility/pull/193) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump actions/checkout from 6 to 7 [\#192](https://github.com/geertmeersman/eeveemobility/pull/192) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/dependency-review-action from 4 to 5 [\#191](https://github.com/geertmeersman/eeveemobility/pull/191) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/github-script from 8 to 9 [\#190](https://github.com/geertmeersman/eeveemobility/pull/190) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump hugo19941994/delete-draft-releases from 2.0.0 to 3.0.0 [\#189](https://github.com/geertmeersman/eeveemobility/pull/189) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump EndBug/add-and-commit from 9 to 10 [\#188](https://github.com/geertmeersman/eeveemobility/pull/188) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump release-drafter/release-drafter from 6 to 7 [\#187](https://github.com/geertmeersman/eeveemobility/pull/187) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 6 to 7 [\#186](https://github.com/geertmeersman/eeveemobility/pull/186) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.2](https://github.com/geertmeersman/eeveemobility/tree/v1.0.2) (2026-01-03)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v1.0.1...v1.0.2)

**Merged pull requests:**

- fix: Improved HTTP request handling by enabling automatic redirect following [\#185](https://github.com/geertmeersman/eeveemobility/pull/185) ([geertmeersman](https://github.com/geertmeersman))

## [v1.0.1](https://github.com/geertmeersman/eeveemobility/tree/v1.0.1) (2025-12-27)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v1.0.0...v1.0.1)

**Closed issues:**

- Don't get sensors? [\#183](https://github.com/geertmeersman/eeveemobility/issues/183)

**Merged pull requests:**

- fix: safe access coordinator data, fixes \#183 [\#184](https://github.com/geertmeersman/eeveemobility/pull/184) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump actions/upload-artifact from 5 to 6 [\#182](https://github.com/geertmeersman/eeveemobility/pull/182) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 5 to 6 [\#180](https://github.com/geertmeersman/eeveemobility/pull/180) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/upload-artifact from 4 to 5 [\#179](https://github.com/geertmeersman/eeveemobility/pull/179) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: archived ruff-actions replaced [\#177](https://github.com/geertmeersman/eeveemobility/pull/177) ([geertmeersman](https://github.com/geertmeersman))
- chore\(release\): improved release workflow [\#176](https://github.com/geertmeersman/eeveemobility/pull/176) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.14.0 to 0.14.1 [\#174](https://github.com/geertmeersman/eeveemobility/pull/174) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump colorlog from 6.9.0 to 6.10.1 [\#173](https://github.com/geertmeersman/eeveemobility/pull/173) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump github/codeql-action from 3 to 4 [\#171](https://github.com/geertmeersman/eeveemobility/pull/171) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.3 to 0.14.0 [\#170](https://github.com/geertmeersman/eeveemobility/pull/170) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.2 to 0.13.3 [\#169](https://github.com/geertmeersman/eeveemobility/pull/169) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.1 to 0.13.2 [\#168](https://github.com/geertmeersman/eeveemobility/pull/168) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.13.0 to 0.13.1 [\#167](https://github.com/geertmeersman/eeveemobility/pull/167) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.12 to 0.13.0 [\#166](https://github.com/geertmeersman/eeveemobility/pull/166) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/stale from 9 to 10 [\#165](https://github.com/geertmeersman/eeveemobility/pull/165) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/github-script from 7 to 8 [\#164](https://github.com/geertmeersman/eeveemobility/pull/164) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/setup-python from 5 to 6 [\#163](https://github.com/geertmeersman/eeveemobility/pull/163) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.11 to 0.12.12 [\#162](https://github.com/geertmeersman/eeveemobility/pull/162) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.10 to 0.12.11 [\#161](https://github.com/geertmeersman/eeveemobility/pull/161) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.9 to 0.12.10 [\#160](https://github.com/geertmeersman/eeveemobility/pull/160) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump actions/checkout from 4 to 5 [\#159](https://github.com/geertmeersman/eeveemobility/pull/159) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.8 to 0.12.9 [\#158](https://github.com/geertmeersman/eeveemobility/pull/158) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.7 to 0.12.8 [\#157](https://github.com/geertmeersman/eeveemobility/pull/157) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v1.0.0](https://github.com/geertmeersman/eeveemobility/tree/v1.0.0) (2025-08-06)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.12.1...v1.0.0)

**Merged pull requests:**

- chore: Pass config\_entry explicitly to DataUpdateCoordinator to avoid C… [\#156](https://github.com/geertmeersman/eeveemobility/pull/156) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.12.5 to 0.12.7 [\#155](https://github.com/geertmeersman/eeveemobility/pull/155) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): update pip requirement from \<25.2,\>=8.0.3 to \>=8.0.3,\<25.3 [\#154](https://github.com/geertmeersman/eeveemobility/pull/154) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.3 to 0.12.5 [\#153](https://github.com/geertmeersman/eeveemobility/pull/153) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump hugo19941994/delete-draft-releases from 1.0.1 to 2.0.0 [\#152](https://github.com/geertmeersman/eeveemobility/pull/152) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.2 to 0.12.3 [\#151](https://github.com/geertmeersman/eeveemobility/pull/151) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore\(deps\): bump ruff from 0.12.1 to 0.12.2 [\#150](https://github.com/geertmeersman/eeveemobility/pull/150) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.12.1](https://github.com/geertmeersman/eeveemobility/tree/v0.12.1) (2025-06-30)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.12.0...v0.12.1)

**Merged pull requests:**

- chore\(deps\): bump ruff from 0.12.0 to 0.12.1 [\#149](https://github.com/geertmeersman/eeveemobility/pull/149) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: meta bug in events data [\#148](https://github.com/geertmeersman/eeveemobility/pull/148) ([geertmeersman](https://github.com/geertmeersman))

## [v0.12.0](https://github.com/geertmeersman/eeveemobility/tree/v0.12.0) (2025-06-26)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.11.0...v0.12.0)

**Closed issues:**

- Integration stopped working [\#141](https://github.com/geertmeersman/eeveemobility/issues/141)

**Merged pull requests:**

- fix: updated Eevee token mechanism, fixes \#141 [\#147](https://github.com/geertmeersman/eeveemobility/pull/147) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.11.13 to 0.12.0 [\#146](https://github.com/geertmeersman/eeveemobility/pull/146) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: reduce to 1 commit when releasing [\#145](https://github.com/geertmeersman/eeveemobility/pull/145) ([geertmeersman](https://github.com/geertmeersman))
- fix: sync dev-current workflow trigger [\#144](https://github.com/geertmeersman/eeveemobility/pull/144) ([geertmeersman](https://github.com/geertmeersman))
- chore\(deps\): bump ruff from 0.11.12 to 0.11.13 [\#143](https://github.com/geertmeersman/eeveemobility/pull/143) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.11.2 to 0.11.12 [\#142](https://github.com/geertmeersman/eeveemobility/pull/142) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<25.1,\>=8.0.3 to \>=8.0.3,\<25.2 [\#136](https://github.com/geertmeersman/eeveemobility/pull/136) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.9.9 to 0.11.2 [\#131](https://github.com/geertmeersman/eeveemobility/pull/131) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.9.7 to 0.9.9 [\#128](https://github.com/geertmeersman/eeveemobility/pull/128) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.9.3 to 0.9.7 [\#127](https://github.com/geertmeersman/eeveemobility/pull/127) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.11.0](https://github.com/geertmeersman/eeveemobility/tree/v0.11.0) (2025-01-28)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.11...v0.11.0)

**Merged pull requests:**

- fix: deprecation - new options flow properties [\#123](https://github.com/geertmeersman/eeveemobility/pull/123) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.6 to 0.9.3 [\#122](https://github.com/geertmeersman/eeveemobility/pull/122) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.4,\>=8.0.3 to \>=8.0.3,\<25.1 [\#121](https://github.com/geertmeersman/eeveemobility/pull/121) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: github sync dev-current workflow [\#118](https://github.com/geertmeersman/eeveemobility/pull/118) ([geertmeersman](https://github.com/geertmeersman))
- chore: codespell [\#117](https://github.com/geertmeersman/eeveemobility/pull/117) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.4 to 0.8.6 [\#116](https://github.com/geertmeersman/eeveemobility/pull/116) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: pretty-format-json [\#115](https://github.com/geertmeersman/eeveemobility/pull/115) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.8.3 to 0.8.4 [\#114](https://github.com/geertmeersman/eeveemobility/pull/114) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.2 to 0.8.3 [\#113](https://github.com/geertmeersman/eeveemobility/pull/113) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.8.0 to 0.8.2 [\#112](https://github.com/geertmeersman/eeveemobility/pull/112) ([dependabot[bot]](https://github.com/apps/dependabot))
- fix: github workflow delete pre-releases on release [\#110](https://github.com/geertmeersman/eeveemobility/pull/110) ([geertmeersman](https://github.com/geertmeersman))
- fix: beta release zip file [\#109](https://github.com/geertmeersman/eeveemobility/pull/109) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.7.4 to 0.8.0 [\#108](https://github.com/geertmeersman/eeveemobility/pull/108) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.3 to 0.7.4 [\#107](https://github.com/geertmeersman/eeveemobility/pull/107) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.2 to 0.7.3 [\#106](https://github.com/geertmeersman/eeveemobility/pull/106) ([dependabot[bot]](https://github.com/apps/dependabot))
- chore: zip\_release for hacs [\#105](https://github.com/geertmeersman/eeveemobility/pull/105) ([geertmeersman](https://github.com/geertmeersman))
- docs: release template [\#104](https://github.com/geertmeersman/eeveemobility/pull/104) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump colorlog from 6.8.2 to 6.9.0 [\#103](https://github.com/geertmeersman/eeveemobility/pull/103) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.1 to 0.7.2 [\#102](https://github.com/geertmeersman/eeveemobility/pull/102) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.7.0 to 0.7.1 [\#101](https://github.com/geertmeersman/eeveemobility/pull/101) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.3,\>=8.0.3 to \>=8.0.3,\<24.4 [\#100](https://github.com/geertmeersman/eeveemobility/pull/100) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.9 to 0.7.0 [\#99](https://github.com/geertmeersman/eeveemobility/pull/99) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.11](https://github.com/geertmeersman/eeveemobility/tree/v0.10.11) (2024-10-08)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.10...v0.10.11)

**Merged pull requests:**

- fix: async for blocking file system operations [\#98](https://github.com/geertmeersman/eeveemobility/pull/98) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.6.8 to 0.6.9 [\#97](https://github.com/geertmeersman/eeveemobility/pull/97) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.7 to 0.6.8 [\#96](https://github.com/geertmeersman/eeveemobility/pull/96) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.5 to 0.6.7 [\#95](https://github.com/geertmeersman/eeveemobility/pull/95) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.4 to 0.6.5 [\#94](https://github.com/geertmeersman/eeveemobility/pull/94) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.6.2 to 0.6.4 [\#93](https://github.com/geertmeersman/eeveemobility/pull/93) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.5.4 to 0.6.2 [\#91](https://github.com/geertmeersman/eeveemobility/pull/91) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.2,\>=8.0.3 to \>=8.0.3,\<24.3 [\#87](https://github.com/geertmeersman/eeveemobility/pull/87) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.10](https://github.com/geertmeersman/eeveemobility/tree/v0.10.10) (2024-07-26)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.9...v0.10.10)

**Closed issues:**

- Charging costs [\#47](https://github.com/geertmeersman/eeveemobility/issues/47)

**Merged pull requests:**

- fix: improve device\_tracker address fetching [\#86](https://github.com/geertmeersman/eeveemobility/pull/86) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.5.1 to 0.5.4 [\#85](https://github.com/geertmeersman/eeveemobility/pull/85) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.5.0 to 0.5.1 [\#83](https://github.com/geertmeersman/eeveemobility/pull/83) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.10 to 0.5.0 [\#82](https://github.com/geertmeersman/eeveemobility/pull/82) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<24.1,\>=8.0.3 to \>=8.0.3,\<24.2 [\#81](https://github.com/geertmeersman/eeveemobility/pull/81) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.9 to 0.4.10 [\#80](https://github.com/geertmeersman/eeveemobility/pull/80) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.8 to 0.4.9 [\#79](https://github.com/geertmeersman/eeveemobility/pull/79) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.7 to 0.4.8 [\#78](https://github.com/geertmeersman/eeveemobility/pull/78) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.5 to 0.4.7 [\#77](https://github.com/geertmeersman/eeveemobility/pull/77) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.4 to 0.4.5 [\#76](https://github.com/geertmeersman/eeveemobility/pull/76) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.3 to 0.4.4 [\#75](https://github.com/geertmeersman/eeveemobility/pull/75) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.2 to 0.4.3 [\#74](https://github.com/geertmeersman/eeveemobility/pull/74) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.4.1 to 0.4.2 [\#73](https://github.com/geertmeersman/eeveemobility/pull/73) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.7 to 0.4.1 [\#72](https://github.com/geertmeersman/eeveemobility/pull/72) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.3.4 to 0.3.7 [\#71](https://github.com/geertmeersman/eeveemobility/pull/71) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.9](https://github.com/geertmeersman/eeveemobility/tree/v0.10.9) (2024-03-25)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.8...v0.10.9)

**Merged pull requests:**

- fix: User agent changed + no data fetching when car disabled [\#69](https://github.com/geertmeersman/eeveemobility/pull/69) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.3 to 0.3.4 [\#68](https://github.com/geertmeersman/eeveemobility/pull/68) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.8](https://github.com/geertmeersman/eeveemobility/tree/v0.10.8) (2024-03-23)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.7...v0.10.8)

**Merged pull requests:**

- fix: config flow [\#67](https://github.com/geertmeersman/eeveemobility/pull/67) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.7](https://github.com/geertmeersman/eeveemobility/tree/v0.10.7) (2024-03-22)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.6...v0.10.7)

**Merged pull requests:**

- refactor: improve github workflows & config flow, bump aioeeveemobility [\#66](https://github.com/geertmeersman/eeveemobility/pull/66) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.2 to 0.3.3 [\#65](https://github.com/geertmeersman/eeveemobility/pull/65) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.6](https://github.com/geertmeersman/eeveemobility/tree/v0.10.6) (2024-03-13)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.5...v0.10.6)

**Merged pull requests:**

- fix: limit fetching of events to 50 [\#64](https://github.com/geertmeersman/eeveemobility/pull/64) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.5](https://github.com/geertmeersman/eeveemobility/tree/v0.10.5) (2024-03-13)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.4...v0.10.5)

**Merged pull requests:**

- fix: remove debug output [\#63](https://github.com/geertmeersman/eeveemobility/pull/63) ([geertmeersman](https://github.com/geertmeersman))
- docs: bug\_report markdown [\#62](https://github.com/geertmeersman/eeveemobility/pull/62) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.4](https://github.com/geertmeersman/eeveemobility/tree/v0.10.4) (2024-03-13)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.3...v0.10.4)

**Merged pull requests:**

- fix: set HA currency from user settings [\#61](https://github.com/geertmeersman/eeveemobility/pull/61) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.3.0 to 0.3.2 [\#60](https://github.com/geertmeersman/eeveemobility/pull/60) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.2.1 to 0.3.0 [\#59](https://github.com/geertmeersman/eeveemobility/pull/59) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.3](https://github.com/geertmeersman/eeveemobility/tree/v0.10.3) (2024-02-14)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.2...v0.10.3)

**Merged pull requests:**

- fix: improved battery attribute in device tracker [\#57](https://github.com/geertmeersman/eeveemobility/pull/57) ([geertmeersman](https://github.com/geertmeersman))
- refactor: lint [\#56](https://github.com/geertmeersman/eeveemobility/pull/56) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.2.0 to 0.2.1 [\#55](https://github.com/geertmeersman/eeveemobility/pull/55) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.14 to 0.2.0 [\#54](https://github.com/geertmeersman/eeveemobility/pull/54) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): update pip requirement from \<23.4,\>=8.0.3 to \>=8.0.3,\<24.1 [\#53](https://github.com/geertmeersman/eeveemobility/pull/53) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump release-drafter/release-drafter from 5 to 6 [\#52](https://github.com/geertmeersman/eeveemobility/pull/52) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.8.0 to 6.8.2 [\#51](https://github.com/geertmeersman/eeveemobility/pull/51) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.13 to 0.1.14 [\#50](https://github.com/geertmeersman/eeveemobility/pull/50) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/dependency-review-action from 3 to 4 [\#49](https://github.com/geertmeersman/eeveemobility/pull/49) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.11 to 0.1.13 [\#48](https://github.com/geertmeersman/eeveemobility/pull/48) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.9 to 0.1.11 [\#46](https://github.com/geertmeersman/eeveemobility/pull/46) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.8 to 0.1.9 [\#45](https://github.com/geertmeersman/eeveemobility/pull/45) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.2](https://github.com/geertmeersman/eeveemobility/tree/v0.10.2) (2023-12-19)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.1...v0.10.2)

**Merged pull requests:**

- fix: ignore connection errors [\#44](https://github.com/geertmeersman/eeveemobility/pull/44) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.6 to 0.1.8 [\#43](https://github.com/geertmeersman/eeveemobility/pull/43) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump github/codeql-action from 2 to 3 [\#42](https://github.com/geertmeersman/eeveemobility/pull/42) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/upload-artifact from 3 to 4 [\#41](https://github.com/geertmeersman/eeveemobility/pull/41) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump heinrichreimer/github-changelog-generator-action from 2.3 to 2.4 [\#39](https://github.com/geertmeersman/eeveemobility/pull/39) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/stale from 8 to 9 [\#38](https://github.com/geertmeersman/eeveemobility/pull/38) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/setup-python from 4.7.1 to 5.0.0 [\#37](https://github.com/geertmeersman/eeveemobility/pull/37) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump colorlog from 6.7.0 to 6.8.0 [\#36](https://github.com/geertmeersman/eeveemobility/pull/36) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.10.1](https://github.com/geertmeersman/eeveemobility/tree/v0.10.1) (2023-11-25)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.10.0...v0.10.1)

**Merged pull requests:**

- fix: config flow fix [\#35](https://github.com/geertmeersman/eeveemobility/pull/35) ([geertmeersman](https://github.com/geertmeersman))

## [v0.10.0](https://github.com/geertmeersman/eeveemobility/tree/v0.10.0) (2023-11-25)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.9.1...v0.10.0)

**Merged pull requests:**

- feat: Payout rate [\#34](https://github.com/geertmeersman/eeveemobility/pull/34) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump actions/upload-artifact from 2 to 3 [\#33](https://github.com/geertmeersman/eeveemobility/pull/33) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump actions/github-script from 6 to 7 [\#32](https://github.com/geertmeersman/eeveemobility/pull/32) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.1.5 to 0.1.6 [\#31](https://github.com/geertmeersman/eeveemobility/pull/31) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.9.1](https://github.com/geertmeersman/eeveemobility/tree/v0.9.1) (2023-11-18)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.9.0...v0.9.1)

**Merged pull requests:**

- fix: bump config flow version to 2 [\#30](https://github.com/geertmeersman/eeveemobility/pull/30) ([geertmeersman](https://github.com/geertmeersman))

## [v0.9.0](https://github.com/geertmeersman/eeveemobility/tree/v0.9.0) (2023-11-18)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.8.3...v0.9.0)

**Merged pull requests:**

- feat: configurable update interval [\#29](https://github.com/geertmeersman/eeveemobility/pull/29) ([geertmeersman](https://github.com/geertmeersman))

## [v0.8.3](https://github.com/geertmeersman/eeveemobility/tree/v0.8.3) (2023-11-17)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.8.2...v0.8.3)

**Merged pull requests:**

- fix: move zip file [\#28](https://github.com/geertmeersman/eeveemobility/pull/28) ([geertmeersman](https://github.com/geertmeersman))
- fix: update last event data when total didn't change [\#27](https://github.com/geertmeersman/eeveemobility/pull/27) ([geertmeersman](https://github.com/geertmeersman))

## [v0.8.2](https://github.com/geertmeersman/eeveemobility/tree/v0.8.2) (2023-11-17)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.8.1...v0.8.2)

**Merged pull requests:**

- feat: added battery % delta to state sensor attributes [\#26](https://github.com/geertmeersman/eeveemobility/pull/26) ([geertmeersman](https://github.com/geertmeersman))
- fix: Release workflow - remove path from zip [\#25](https://github.com/geertmeersman/eeveemobility/pull/25) ([geertmeersman](https://github.com/geertmeersman))

## [v0.8.1](https://github.com/geertmeersman/eeveemobility/tree/v0.8.1) (2023-11-13)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.8.0...v0.8.1)

**Merged pull requests:**

- fix: gh release workflow for zip fix [\#24](https://github.com/geertmeersman/eeveemobility/pull/24) ([geertmeersman](https://github.com/geertmeersman))
- fix: fetch tags [\#23](https://github.com/geertmeersman/eeveemobility/pull/23) ([geertmeersman](https://github.com/geertmeersman))
- fix: Add zip file to release artifacts [\#22](https://github.com/geertmeersman/eeveemobility/pull/22) ([geertmeersman](https://github.com/geertmeersman))
- fix: Add zip file to release artifacts [\#21](https://github.com/geertmeersman/eeveemobility/pull/21) ([geertmeersman](https://github.com/geertmeersman))

## [v0.8.0](https://github.com/geertmeersman/eeveemobility/tree/v0.8.0) (2023-11-13)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.7.1...v0.8.0)

**Merged pull requests:**

- feat: Add duration attributes to state sensor [\#20](https://github.com/geertmeersman/eeveemobility/pull/20) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.4 to 0.1.5 [\#19](https://github.com/geertmeersman/eeveemobility/pull/19) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.7.1](https://github.com/geertmeersman/eeveemobility/tree/v0.7.1) (2023-11-09)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.7.0...v0.7.1)

**Closed issues:**

- Config-flow kon niet geladen worden: {"message":"Invalid handler specified"} after loading eeveemobility [\#17](https://github.com/geertmeersman/eeveemobility/issues/17)

**Merged pull requests:**

- feat: Store support for multiple Eevee accounts [\#18](https://github.com/geertmeersman/eeveemobility/pull/18) ([geertmeersman](https://github.com/geertmeersman))

## [v0.7.0](https://github.com/geertmeersman/eeveemobility/tree/v0.7.0) (2023-11-08)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.6.1...v0.7.0)

**Merged pull requests:**

- feat: add store for coordinator data and remove objects with null values [\#16](https://github.com/geertmeersman/eeveemobility/pull/16) ([geertmeersman](https://github.com/geertmeersman))

## [v0.6.1](https://github.com/geertmeersman/eeveemobility/tree/v0.6.1) (2023-11-07)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.6.0...v0.6.1)

**Merged pull requests:**

- fix: events fetching limit increase [\#15](https://github.com/geertmeersman/eeveemobility/pull/15) ([geertmeersman](https://github.com/geertmeersman))

## [v0.6.0](https://github.com/geertmeersman/eeveemobility/tree/v0.6.0) (2023-11-07)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.5.1...v0.6.0)

**Merged pull requests:**

- feat: Last charging session and trip info [\#14](https://github.com/geertmeersman/eeveemobility/pull/14) ([geertmeersman](https://github.com/geertmeersman))

## [v0.5.1](https://github.com/geertmeersman/eeveemobility/tree/v0.5.1) (2023-11-07)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.5.0...v0.5.1)

**Merged pull requests:**

- fix: Device tracker coordinator update [\#13](https://github.com/geertmeersman/eeveemobility/pull/13) ([geertmeersman](https://github.com/geertmeersman))

## [v0.5.0](https://github.com/geertmeersman/eeveemobility/tree/v0.5.0) (2023-11-06)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.4.3...v0.5.0)

**Merged pull requests:**

- feat: GPS device tracker from last event having a location [\#12](https://github.com/geertmeersman/eeveemobility/pull/12) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.3](https://github.com/geertmeersman/eeveemobility/tree/v0.4.3) (2023-11-06)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.4.2...v0.4.3)

**Merged pull requests:**

- fix: state sensor & sensor values improved [\#11](https://github.com/geertmeersman/eeveemobility/pull/11) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): bump ruff from 0.1.3 to 0.1.4 [\#10](https://github.com/geertmeersman/eeveemobility/pull/10) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.4.2](https://github.com/geertmeersman/eeveemobility/tree/v0.4.2) (2023-11-05)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.4.1...v0.4.2)

**Merged pull requests:**

- fix: is charging [\#9](https://github.com/geertmeersman/eeveemobility/pull/9) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.1](https://github.com/geertmeersman/eeveemobility/tree/v0.4.1) (2023-11-05)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.4.0...v0.4.1)

**Merged pull requests:**

- fix: update interval shortened, last synced & force refresh of events [\#8](https://github.com/geertmeersman/eeveemobility/pull/8) ([geertmeersman](https://github.com/geertmeersman))

## [v0.4.0](https://github.com/geertmeersman/eeveemobility/tree/v0.4.0) (2023-11-03)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.3.0...v0.4.0)

**Merged pull requests:**

- feat: Restore sensor value when coordinator is empty [\#7](https://github.com/geertmeersman/eeveemobility/pull/7) ([geertmeersman](https://github.com/geertmeersman))

## [v0.3.0](https://github.com/geertmeersman/eeveemobility/tree/v0.3.0) (2023-11-03)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.2.1...v0.3.0)

**Merged pull requests:**

- feat: Extra car sensors [\#6](https://github.com/geertmeersman/eeveemobility/pull/6) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.1](https://github.com/geertmeersman/eeveemobility/tree/v0.2.1) (2023-10-31)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.2.0...v0.2.1)

**Merged pull requests:**

- fix: NL translation fix [\#5](https://github.com/geertmeersman/eeveemobility/pull/5) ([geertmeersman](https://github.com/geertmeersman))

## [v0.2.0](https://github.com/geertmeersman/eeveemobility/tree/v0.2.0) (2023-10-30)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/v0.1.0...v0.2.0)

**Merged pull requests:**

- fix: fix for tuple [\#4](https://github.com/geertmeersman/eeveemobility/pull/4) ([geertmeersman](https://github.com/geertmeersman))
- build\(deps\): update pip requirement from \<23.3,\>=8.0.3 to \>=8.0.3,\<23.4 [\#3](https://github.com/geertmeersman/eeveemobility/pull/3) ([dependabot[bot]](https://github.com/apps/dependabot))
- build\(deps\): bump ruff from 0.0.292 to 0.1.3 [\#2](https://github.com/geertmeersman/eeveemobility/pull/2) ([dependabot[bot]](https://github.com/apps/dependabot))

## [v0.1.0](https://github.com/geertmeersman/eeveemobility/tree/v0.1.0) (2023-10-30)

[Full Changelog](https://github.com/geertmeersman/eeveemobility/compare/cf9e52de1a9f4edd513258e783045572eb09e372...v0.1.0)

**Merged pull requests:**

- Initial version [\#1](https://github.com/geertmeersman/eeveemobility/pull/1) ([geertmeersman](https://github.com/geertmeersman))



\* *This Changelog was automatically generated by [github_changelog_generator](https://github.com/github-changelog-generator/github-changelog-generator)*
