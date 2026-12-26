# Changelog
All notable changes to this project will be documented in this file. See [conventional commits](https://www.conventionalcommits.org/) for commit guidelines.

- - -
## [1.0.1](https://github.com/sravioli/harbor.wz/compare/aa7b6e004208d40d0bb00b56accb78ea322bd88c..1.0.1) - 2026-12-26
#### Bug Fixes
- (**capture**) trim a full scrollback fast and strip C1 controls - ([6f71f9e](https://github.com/sravioli/harbor.wz/commit/6f71f9e2f7d09b3074c8e5287eee06c5a2b15875)) - sravioli
- (**restore**) refuse to replay in cmd.exe what it cannot quote - ([63549a5](https://github.com/sravioli/harbor.wz/commit/63549a5e1ba56085af035d1de773469b3802b917)) - sravioli
#### Documentation
- (**api**) move the removal of next() and prev() to 2.0 - ([bf201f9](https://github.com/sravioli/harbor.wz/commit/bf201f90689725cb8bfba57740084bfc235d7188)) - sravioli
- (**readme**) rewrite in plain language - ([aa7b6e0](https://github.com/sravioli/harbor.wz/commit/aa7b6e004208d40d0bb00b56accb78ea322bd88c)) - sravioli
#### Style
- (**readme**) realign events table - ([44f57f8](https://github.com/sravioli/harbor.wz/commit/44f57f8aa58872f70e50d8b284b0c87ada98612d)) - sravioli

- - -

## [1.0.0](https://github.com/sravioli/harbor.wz/compare/4b04a9d75fb4209943fbb609522a0a8fbc1580e1..1.0.0) - 2026-12-14
#### Bug Fixes
- (**capture**) skip processes the store would reject - ([bd1a16a](https://github.com/sravioli/harbor.wz/commit/bd1a16ab79b55cbc315dc8a27cbc1f593087db0e)) - sravioli
- (**history**) reload the store before recording - ([49d67f6](https://github.com/sravioli/harbor.wz/commit/49d67f686d616197c5691169e32768c0390c7e22)) - sravioli
- (**naming**) encode Windows device names - ([15c215b](https://github.com/sravioli/harbor.wz/commit/15c215b15cfb73375ad7da78ecffc4db5b66dfe6)) - sravioli
- (**store**) delete a session by the file list returned - ([901530a](https://github.com/sravioli/harbor.wz/commit/901530a256a82c1563db8c60f6bdd705b4947038)) - sravioli
- (**workspace**) never give a new or renamed workspace a saved session's name - ([de3f9d0](https://github.com/sravioli/harbor.wz/commit/de3f9d0abe526b2e2057c84b8c21443b6810323f)) - sravioli
#### Documentation
- (**readme**) stop listing a fixed harbor.VERSION value - ([bf28899](https://github.com/sravioli/harbor.wz/commit/bf288997a7cc0692fc9f9e9ccef134b7f2f0dff9)) - sravioli
#### Tests
- (**config**) keep the rest of a list when one item is invalid - ([b36cf23](https://github.com/sravioli/harbor.wz/commit/b36cf230e6bbd88dda44710610499e98439ee686)) - sravioli
- (**restore**) replay argv for fish with fish quoting - ([5bf37eb](https://github.com/sravioli/harbor.wz/commit/5bf37eb59249ec006c842c5d636151aaeeac846a)) - sravioli
#### Continuous Integration
- pin release actions to commit SHAs - ([e20518c](https://github.com/sravioli/harbor.wz/commit/e20518c8e16e3e3b034d46aee32038f03fef8d6b)) - sravioli
- install selene from its release binary - ([4b04a9d](https://github.com/sravioli/harbor.wz/commit/4b04a9d75fb4209943fbb609522a0a8fbc1580e1)) - sravioli

- - -

## [0.3.1](https://github.com/sravioli/harbor.wz/compare/a9886d4e22c63bf7aa1f814fdc193c1d1b6ec8ea..0.3.1) - 2026-11-22
#### Refactoring
- load log and ribbon from warp - ([a9886d4](https://github.com/sravioli/harbor.wz/commit/a9886d4e22c63bf7aa1f814fdc193c1d1b6ec8ea)) - sravioli

- - -

## [0.3.0](https://github.com/sravioli/harbor.wz/compare/d8725d717e41d09c72107766d8c48f64c452ec62..0.3.0) - 2026-11-17
#### Features
- (**api**) name the alphabetical cycle actions and document the API - ([c582f92](https://github.com/sravioli/harbor.wz/commit/c582f927b1f28dc846cbc7234ea60ee3cbc73dc5)) - sravioli
#### Bug Fixes
- (**config**) drop only the invalid options - ([8df8e48](https://github.com/sravioli/harbor.wz/commit/8df8e487143a78b78167adf0ec1ff292b16fdaeb)) - sravioli
- (**projects**) scan dot-folders in the fallback walk, like fd --hidden - ([b279aa9](https://github.com/sravioli/harbor.wz/commit/b279aa9921e7f54a11c4215c1702ddc3d8248ecf)) - sravioli
- (**store**) refuse names that differ only in case on macOS and Windows - ([1a85d17](https://github.com/sravioli/harbor.wz/commit/1a85d17330af4969f4cae88944271f3fbe74bcd4)) - sravioli
- stop repo lookup at drive roots, refresh renamed sessions - ([733beee](https://github.com/sravioli/harbor.wz/commit/733beee6668c0884e312e85c01503926c63e3ff8)) - sravioli
- never pass the initial-value function to a prompt - ([0dab586](https://github.com/sravioli/harbor.wz/commit/0dab58669cb67baf74222c5a32e8c7a944e80cef)) - sravioli
#### Documentation
- add a showcase of the pickers with the scripts that take the screenshots - ([f30bad4](https://github.com/sravioli/harbor.wz/commit/f30bad44114e30987d046bb85748571f0cd5c01f)) - sravioli
- add minit.lua for reproducing bugs - ([a7cc183](https://github.com/sravioli/harbor.wz/commit/a7cc183d99ff91065f5a6885fed216428991b990)) - sravioli
#### Tests
- do not depend on zoxide being installed - ([b1a4cfe](https://github.com/sravioli/harbor.wz/commit/b1a4cfe8414ac0bdc3567206c38d98027c94f78d)) - sravioli
- cover workspace, source, picker, store, layout, capture and restore paths - ([a7fb928](https://github.com/sravioli/harbor.wz/commit/a7fb928d2a564aba9364e4d0eabf6bb3cb7a1514)) - sravioli
#### Continuous Integration
- pass the release tag to the shell through env - ([10c2c0d](https://github.com/sravioli/harbor.wz/commit/10c2c0d95d2e943c73e8bc5567e5266d2ed235a1)) - sravioli
- release from the pushed tag - ([27c2a54](https://github.com/sravioli/harbor.wz/commit/27c2a54ce79c8bb980da8ffec4779cdb641e1d8d)) - sravioli
- count only the plugin's own files in coverage - ([94ec58a](https://github.com/sravioli/harbor.wz/commit/94ec58a17cba5fe3f964f636ce9d3632225d324d)) - sravioli
- fix lint and formatting of the screenshot scripts - ([2cb4c6f](https://github.com/sravioli/harbor.wz/commit/2cb4c6f3ac3c1a672e40f3bd59bbfa86f9afb3d1)) - sravioli
- adapt workflows to cocogitto-action v4 - ([264b0a8](https://github.com/sravioli/harbor.wz/commit/264b0a800f98d4839c469df5448de98dac2e44b3)) - sravioli
- bump cocogitto/cocogitto-action - ([d8725d7](https://github.com/sravioli/harbor.wz/commit/d8725d717e41d09c72107766d8c48f64c452ec62)) - dependabot[bot]
#### Refactoring
- (**util**) use warp.filesystem.state_dir for the data directory - ([343f387](https://github.com/sravioli/harbor.wz/commit/343f38753e859f16f82cf47883a005ee6420ba8f)) - sravioli
- take picker and confirm glyphs from sigil - ([fcf99e0](https://github.com/sravioli/harbor.wz/commit/fcf99e08628d75024083c7f4e31b4846e2045293)) - sravioli

- - -

## [0.2.0](https://github.com/sravioli/harbor.wz/compare/0226a33db3c93e2854f2135d7589a4dd5af88301..0.2.0) - 2026-11-16
#### Features
- (**mosaic**) add the harbor session module - ([fd868d7](https://github.com/sravioli/harbor.wz/commit/fd868d7fae87fa55cf8910ef571a78b8cac33d01)) - sravioli
#### Documentation
- (**contributing**) document the signed-commit requirement - ([7f34d63](https://github.com/sravioli/harbor.wz/commit/7f34d63f3529214502478ed144435aa0b0f54621)) - sravioli
#### Continuous Integration
- build the API reference from a majority of three LuaLS runs - ([b743f35](https://github.com/sravioli/harbor.wz/commit/b743f35e0d0e53001e9b5ba61a62f7f11990e815)) - sravioli
- update the actions to the versions Dependabot proposed - ([88c2025](https://github.com/sravioli/harbor.wz/commit/88c2025f5e9ab616cd0888751334f4505f32eda1)) - sravioli
- pin StyLua to 2.6.0 - ([23fcd82](https://github.com/sravioli/harbor.wz/commit/23fcd82dd19dd570c686e8d11044915e0d0c6d88)) - sravioli
- fix the flaky API check and the EditorConfig rate limit - ([5d3ff0a](https://github.com/sravioli/harbor.wz/commit/5d3ff0a4a15f5f21cf9d43fa3f8c98d344648756)) - sravioli

- - -

## [0.1.0](https://github.com/sravioli/harbor.wz/compare/2b3c21bd0688e77180ebb5abc1154fcd9bb2f1e3..0.1.0) - 2026-11-16
#### Features
- (**api**) add has_session lookup - ([93e7e6b](https://github.com/sravioli/harbor.wz/commit/93e7e6b51dba28f2937d6e364d20b43f833f2530)) - sravioli
- (**core**) add config state and history - ([e233aaa](https://github.com/sravioli/harbor.wz/commit/e233aaa9e527358182ae38e1f518e926f2392ac6)) - sravioli
- (**events**) add switching and picker lifecycle events - ([56eeac4](https://github.com/sravioli/harbor.wz/commit/56eeac4f7e5c3b14a81521d3e49ad511c3fcd022)) - sravioli
- (**harbor**) place picker hints in status - ([0c0ea4c](https://github.com/sravioli/harbor.wz/commit/0c0ea4cd0b9c0b44f254ed721a61ebc50aa0b73c)) - sravioli
- (**layout**) add workspace layout rules - ([8fcc8d2](https://github.com/sravioli/harbor.wz/commit/8fcc8d2a1f66d5e2aa67757b40e9e64cca8462a2)) - sravioli
- (**picker**) show window, tab and pane counts for live workspaces - ([a78c798](https://github.com/sravioli/harbor.wz/commit/a78c7986ac776b60eca8bf75b12e0b146ae3d66b)) - sravioli
- (**picker**) clearer delete confirm and notice - ([0f6aabc](https://github.com/sravioli/harbor.wz/commit/0f6aabc4d0d7c283d9e32cc65646a47d9acf1839)) - sravioli
- (**picker**) expose workspace actions and API - ([b08de71](https://github.com/sravioli/harbor.wz/commit/b08de71c5e57eee1f76f05427b11246143c3d73d)) - sravioli
- (**session**) warn on restore when a pane's git branch changed - ([aaffccf](https://github.com/sravioli/harbor.wz/commit/aaffccf7042d3e5d76afd91875704186e36d603a)) - sravioli
- (**session**) save and load tab and window snapshots - ([a492e34](https://github.com/sravioli/harbor.wz/commit/a492e3405d0696b1975f776970655d4e8b72efcd)) - sravioli
- (**session**) add persistence and autosave - ([ea838a2](https://github.com/sravioli/harbor.wz/commit/ea838a215c9006a0fd4f52fc39d99aecef41485e)) - sravioli
- (**sources**) add workspace discovery - ([1b0bfe7](https://github.com/sravioli/harbor.wz/commit/1b0bfe7dc1c07e3888bd0c25da0357b1f331f0cc)) - sravioli
- (**workspace**) fork the active workspace - ([1741912](https://github.com/sravioli/harbor.wz/commit/17419127238869ce251ca480fa85c7bcd91bd8df)) - sravioli
- (**workspace**) cycle through workspaces alphabetically - ([81a0b39](https://github.com/sravioli/harbor.wz/commit/81a0b39da4b24788fe3391253ce5886774eb61ca)) - sravioli
- harden close, quit, restore and save age - ([ab9d686](https://github.com/sravioli/harbor.wz/commit/ab9d6865b0546fdc460ad366fcf5ae71994e07ec)) - sravioli
#### Bug Fixes
- (**auto**) guard autosave generations - ([c413713](https://github.com/sravioli/harbor.wz/commit/c413713cfd6e096732db21c2b74418a0f0015c2c)) - sravioli
- (**capture**) refuse incomplete captures - ([8f9b3fb](https://github.com/sravioli/harbor.wz/commit/8f9b3fb830c9763293ec99c46a67cbbc4a96ccce)) - sravioli
- (**ci**) clone sibling plugins for specs - ([6387f96](https://github.com/sravioli/harbor.wz/commit/6387f963da1f475a55d0ce93821fef0124ab9f3f)) - sravioli
- (**history**) copy GLOBAL lists before ipairs - ([546128b](https://github.com/sravioli/harbor.wz/commit/546128bea4a722197f648834f0fd29effbb30228)) - sravioli
- (**restore**) report partial restores - ([edaace5](https://github.com/sravioli/harbor.wz/commit/edaace502e1b55a7a4efde522cc47ad1befeb428)) - sravioli
- (**session**) harden session files and skip git outside repos - ([73578ca](https://github.com/sravioli/harbor.wz/commit/73578cad429c4b3718d646f04df568cd5c9cfb27)) - sravioli
- (**session**) keep snapshot loads from protecting the live workspace - ([b91101c](https://github.com/sravioli/harbor.wz/commit/b91101ceb69cab4e84bbbe06185dd05710f96505)) - sravioli
- (**store**) restore .json and truncated names - ([8b77db4](https://github.com/sravioli/harbor.wz/commit/8b77db4241161266ba3d7580ed94139c751a52c0)) - sravioli
- (**store**) validate session trees and backups - ([7ce3c5e](https://github.com/sravioli/harbor.wz/commit/7ce3c5e768bc9f69c49fe76b4d70049fc684e093)) - sravioli
- (**workspace**) harden close and rename - ([501857d](https://github.com/sravioli/harbor.wz/commit/501857d915e366646a4c81ab1c9a72d94fe9b508)) - sravioli
#### Performance Improvements
- (**bootstrap**) keep plugin list across reloads - ([6aad653](https://github.com/sravioli/harbor.wz/commit/6aad6530b4d9aee3c6222e01d2c08a3c1fc4c6f6)) - sravioli
#### Documentation
- (**readme**) document session file hardening and fix stale dev notes - ([20483dc](https://github.com/sravioli/harbor.wz/commit/20483dc09e8fb56b5b798bd33943c9dfe959fdca)) - sravioli
- (**readme**) note snapshots must be in a custom sources.order - ([7d5ea11](https://github.com/sravioli/harbor.wz/commit/7d5ea11798a589ea95045b26a54a8f985418e8af)) - sravioli
- (**readme**) add coverage badge - ([0f584cd](https://github.com/sravioli/harbor.wz/commit/0f584cd56e193f15b77217968f5190939f33e1c6)) - sravioli
- (**readme**) document remote install and add CI badges - ([421a892](https://github.com/sravioli/harbor.wz/commit/421a892277782b48b1f4a7e89594bfa60c6ee640)) - sravioli
- (**readme**) unify badge style and add release badge - ([f9e1aff](https://github.com/sravioli/harbor.wz/commit/f9e1aff96baf1f55e533eddd8193b446f868b6d3)) - sravioli
- (**readme**) align checks section - ([7eede49](https://github.com/sravioli/harbor.wz/commit/7eede498ad27bf7c5a2c4d71193fba142c767c82)) - sravioli
- (**readme**) update plugin READMEs - ([5a72240](https://github.com/sravioli/harbor.wz/commit/5a72240d75c3ae93d8b9265b7a9a3bcd0e282c54)) - sravioli
- document working-tree local checkout setup - ([6f85363](https://github.com/sravioli/harbor.wz/commit/6f853634c0778b4606125dea0d6c42e460057494)) - sravioli
- document close, quit and rollback changes - ([cd8490f](https://github.com/sravioli/harbor.wz/commit/cd8490fe7b65587d061ec0562087c7acc0293346)) - sravioli
- document session recovery limits - ([51707d0](https://github.com/sravioli/harbor.wz/commit/51707d04a64372a2854829c26e670c16a9ecc3f5)) - sravioli
- document Harbor usage and licensing - ([2c46042](https://github.com/sravioli/harbor.wz/commit/2c460429784b8af1eec6b62a72ad0304d05c3e97)) - sravioli
#### Tests
- (**history**) cover empty list stored as object - ([f69a652](https://github.com/sravioli/harbor.wz/commit/f69a6522459afeb42ad76b9a1d7a7690d3a0fadf)) - sravioli
- (**mocks**) truncate by codepoint - ([6773bff](https://github.com/sravioli/harbor.wz/commit/6773bff707552473aa6aa52daf58cad9d514ddcc)) - sravioli
- (**picker**) cover delete confirm and notice - ([06ab399](https://github.com/sravioli/harbor.wz/commit/06ab3995513166cb63b8f0629a0f14cb549a3d13)) - sravioli
- (**store**) cover .json and truncated names - ([ea96f03](https://github.com/sravioli/harbor.wz/commit/ea96f0303790c8017f51c59960f44990a60c42eb)) - sravioli
- cover close, quit, rollback and save age - ([9640a46](https://github.com/sravioli/harbor.wz/commit/9640a4691ace7f0e99efba025a93da549124d2ee)) - sravioli
- add session round-trip coverage - ([4c3d067](https://github.com/sravioli/harbor.wz/commit/4c3d067b6e1a207ee5c934d208db81f23eaebc3c)) - sravioli
#### Build system
- add plugin tooling and test harness - ([2b3c21b](https://github.com/sravioli/harbor.wz/commit/2b3c21bd0688e77180ebb5abc1154fcd9bb2f1e3)) - sravioli
#### Refactoring
- (**session**) extract window and tab helpers from capture and restore - ([82a2a39](https://github.com/sravioli/harbor.wz/commit/82a2a3908ecea7dd96d977552f9f7040254ed007)) - sravioli

- - -

