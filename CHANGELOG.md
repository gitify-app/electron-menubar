# Changelog

All notable changes to this project will be documented in this file. Releases are managed by [release-please](https://github.com/googleapis/release-please) from [Conventional Commits](https://www.conventionalcommits.org/).

## [11.1.5](https://github.com/gitify-app/electron-menubar/compare/v11.1.4...v11.1.5) (2027-01-02)


### 📦 Dependency Updates (Core)

* **deps-core:** update electron to v45.8.3 ([#377](https://github.com/gitify-app/electron-menubar/issues/377)) ([060272d](https://github.com/gitify-app/electron-menubar/commit/060272dcd3c4139eb3aac5b8e20e96acce4874bb))

## [11.1.4](https://github.com/gitify-app/electron-menubar/compare/v11.1.3...v11.1.4) (2026-12-13)


### 🐛 Bug Fixes

* **visual:** install libjson-glib for Cinnamon ([#361](https://github.com/gitify-app/electron-menubar/issues/361)) ([7c9d7e8](https://github.com/gitify-app/electron-menubar/commit/7c9d7e8e49b51dde4b1508785449a1bc0d55ad6c))


### 📦 Dependency Updates (Core)

* **deps-core:** update electron to v45.4.1 ([#344](https://github.com/gitify-app/electron-menubar/issues/344)) ([b492108](https://github.com/gitify-app/electron-menubar/commit/b492108d2fcff174fcf507d76ffdac37542e2dae))
* **deps-core:** update electron to v45.5.0 ([#355](https://github.com/gitify-app/electron-menubar/issues/355)) ([653b41a](https://github.com/gitify-app/electron-menubar/commit/653b41a94b3b781cf0b913f55e4fea42f5a6dcf0))
* **deps-core:** update electron to v45.7.0 ([#364](https://github.com/gitify-app/electron-menubar/issues/364)) ([e0bb852](https://github.com/gitify-app/electron-menubar/commit/e0bb8529ae08865c3014a55f49465bbc38153928))

## [11.1.3](https://github.com/gitify-app/electron-menubar/compare/v11.1.2...v11.1.3) (2026-11-09)


### 🐛 Bug Fixes

* keep the popup closed when a Linux tray click follows its blur hide ([#308](https://github.com/gitify-app/electron-menubar/issues/308)) ([86f0a8a](https://github.com/gitify-app/electron-menubar/commit/86f0a8a6cf32f2d61c68993b608700773e6140b6))
* stop the resize loop that grows the window under fractional X11 scaling ([#316](https://github.com/gitify-app/electron-menubar/issues/316)) ([bab4570](https://github.com/gitify-app/electron-menubar/commit/bab45704526bae80a1ee61c87a4adf3415ab5741))
* **visual:** seed xfce4-panel layout to avoid an empty panel ([#295](https://github.com/gitify-app/electron-menubar/issues/295)) ([c61613d](https://github.com/gitify-app/electron-menubar/commit/c61613d0675fede64260c673570fa728edbd990b))
* wait for window bounds before visual capture ([#324](https://github.com/gitify-app/electron-menubar/issues/324)) ([3e78c3b](https://github.com/gitify-app/electron-menubar/commit/3e78c3b6ecc9019b2f8953cb12b0ec905e144ad7))


### 📚 Documentation

* add macOS and Ubuntu platform aliases ([#329](https://github.com/gitify-app/electron-menubar/issues/329)) ([3b6cd81](https://github.com/gitify-app/electron-menubar/commit/3b6cd812d256cacc55867f6431fa75f7dedc3e2c))
* automate supported platforms site updates ([#330](https://github.com/gitify-app/electron-menubar/issues/330)) ([5969e08](https://github.com/gitify-app/electron-menubar/commit/5969e0845c8f92428fb36ef100e7113bf65d1f43))
* refresh tested platforms table ([#327](https://github.com/gitify-app/electron-menubar/issues/327)) ([cca10f2](https://github.com/gitify-app/electron-menubar/commit/cca10f2750ca644de1143e6a34e5b9bb2ad4c2fb))
* refresh visual tray rendering table ([#291](https://github.com/gitify-app/electron-menubar/issues/291)) ([163866e](https://github.com/gitify-app/electron-menubar/commit/163866eeffa4e8905f7071e71bd279178bb09b30))
* refresh visual tray rendering table ([#296](https://github.com/gitify-app/electron-menubar/issues/296)) ([2444ee0](https://github.com/gitify-app/electron-menubar/commit/2444ee0291b71489fca21e60eee7f98417e3dca3))
* refresh visual tray rendering table ([#299](https://github.com/gitify-app/electron-menubar/issues/299)) ([dac280d](https://github.com/gitify-app/electron-menubar/commit/dac280dc0f10c2c19a102f66450681b14db06d3d))
* refresh visual tray rendering table ([#326](https://github.com/gitify-app/electron-menubar/issues/326)) ([16b9822](https://github.com/gitify-app/electron-menubar/commit/16b982283ab422716e176f35ed05c6d23c719870))
* refresh visual tray rendering table ([#328](https://github.com/gitify-app/electron-menubar/issues/328)) ([8bfa094](https://github.com/gitify-app/electron-menubar/commit/8bfa0948b1220745790fa885318060600b5c4715))


### 🤖 Continuous Integration

* drop retired macOS 14 hosted runners ([#323](https://github.com/gitify-app/electron-menubar/issues/323)) ([6851ec6](https://github.com/gitify-app/electron-menubar/commit/6851ec6b698b54304e99ce92d669ad21499416ba))
* enforce hash-pinned GitHub Actions ([#303](https://github.com/gitify-app/electron-menubar/issues/303)) ([f25b68f](https://github.com/gitify-app/electron-menubar/commit/f25b68f5a69eb12e56dedfba8f02d8c952a6b8de))
* test on the macOS 27 preview runner and drop the stale macOS 14 screenshot ([#325](https://github.com/gitify-app/electron-menubar/issues/325)) ([da46989](https://github.com/gitify-app/electron-menubar/commit/da46989552b2557d115eb104faa3c0504c941589))

## [11.1.2](https://github.com/gitify-app/electron-menubar/compare/v11.1.1...v11.1.2) (2026-10-24)


### 🐛 Bug Fixes

* lint docs ([#248](https://github.com/gitify-app/electron-menubar/issues/248)) ([b2a7869](https://github.com/gitify-app/electron-menubar/commit/b2a7869ac60dffab77f9ecd01aaa20dee98bd1d1))
* **visual:** run GNOME tray test on headless Wayland ([#239](https://github.com/gitify-app/electron-menubar/issues/239)) ([5b7ca2c](https://github.com/gitify-app/electron-menubar/commit/5b7ca2c4fed3b9974a93a438955f8c47856a3d99))


### 📚 Documentation

* add Mintlify documentation badge to README ([#250](https://github.com/gitify-app/electron-menubar/issues/250)) ([cbfde7f](https://github.com/gitify-app/electron-menubar/commit/cbfde7f357f7caf669d8f19916fcd1c1556aa4e4))
* keep the title plain and emoji every section heading ([#261](https://github.com/gitify-app/electron-menubar/issues/261)) ([92b7ef7](https://github.com/gitify-app/electron-menubar/commit/92b7ef7a17bca1fdf4a1405ad7230e0f54533ef6))
* move Mintlify content into a docs/ directory ([#249](https://github.com/gitify-app/electron-menubar/issues/249)) ([3632766](https://github.com/gitify-app/electron-menubar/commit/36327663729eae2ad43997e7286a12ef82724465))
* refresh visual tray rendering table ([#286](https://github.com/gitify-app/electron-menubar/issues/286)) ([645bccf](https://github.com/gitify-app/electron-menubar/commit/645bccf9a3ebb8a0f7442eab2ba01ab5b5b9584c))
* Revise description of menubar application ([6b62418](https://github.com/gitify-app/electron-menubar/commit/6b62418114f673a7782a243a028d5d094986c63a))


### 🤖 Continuous Integration

* **renovate:** use the shared Renovate config validator ([#244](https://github.com/gitify-app/electron-menubar/issues/244)) ([2b5850d](https://github.com/gitify-app/electron-menubar/commit/2b5850ddb75ef3ea36dd2859b12e0ed85b902772))

## [11.1.1](https://github.com/gitify-app/electron-menubar/compare/v11.1.0...v11.1.1) (2026-10-07)


### 🐛 Bug Fixes

* **cd:** drop TODO marker from Hyprland investigation summary ([54a4add](https://github.com/gitify-app/electron-menubar/commit/54a4add1610b2d61bae95f754c276d947bf5674f))
* **cleanOptions:** use nullish coalescing assignment for defaults ([b83a9bc](https://github.com/gitify-app/electron-menubar/commit/b83a9bca4868433c5064e904b53ef672861698f3))
* de-flake e2e DevTools poll and remove new-code duplication ([#238](https://github.com/gitify-app/electron-menubar/issues/238)) ([c34ea83](https://github.com/gitify-app/electron-menubar/commit/c34ea8395b4bcab0c42d84539c5848c0cb1edcc8))
* **e2e:** document intentional platform-conditional skips ([6360684](https://github.com/gitify-app/electron-menubar/commit/63606848d582836e342ebe5df60fe6c314674ee2))
* **e2e:** simplify testMatch regex to avoid backtracking ([c2a09ee](https://github.com/gitify-app/electron-menubar/commit/c2a09ee8507577c9ec14989c8281a48bff57aed2))
* **html:** add lang attribute to all HTML entry points ([6943a55](https://github.com/gitify-app/electron-menubar/commit/6943a554cc8613d44a3712a7754a5f5083b62b97))
* **menubar:** document deprecated showOnRightClick usage ([7bd48b9](https://github.com/gitify-app/electron-menubar/commit/7bd48b9b34c0043738fb34995c63a8cc7fa3fd9e))
* **menubar:** mark constructor-only fields as readonly ([4a5d6ab](https://github.com/gitify-app/electron-menubar/commit/4a5d6ab8b435882b1e6d267d00445ed728b26605))
* **sonar:** constrain update-platforms CLI paths to the repo (tssecurity:S8707) ([#206](https://github.com/gitify-app/electron-menubar/issues/206)) ([4e1ce13](https://github.com/gitify-app/electron-menubar/commit/4e1ce1309163bf91a4ec4dd2614d3d540d4098ee))
* **sonar:** declare document type in example apps (Web:DoctypePresenceCheck) ([#201](https://github.com/gitify-app/electron-menubar/issues/201)) ([5b190cb](https://github.com/gitify-app/electron-menubar/commit/5b190cb29f1df7e116caa2c64a4c0833dd520540))
* **sonar:** drop argv-derived paths from update-platforms (tssecurity:S8707) ([#233](https://github.com/gitify-app/electron-menubar/issues/233)) ([f7c20d9](https://github.com/gitify-app/electron-menubar/commit/f7c20d9e0a77cec83ff59759402d05dd95f6303b))
* **sonar:** invoke capture tools by absolute path (typescript:S4036) ([#225](https://github.com/gitify-app/electron-menubar/issues/225)) ([8d6a17a](https://github.com/gitify-app/electron-menubar/commit/8d6a17adc86dba19ff3b814d8fa577779ce9e8cc))
* **sonar:** resolve floating promise in icon animation example (javascript:S9383) ([#204](https://github.com/gitify-app/electron-menubar/issues/204)) ([e353a2a](https://github.com/gitify-app/electron-menubar/commit/e353a2a3a06f9c8484345889e3940f01d9ef3294))
* **sonar:** set html lang attribute on examples and fixtures (Web:S5254) ([#202](https://github.com/gitify-app/electron-menubar/issues/202)) ([6943a55](https://github.com/gitify-app/electron-menubar/commit/6943a554cc8613d44a3712a7754a5f5083b62b97))
* **test:** assert mock call length with toHaveLength ([e13432c](https://github.com/gitify-app/electron-menubar/commit/e13432cc1f73ee3f6b29ccd9b0cca0dec584b248))
* **visual:** invoke capture/prepare binaries by absolute path ([8d6a17a](https://github.com/gitify-app/electron-menubar/commit/8d6a17adc86dba19ff3b814d8fa577779ce9e8cc))
* **visual:** use RegExp.exec instead of String.match ([7bb9eea](https://github.com/gitify-app/electron-menubar/commit/7bb9eeac86b1828f3daf19571adcac9fd4dcaf9c))


### 🧼 Code Refactoring

* **sonar:** anchor testMatch regex to the e2e suffix (typescript:S8786) ([#221](https://github.com/gitify-app/electron-menubar/issues/221)) ([c2a09ee](https://github.com/gitify-app/electron-menubar/commit/c2a09ee8507577c9ec14989c8281a48bff57aed2))
* **sonar:** keep deprecated showOnRightClick support explicit (typescript:S1874) ([#211](https://github.com/gitify-app/electron-menubar/issues/211)) ([7bd48b9](https://github.com/gitify-app/electron-menubar/commit/7bd48b9b34c0043738fb34995c63a8cc7fa3fd9e))
* **sonar:** mark callback members as readonly (typescript:S2933) ([#237](https://github.com/gitify-app/electron-menubar/issues/237)) ([294ef9b](https://github.com/gitify-app/electron-menubar/commit/294ef9b8a64030b89f7e5704a84c8a9d1f8dbe9a))
* **sonar:** mark constructor-only fields readonly (typescript:S2933) ([#218](https://github.com/gitify-app/electron-menubar/issues/218)) ([4a5d6ab](https://github.com/gitify-app/electron-menubar/commit/4a5d6ab8b435882b1e6d267d00445ed728b26605))
* **sonar:** parse VISUAL bounds with precompiled RegExp (typescript:S6594) ([#223](https://github.com/gitify-app/electron-menubar/issues/223)) ([7bb9eea](https://github.com/gitify-app/electron-menubar/commit/7bb9eeac86b1828f3daf19571adcac9fd4dcaf9c))
* **sonar:** prefer nullish coalescing assignment for defaults (typescript:S6606) ([#220](https://github.com/gitify-app/electron-menubar/issues/220)) ([b83a9bc](https://github.com/gitify-app/electron-menubar/commit/b83a9bca4868433c5064e904b53ef672861698f3))
* **sonar:** reduce visual pixel check cognitive complexity (typescript:S3776) ([#226](https://github.com/gitify-app/electron-menubar/issues/226)) ([e24599f](https://github.com/gitify-app/electron-menubar/commit/e24599fb6f21f1c521c150fe9a4b33cc28a17403))
* **sonar:** replace sequential loop waits with pollUntil helper (typescript:S9382) ([#224](https://github.com/gitify-app/electron-menubar/issues/224)) ([2fb2b8a](https://github.com/gitify-app/electron-menubar/commit/2fb2b8a14db4e843511dde3c8252328bfb37e1f6))


### 📚 Documentation

* **readme:** add SonarQube quality gate badge ([2df6f0b](https://github.com/gitify-app/electron-menubar/commit/2df6f0b4982352ac5b9440c58f6216f537ac43c6))
* **readme:** replace flaky bundlephobia badges with a bundlejs badge ([#219](https://github.com/gitify-app/electron-menubar/issues/219)) ([f5d7d76](https://github.com/gitify-app/electron-menubar/commit/f5d7d761a34c65304e7853bba69e264350df0d90))
* refresh tested platforms table ([#236](https://github.com/gitify-app/electron-menubar/issues/236)) ([7f9a782](https://github.com/gitify-app/electron-menubar/commit/7f9a7824a589beef305a45538b1f6e75c09a000f))
* remove broken librariesio badge ([ceff01c](https://github.com/gitify-app/electron-menubar/commit/ceff01cb3b178832a9ee2688ea74f0acffe766b3))
* Update badge labels in README.md to lowercase ([0a7b957](https://github.com/gitify-app/electron-menubar/commit/0a7b95784d51f4048ebb4cdb7c7863bcaaa756c6))


### 🤖 Continuous Integration

* add `ubuntu-26.04` to e2e matrix ([#234](https://github.com/gitify-app/electron-menubar/issues/234)) ([cad45c6](https://github.com/gitify-app/electron-menubar/commit/cad45c6531759002346ca39d7b05197dbce0a416))
* add ubuntu 26 ([cad45c6](https://github.com/gitify-app/electron-menubar/commit/cad45c6531759002346ca39d7b05197dbce0a416))
* Update renovate.json configuration and descriptions ([#227](https://github.com/gitify-app/electron-menubar/issues/227)) ([81cd72e](https://github.com/gitify-app/electron-menubar/commit/81cd72e53956a2d190420bf0921dd03e60ca68fd))

## [11.1.0](https://github.com/gitify-app/electron-menubar/compare/v11.0.0...v11.1.0) (2026-09-30)


### 🚀 Features

* **macos:** rejoin every Space before showing the popup ([12a4ae5](https://github.com/gitify-app/electron-menubar/commit/12a4ae52ff717e6511d3bb810e6948153f63ebf1))

## [11.0.0](https://github.com/gitify-app/electron-menubar/compare/v10.3.0...v11.0.0) (2026-09-05)

### ⚠ BREAKING CHANGES

- Popups now dismiss on click-away by default, including always-on-top windows. Use `hideOnBlur: false` to keep a popup open and on top. Remove app-side Windows stacking and DevTools focus workarounds; menubar manages them on every platform. See the [10.x migration guide](https://github.com/gitify-app/electron-menubar/tree/v11.0.0#migrating-from-10x).

### 🧼 Code Refactoring

- manage popup focus across platforms ([#185](https://github.com/gitify-app/electron-menubar/issues/185)) ([7c5416a](https://github.com/gitify-app/electron-menubar/commit/7c5416ae9efbd4b090375a7894cbc28d4c85516b))

## [10.3.0](https://github.com/gitify-app/electron-menubar/compare/v10.2.1...v10.3.0) (2026-09-05)

### 🚀 Features

- distinguish the Windows taskbar from desktop docks ([#178](https://github.com/gitify-app/electron-menubar/issues/178)) ([425eb45](https://github.com/gitify-app/electron-menubar/commit/425eb45959018f5ff9b480d120db573b686be724))

### 🐛 Bug Fixes

- allow elevated popups to dismiss on blur ([#173](https://github.com/gitify-app/electron-menubar/issues/173)) ([722642c](https://github.com/gitify-app/electron-menubar/commit/722642cd4a5e9d05b61fe6721f6c21ae046b9cf1))
- distinguish the Windows taskbar from desktop docks ([425eb45](https://github.com/gitify-app/electron-menubar/commit/425eb45959018f5ff9b480d120db573b686be724))

### 📚 Documentation

- explain the fork improvements over menubar ([#174](https://github.com/gitify-app/electron-menubar/issues/174)) ([0c4a534](https://github.com/gitify-app/electron-menubar/commit/0c4a5344ba48b16a9a2d654b4d8caa9408fe9ec0))
- explain the fork's improvements over menubar ([0c4a534](https://github.com/gitify-app/electron-menubar/commit/0c4a5344ba48b16a9a2d654b4d8caa9408fe9ec0))

## [10.2.1](https://github.com/gitify-app/electron-menubar/compare/v10.2.0...v10.2.1) (2026-08-20)

### 🐛 Bug Fixes

- **macos:** keep popup on the active fullscreen space ([#155](https://github.com/gitify-app/electron-menubar/issues/155)) ([0c31dd6](https://github.com/gitify-app/electron-menubar/commit/0c31dd6e060cf0c9e3289bc124d2e1d807c50ed0))

## [10.2.0](https://github.com/gitify-app/electron-menubar/compare/v10.1.8...v10.2.0) (2026-08-08)

### 🚀 Features

- fix update restarts and expose refreshContextMenu() ([#139](https://github.com/gitify-app/electron-menubar/issues/139)) ([47f1f6e](https://github.com/gitify-app/electron-menubar/commit/47f1f6edffa4cee6c68c4bc021b6a63b8faf0ce4))

## [10.1.8](https://github.com/gitify-app/electron-menubar/compare/v10.1.7...v10.1.8) (2026-07-29)

### 📚 Documentation

- recommend LSUIElement for packaged apps hiding the dock icon ([#135](https://github.com/gitify-app/electron-menubar/issues/135)) ([888d110](https://github.com/gitify-app/electron-menubar/commit/888d110ac04f91662fd87c3fcdc956ea46faa8ea))

### 🤖 Continuous Integration

- update release sections to use emojis and callout core deps ([#133](https://github.com/gitify-app/electron-menubar/issues/133)) ([c61d962](https://github.com/gitify-app/electron-menubar/commit/c61d96209fa9ce3338f9cc82a2786945956f2da6))

## [10.1.7](https://github.com/gitify-app/electron-menubar/compare/v10.1.6...v10.1.7) (2026-07-29)

### Bug Fixes

- publish widened electron peer dependency range ([#132](https://github.com/gitify-app/electron-menubar/issues/132)) ([972c415](https://github.com/gitify-app/electron-menubar/commit/972c4156b43648bbd4102731cd37fe2c01bdf5f3))

### CI

- serialise release workflow runs ([#130](https://github.com/gitify-app/electron-menubar/issues/130)) ([a6ba5c2](https://github.com/gitify-app/electron-menubar/commit/a6ba5c2dd68e50d5ab30c4837a0eff44bf15cea7))

## [10.1.6](https://github.com/gitify-app/electron-menubar/compare/v10.1.5...v10.1.6) (2026-07-29)

### Bug Fixes

- widen electron peer dependency range ([#128](https://github.com/gitify-app/electron-menubar/issues/128)) ([5ac14f6](https://github.com/gitify-app/electron-menubar/commit/5ac14f64e2ff9ee9abfdbba8d9f1218630423eba))

## [10.1.5](https://github.com/gitify-app/electron-menubar/compare/v10.1.4...v10.1.5) (2026-07-29)

### Bug Fixes

- guard positionWindow against re-entrant resize recursion ([#124](https://github.com/gitify-app/electron-menubar/issues/124)) ([16a8e02](https://github.com/gitify-app/electron-menubar/commit/16a8e02d827de96b186064d55faa6a040f3f1e45))

## [10.1.4](https://github.com/gitify-app/electron-menubar/compare/v10.1.3...v10.1.4) (2026-07-29)

### Bug Fixes

- re-assert hidden dock after startup hide race ([#123](https://github.com/gitify-app/electron-menubar/issues/123)) ([37d2fe5](https://github.com/gitify-app/electron-menubar/commit/37d2fe502a31eedc04d25bbfccc559c266959ad2))

### Documentation

- refresh visual tray rendering table ([#117](https://github.com/gitify-app/electron-menubar/issues/117)) ([af2f867](https://github.com/gitify-app/electron-menubar/commit/af2f867dbe886f3fa5f7813f63595c45ab86009f))

## [10.1.3](https://github.com/gitify-app/electron-menubar/compare/v10.1.2...v10.1.3) (2026-07-27)

### Bug Fixes

- ignore transient post-show blur on Windows tray click ([#115](https://github.com/gitify-app/electron-menubar/issues/115)) ([70241a8](https://github.com/gitify-app/electron-menubar/commit/70241a819e99b35b787f68fc96df70d58c8b52fc))

### Documentation

- refresh visual tray rendering table ([#114](https://github.com/gitify-app/electron-menubar/issues/114)) ([5b1ff46](https://github.com/gitify-app/electron-menubar/commit/5b1ff4606a8271be4b187d2304efc84f5d7917bb))

## [10.1.2](https://github.com/gitify-app/electron-menubar/compare/v10.1.1...v10.1.2) (2026-07-16)

### Build

- replace vite-plus with rolldown, oxlint, and oxfmt ([#104](https://github.com/gitify-app/electron-menubar/issues/104)) ([c98a741](https://github.com/gitify-app/electron-menubar/commit/c98a7414c1843d0137bc9d189ab82965cbbca9fd))

### Documentation

- refresh visual tray rendering table ([#92](https://github.com/gitify-app/electron-menubar/issues/92)) ([94b8b90](https://github.com/gitify-app/electron-menubar/commit/94b8b9077bd0496c1aef92bfd93dd038a1c55865))

## [10.1.1](https://github.com/gitify-app/electron-menubar/compare/v10.1.0...v10.1.1) (2026-07-02)

### Bug Fixes

- correct repository url to electron-menubar for npm provenance ([#93](https://github.com/gitify-app/electron-menubar/issues/93)) ([eaa131c](https://github.com/gitify-app/electron-menubar/commit/eaa131c6ee78c737d35eaa24c25149faa0e2204f))

## [10.1.0](https://github.com/gitify-app/electron-menubar/compare/v10.0.2...v10.1.0) (2026-07-02)

### Features

- Add CODEOWNERS file ([2fcd1a6](https://github.com/gitify-app/electron-menubar/commit/2fcd1a63751c6e9a601723dbd23398a502957efb))
- Add CODEOWNERS file ([#55](https://github.com/gitify-app/electron-menubar/issues/55)) ([ad00cfd](https://github.com/gitify-app/electron-menubar/commit/ad00cfd40afa3a08f682c91556c71e3c5965d69f))
- handle and document Wayland window positioning limitation ([#72](https://github.com/gitify-app/electron-menubar/issues/72)) ([25adf80](https://github.com/gitify-app/electron-menubar/commit/25adf8090c520f85dc755b7351f04250dc306cbb))
- onboard fork to renovate ([#54](https://github.com/gitify-app/electron-menubar/issues/54)) ([209c31f](https://github.com/gitify-app/electron-menubar/commit/209c31f19787953eb092fd234b02fbdf7d2d4c87))

### Build

- upgrade @playwright/test to 1.60 and typescript to 6.0 ([#51](https://github.com/gitify-app/electron-menubar/issues/51)) ([da64d7e](https://github.com/gitify-app/electron-menubar/commit/da64d7e319596400402021076ffbd55eb3936321))

### Documentation

- reformat API documentation as tables ([#70](https://github.com/gitify-app/electron-menubar/issues/70)) ([d1ad936](https://github.com/gitify-app/electron-menubar/commit/d1ad9367ef77240f1436b8ef069478e3b5ae01bc))
- refresh readme ([#66](https://github.com/gitify-app/electron-menubar/issues/66)) ([45723b5](https://github.com/gitify-app/electron-menubar/commit/45723b527b1ec58d0fb56b3f73babb367514da99))
- refresh visual tray rendering table ([#91](https://github.com/gitify-app/electron-menubar/issues/91)) ([311145b](https://github.com/gitify-app/electron-menubar/commit/311145ba28627fdd476e087cbf5eb167fa5bec7c))
- Update installation command from bun to pnpm ([#56](https://github.com/gitify-app/electron-menubar/issues/56)) ([2afa208](https://github.com/gitify-app/electron-menubar/commit/2afa2082e70accc6a47cbff25d977f96f7354369))
- update repo urls ([#71](https://github.com/gitify-app/electron-menubar/issues/71)) ([45b6bdf](https://github.com/gitify-app/electron-menubar/commit/45b6bdf9f967932785b2ff7a174e9f4496fc9033))

## [10.0.2](https://github.com/gitify-app/menubar/compare/v10.0.1...v10.0.2) (2026-06-04)

### CI

- publish to npm via OIDC trusted publishing ([#49](https://github.com/gitify-app/menubar/issues/49)) ([8b31270](https://github.com/gitify-app/menubar/commit/8b31270f57c122375cb99d44c6bc12bb92fe3d8e))

## [10.0.1](https://github.com/gitify-app/menubar/compare/v10.0.0...v10.0.1) (2026-06-04)

### Bug Fixes

- position window beside tray on left taskbars ([#15](https://github.com/gitify-app/menubar/issues/15)) ([05fdfba](https://github.com/gitify-app/menubar/commit/05fdfba196bdb6157a74455e565b964c56e56c99))
- reposition window on resize so setSize doesn't clip under taskbar ([#7](https://github.com/gitify-app/menubar/issues/7)) ([ad07479](https://github.com/gitify-app/menubar/commit/ad07479e6035d951b9f903028e92ab426b2bceb1))
- **visual:** make sway respect window size and stop GNOME painting it blue ([#34](https://github.com/gitify-app/menubar/issues/34)) ([03f4b78](https://github.com/gitify-app/menubar/commit/03f4b785f9d6a534f11b3c1a3bb7f8397e0fc886))
- **visual:** stop fixture window from covering Linux bottom panels ([#32](https://github.com/gitify-app/menubar/issues/32)) ([a0c0890](https://github.com/gitify-app/menubar/commit/a0c0890bb02c4e77c23e6d8fd67f403e240b3041))
- **visual:** stop MinimizeAll from hiding our menubar window on Windows ([#26](https://github.com/gitify-app/menubar/issues/26)) ([1aab5fd](https://github.com/gitify-app/menubar/commit/1aab5fd899cebf4123a8fb6eacc0b536c3e95b2d))

### Refactor

- rename package to electron-menubar and slim published bundle ([#41](https://github.com/gitify-app/menubar/issues/41)) ([ce3b40c](https://github.com/gitify-app/menubar/commit/ce3b40c7c3fd15bbcbdbd7e73984cee242d67f3e))

### Build

- migrate package manager from bun to pnpm ([#40](https://github.com/gitify-app/menubar/issues/40)) ([f5791f3](https://github.com/gitify-app/menubar/commit/f5791f3f61db1d78c1bc194ed5d7f42e1bf330bb))
- pin vite-plus toolchain and bump electron dev dependency ([#47](https://github.com/gitify-app/menubar/issues/47)) ([c8ab465](https://github.com/gitify-app/menubar/commit/c8ab46546cba524ea50cb725cc4632b150b8ac47))

### CI

- migrate from standard-version to release-please ([#43](https://github.com/gitify-app/menubar/issues/43)) ([ebda924](https://github.com/gitify-app/menubar/commit/ebda924bef7f02fd30a216ca2cf2a3a31c4f8cc3))
- **visual:** cache apt packages for heavy Linux DEs ([#29](https://github.com/gitify-app/menubar/issues/29)) ([f2ddd8e](https://github.com/gitify-app/menubar/commit/f2ddd8ec1ae0c8d2d80b66b0d640727d03706957))
- **visual:** commit screenshots and link them as collapsibles in PLATFORMS.md ([#18](https://github.com/gitify-app/menubar/issues/18)) ([b58b028](https://github.com/gitify-app/menubar/commit/b58b028572a50e29eefe179060625da9f53c0bf9))
- **visual:** mark linux-gnome experimental until Mutter blue-paint is fixed ([#36](https://github.com/gitify-app/menubar/issues/36)) ([47a855d](https://github.com/gitify-app/menubar/commit/47a855d0c098bc79f03f4e1af59e653c110b5c67))
- **visual:** pin time on screenshots to remove clock-driven diff noise ([#22](https://github.com/gitify-app/menubar/issues/22)) ([d06293d](https://github.com/gitify-app/menubar/commit/d06293d06c60fb2d2768ba4bd8efccbe68291a20))
- **visual:** raise screenshot diff budget to stop empty churn PRs ([#48](https://github.com/gitify-app/menubar/issues/48)) ([3aff2ab](https://github.com/gitify-app/menubar/commit/3aff2ab1a3163612103abac6498ecdb3d4e57d5c))
- **visual:** real per-platform clock suppression (v2) ([#25](https://github.com/gitify-app/menubar/issues/25)) ([cf87380](https://github.com/gitify-app/menubar/commit/cf873807db1ca702e4bd23884278803c4a755e29))
- **visual:** stop churn PRs from non-deterministic tray screenshots ([#39](https://github.com/gitify-app/menubar/issues/39)) ([04cd05f](https://github.com/gitify-app/menubar/commit/04cd05f87cba119ec465407df8fae36b124b182d))

### Documentation

- drop manually maintained legacy platform tables from PLATFORMS.md ([#21](https://github.com/gitify-app/menubar/issues/21)) ([335fea4](https://github.com/gitify-app/menubar/commit/335fea41e8051da98c296c28bdc4744bb8ae59ec))
- refresh visual tray rendering table ([#17](https://github.com/gitify-app/menubar/issues/17)) ([5029d7b](https://github.com/gitify-app/menubar/commit/5029d7bdfc58a405c583539e563f6b6d330c2e74))
- refresh visual tray rendering table ([#19](https://github.com/gitify-app/menubar/issues/19)) ([0859faf](https://github.com/gitify-app/menubar/commit/0859faff4069a84308f96a2a8ea57c0df3520e9d))
- refresh visual tray rendering table ([#20](https://github.com/gitify-app/menubar/issues/20)) ([267d037](https://github.com/gitify-app/menubar/commit/267d0374b9f0bc36f6abd44a6fd1147ee0ef2bdc))
- refresh visual tray rendering table ([#23](https://github.com/gitify-app/menubar/issues/23)) ([3b69182](https://github.com/gitify-app/menubar/commit/3b69182054867bb1e3826bdb3a91122df8690093))
- refresh visual tray rendering table ([#27](https://github.com/gitify-app/menubar/issues/27)) ([c8f74e4](https://github.com/gitify-app/menubar/commit/c8f74e4c0118d4504fe74fa4397c4afc7829b013))
- refresh visual tray rendering table ([#30](https://github.com/gitify-app/menubar/issues/30)) ([dd0dd27](https://github.com/gitify-app/menubar/commit/dd0dd27c920eda188bf04f5d3a8016895a74c363))
- refresh visual tray rendering table ([#33](https://github.com/gitify-app/menubar/issues/33)) ([3fed6a3](https://github.com/gitify-app/menubar/commit/3fed6a3a03c175312c959b7ff1133fa363595e56))
- refresh visual tray rendering table ([#35](https://github.com/gitify-app/menubar/issues/35)) ([5aef134](https://github.com/gitify-app/menubar/commit/5aef13404be514416cb967349817562ebf24972c))
- refresh visual tray rendering table ([#37](https://github.com/gitify-app/menubar/issues/37)) ([3aad2cd](https://github.com/gitify-app/menubar/commit/3aad2cddd78101ab521dcbadf3b024dfe6ac69f7))
- refresh visual tray rendering table ([#38](https://github.com/gitify-app/menubar/issues/38)) ([6ce09d6](https://github.com/gitify-app/menubar/commit/6ce09d69823bf1e76a278da27fc4e96ab0bd44ba))
- refresh visual tray rendering table ([#42](https://github.com/gitify-app/menubar/issues/42)) ([c757166](https://github.com/gitify-app/menubar/commit/c7571661a62de918e3385193c84cbe89f91aa510))

## [10.0.0](https://github.com/gitify-app/menubar/compare/v9.5.2...v10.0.0) (2026-05-11)

First release under the `@gitify/menubar` scope. This is a hard fork of [`menubar`](https://github.com/maxogden/menubar), now independently maintained by the Gitify team with its own roadmap, release cadence, and toolchain. New package name, new repository, new owners.

### Rebrand

- Renamed package from `menubar` to `@gitify/menubar` ([#2](https://github.com/gitify-app/menubar/issues/2))
- Repository moved to [`gitify-app/menubar`](https://github.com/gitify-app/menubar)
- Default branch renamed from `master` to `main` ([#3](https://github.com/gitify-app/menubar/issues/3))

### Features

- Import menubar patterns from Gitify: `hideOnClose`, `contextMenu`, `globalShortcut`, plus helpers ([#13](https://github.com/gitify-app/menubar/pull/13))
- Add `trigger` option for tray event binding ([#6](https://github.com/gitify-app/menubar/pull/6))
- Add `destroy()` method for tearing down a menubar instance ([#5](https://github.com/gitify-app/menubar/pull/5))

### Refactor

- Inline `Positioner` and drop the `electron-positioner` dependency ([#12](https://github.com/gitify-app/menubar/pull/12))

### Build

- Migrate toolchain to bun + Vite+ ([#4](https://github.com/gitify-app/menubar/pull/4))
- Ship dual ESM/CJS output with separate type declarations
- Modernize `tsconfig.json` to ES2022 with bundler resolution
- Switch lint/format from biome to oxlint + oxfmt via `vp check`
- Replace jest with vitest

### CI

- E2E matrix smoke tests with auto-updating `PLATFORMS.md` ([#8](https://github.com/gitify-app/menubar/pull/8))
- Visual tray rendering matrix across macOS, Linux DEs, and Windows ([#10](https://github.com/gitify-app/menubar/pull/10))
- Publish workflow for npm releases on tag push
- PR title validation against Conventional Commits

### [9.5.2](https://github.com/maxogden/menubar/compare/v9.5.1...v9.5.2) (2025-10-10)

### [9.5.1](https://github.com/maxogden/menubar/compare/v9.5.0...v9.5.1) (2024-10-11)

## [9.5.0](https://github.com/maxogden/menubar/compare/v9.4.0...v9.5.0) (2024-06-25)

### Features

- widen electron support ([#473](https://github.com/maxogden/menubar/issues/473)) ([bd3beb2](https://github.com/maxogden/menubar/commit/bd3beb2c2bc9700f4738a4e0f25085aa8a0f5e86))

### Bug Fixes

- Fix for Broken Native Menubar Example ([#471](https://github.com/maxogden/menubar/issues/471)) ([b000c86](https://github.com/maxogden/menubar/commit/b000c86777cb0cf6fa883fb0256410981e154ce1))
- win32 position ([#479](https://github.com/maxogden/menubar/issues/479)) ([9e5cb86](https://github.com/maxogden/menubar/commit/9e5cb86a276f29efd36d10a07e27fa820343f880))

## [9.4.0](https://github.com/maxogden/menubar/compare/v9.3.0...v9.4.0) (2023-11-28)

### Features

- Update electron to 27 ([#458](https://github.com/maxogden/menubar/issues/458)) ([f3dbac6](https://github.com/maxogden/menubar/commit/f3dbac66582baa322c2c8caa5027f1b8ef480e67))

### Bug Fixes

- Avoid setVisibleOnAllWorkspaces from destroying the original visible state of app.dock ([#442](https://github.com/maxogden/menubar/issues/442)) ([d8df2ab](https://github.com/maxogden/menubar/commit/d8df2ab4b65564c8ec58dc7156128bfd53fab2c9))

## [9.3.0](https://github.com/maxogden/menubar/compare/v9.2.3...v9.3.0) (2023-02-13)

### Features

- add electron 22 support ([#414](https://github.com/maxogden/menubar/issues/414)) ([a39382f](https://github.com/maxogden/menubar/commit/a39382fe843953395bf99267ee83102def70b06e))

### [9.2.3](https://github.com/maxogden/menubar/compare/v9.2.2...v9.2.3) (2022-10-05)

### Features

- electron 21 support ([#382](https://github.com/maxogden/menubar/issues/382)) ([c9d5b61](https://github.com/maxogden/menubar/commit/c9d5b61da2b55e20e9b2d0f4c0181c57f33a27c3))

### [9.2.2](https://github.com/maxogden/menubar/compare/v9.2.1...v9.2.2) (2022-09-05)

### Features

- Add Electron 20 as a peerDependency ([#379](https://github.com/maxogden/menubar/issues/379)) ([4c027b2](https://github.com/maxogden/menubar/commit/4c027b22499c7c83a4d87b9aa17d5e86f3172b68))

### Bug Fixes

- arrow example problem ([#342](https://github.com/maxogden/menubar/issues/342)) ([64b80d5](https://github.com/maxogden/menubar/commit/64b80d5f49ebb367b75e21e88af15fdc874cda86))

### [9.2.1](https://github.com/maxogden/menubar/compare/v9.2.0...v9.2.1) (2022-07-11)

### Bug Fixes

- Add support for electron 19 ([#376](https://github.com/maxogden/menubar/issues/376)) ([6d0feb0](https://github.com/maxogden/menubar/commit/6d0feb0e492681200966dde10a63a73cfb503138))

## [9.2.0](https://github.com/maxogden/menubar/compare/v9.1.2...v9.2.0) (2022-04-11)

### Features

- add `before-load` event ([#370](https://github.com/maxogden/menubar/issues/370)) ([3247986](https://github.com/maxogden/menubar/commit/3247986f164d8b2fb2912ab33beb25c9c6d8ece3))

### [9.1.2](https://github.com/maxogden/menubar/compare/v9.1.1...v9.1.2) (2022-03-29)

### Bug Fixes

- Add electron 17 support ([#373](https://github.com/maxogden/menubar/issues/373)) ([fafc29f](https://github.com/maxogden/menubar/commit/fafc29f168e91369ad5d60a61abc0363076c303a))

### [9.1.1](https://github.com/maxogden/menubar/compare/v9.1.0...v9.1.1) (2021-12-09)

### Bug Fixes

- Add electron 16 support ([#364](https://github.com/maxogden/menubar/issues/364)) ([325e151](https://github.com/maxogden/menubar/commit/325e1517cfc407bc0ccc98be776d8d9590d6f119))

## [9.1.0](https://github.com/maxogden/menubar/compare/v9.0.6...v9.1.0) (2021-10-27)

### Features

- add option activateWithApp to allow not activate with this event ([#361](https://github.com/maxogden/menubar/issues/361)) ([8384bf2](https://github.com/maxogden/menubar/commit/8384bf24abe6138aded26fcd7bd6d1d7a325f319))

### [9.0.6](https://github.com/maxogden/menubar/compare/v9.0.5...v9.0.6) (2021-10-15)

### Bug Fixes

- Add support for electron 14 and 15 ([#358](https://github.com/maxogden/menubar/issues/358)) ([8eaba8c](https://github.com/maxogden/menubar/commit/8eaba8cdfcd3ce9427ee3ffd65b3426c62f65048))

### [9.0.5](https://github.com/maxogden/menubar/compare/v9.0.4...v9.0.5) (2021-06-28)

### Bug Fixes

- Add support for Electron 13 ([#347](https://github.com/maxogden/menubar/issues/347)) ([fbf07bd](https://github.com/maxogden/menubar/commit/fbf07bd0bd24b2aac26cdd1db61eb55924f3ee63))
- window position on linux & windows when taskbar is on the left ([#343](https://github.com/maxogden/menubar/issues/343)) ([5d8e0c8](https://github.com/maxogden/menubar/commit/5d8e0c89996f67b58f059ec767a87db104a90292))

### [9.0.4](https://github.com/maxogden/menubar/compare/v9.0.3...v9.0.4) (2021-05-03)

### Bug Fixes

- Add support for Electron 12 ([#332](https://github.com/maxogden/menubar/issues/332)) ([c1f055d](https://github.com/maxogden/menubar/commit/c1f055daed76be2d0f408fda5d4835defcd59dcc))

### [9.0.3](https://github.com/maxogden/menubar/compare/v9.0.2...v9.0.3) (2021-02-24)

### Bug Fixes

- Add support for Electron 10 and 11 ([#321](https://github.com/maxogden/menubar/issues/321)) ([4a89656](https://github.com/maxogden/menubar/commit/4a8965628a0a1a7a14602fef3add7bef436a508f))

### [9.0.2](https://github.com/maxogden/menubar/compare/v9.0.1...v9.0.2) (2021-01-20)

### Bug Fixes

- Improve 'windows' OS detection of taskbar location ([#307](https://github.com/maxogden/menubar/issues/307)) ([4726584](https://github.com/maxogden/menubar/commit/4726584664148a57656c40872836ebba2d030980))

### [9.0.1](https://github.com/maxogden/menubar/compare/v9.0.0...v9.0.1) (2020-05-28)

### Bug Fixes

- calling showWindow() prevents menubar window from closing ([#287](https://github.com/maxogden/menubar/issues/287)) ([53d8f82](https://github.com/maxogden/menubar/commit/53d8f82b604ad5555f59108a97234ebf32e43f80))

## [9.0.0](https://github.com/maxogden/menubar/compare/v8.0.2...v9.0.0) (2020-05-27)

### ⚠ BREAKING CHANGES

- Please use Electron 9 with this menubar version.

### Features

- Support Electron 9 ([#286](https://github.com/maxogden/menubar/issues/286)) ([44cf1b1](https://github.com/maxogden/menubar/commit/44cf1b1e6cce83f9e63a39f1d32fbb664396e7bc))

### [8.0.2](https://github.com/maxogden/menubar/compare/v8.0.1...v8.0.2) (2020-04-27)

### Bug Fixes

- Show window on dock icon click ([#279](https://github.com/maxogden/menubar/issues/279)) ([a8607fa](https://github.com/maxogden/menubar/commit/a8607fa708d229d9124471127482fe461198f1f3))
- update prevent flicker on Windows (fixes [#274](https://github.com/maxogden/menubar/issues/274)) ([#276](https://github.com/maxogden/menubar/issues/276)) ([9592f34](https://github.com/maxogden/menubar/commit/9592f3437ce3660b6464f5b436ed111291eb75d3))

### [8.0.1](https://github.com/maxogden/menubar/compare/v8.0.0...v8.0.1) (2020-03-14)

### Bug Fixes

- **deps:** [Security] bump acorn from 6.1.1 to 6.4.1 ([#272](https://github.com/maxogden/menubar/issues/272)) ([1332b77](https://github.com/maxogden/menubar/commit/1332b774372de69c04e2a098833ae35775c35cad))

## [8.0.0](https://github.com/maxogden/menubar/compare/v7.2.0...v8.0.0) (2020-02-10)

### ⚠ BREAKING CHANGES

- Menubar's recommended peer dependency is `electron@^8.0.0`

### Features

- Support Electron 8 ([#268](https://github.com/maxogden/menubar/issues/268)) ([ad99c5a](https://github.com/maxogden/menubar/commit/ad99c5add02ab6d0d751cf6bda8a2c96c674620f))

## [7.2.0](https://github.com/maxogden/menubar/compare/v7.1.0...v7.2.0) (2020-01-16)

### Features

- Adding a loadUrlOptions option ([#263](https://github.com/maxogden/menubar/issues/263)) ([8e6bd01](https://github.com/maxogden/menubar/commit/8e6bd0154aaee02a5d601bbe37c51c55065c3923))

## [7.1.0](https://github.com/maxogden/menubar/compare/v7.0.0...v7.1.0) (2019-11-25)

### Features

- Allow skipping loadUrl ([#257](https://github.com/maxogden/menubar/issues/257)) ([095486a](https://github.com/maxogden/menubar/commit/095486ab338df26fc4d6a1e7a658cfa9fa4a69b7))

# [7.0.0](https://github.com/maxogden/menubar/compare/v6.0.8...v7.0.0) (2019-10-23)

- feat!: Support Electron 7 (#250) ([b54dce5](https://github.com/maxogden/menubar/commit/b54dce5)), closes [#250](https://github.com/maxogden/menubar/issues/250)

### BREAKING CHANGES

- - Drop support for Electron 4, 5, and 6.

* Remove deprecated passing string argument to `menubar`, use `dir` field instead

```diff
- menubar('/home/me/MY_ABSOLUTE_PATH');
+ menubar({ dir: '/home/me/MY_ABSOLUTE_PATH' });
```

- Remove deprecated passing `x`, `y`, `height`, `width`, `alwaysOnTop` fields to `menubar`, pass them instead into the `browserWindow` field

```diff
- menubar({
-   x: 12,
-   y: 34,
-   height: 500,
-   width: 320,
-   alwaysOnTop: true
- });
+ menubar({
+   browserWindow: {
+     x: 12,
+     y: 34,
+     height: 500,
+     width: 320,
+     alwaysOnTop: true
+  }
+ });
```

## [6.0.8](https://github.com/maxogden/menubar/compare/v6.0.7...v6.0.8) (2019-09-16)

### Bug Fixes

- Move doc tool to `devDependencies` ([#245](https://github.com/maxogden/menubar/issues/245)) ([2756c7a](https://github.com/maxogden/menubar/commit/2756c7a))

## [6.0.7](https://github.com/maxogden/menubar/compare/v6.0.6...v6.0.7) (2019-07-31)

### Bug Fixes

- Support Electron 6 ([#242](https://github.com/maxogden/menubar/issues/242)) ([1fd9bd7](https://github.com/maxogden/menubar/commit/1fd9bd7))

## [6.0.6](https://github.com/maxogden/menubar/compare/v6.0.5...v6.0.6) (2019-07-02)

### Bug Fixes

- Fix crash on windows position ([#235](https://github.com/maxogden/menubar/issues/235)) ([cbbe175](https://github.com/maxogden/menubar/commit/cbbe175))

## [6.0.5](https://github.com/maxogden/menubar/compare/v6.0.4...v6.0.5) (2019-06-11)

### Bug Fixes

- Remove postinstall, export taskbarLocation ([#226](https://github.com/maxogden/menubar/issues/226)) ([941b3be](https://github.com/maxogden/menubar/commit/941b3be))

## [6.0.4](https://github.com/maxogden/menubar/compare/v6.0.3...v6.0.4) (2019-06-11)

### Bug Fixes

- Correct position on Windows & multi-taskbar ([#217](https://github.com/maxogden/menubar/issues/217)) ([4f29fe2](https://github.com/maxogden/menubar/commit/4f29fe2)), closes [#196](https://github.com/maxogden/menubar/issues/196)
- Fix double 'after-hide' event ([#216](https://github.com/maxogden/menubar/issues/216)) ([a4d900e](https://github.com/maxogden/menubar/commit/a4d900e))

## [6.0.3](https://github.com/maxogden/menubar/compare/v6.0.2...v6.0.3) (2019-06-05)

### Bug Fixes

- Fix accessing Menubar.window ([#214](https://github.com/maxogden/menubar/issues/214)) ([cd5ef73](https://github.com/maxogden/menubar/commit/cd5ef73))

## [6.0.2](https://github.com/maxogden/menubar/compare/v6.0.1...v6.0.2) (2019-05-31)

### Bug Fixes

- Use cat icon if no icon provided ([#205](https://github.com/maxogden/menubar/issues/205)) ([fc02e02](https://github.com/maxogden/menubar/commit/fc02e02))

## [6.0.1](https://github.com/maxogden/menubar/compare/v6.0.0...v6.0.1) (2019-05-31)

### Bug Fixes

- Fix changelog links ([#204](https://github.com/maxogden/menubar/issues/204)) ([de96756](https://github.com/maxogden/menubar/commit/de96756))

# [6.0.0](https://github.com/maxogden/menubar/compare/v5.2.3...v6.0.0) (2019-05-31)

### Bug Fixes

- Update to Electron 5 ([#15](https://github.com/amaurym/g/menubar/issues/15)) ([ce86216](https://github.com/maxogden/menubar/commit/ce86216))
- Window does not show when already app is ready ([#8](https://github.com/amaurym/g/menubar/issues/8)) ([251fb21](https://github.com/maxogden/menubar/commit/251fb21))

### Code Refactoring

- Convert all codebase to typescript ([#2](https://github.com/amaurym/g/menubar/issues/2)) ([820d41a](https://github.com/maxogden/menubar/commit/820d41a))

### Features

- Add `browserWindow` field in options, deprecate `height`, `width`, `x`, `y`, `alwaysOnTop` in favor of `browserWindow` ([#18](https://github.com/amaurym/g/menubar/issues/18)) ([0b2d897](https://github.com/maxogden/menubar/commit/0b2d897))
- Support Electron.NativeImage icon argument ([#7](https://github.com/amaurym/g/menubar/issues/7)) ([03d67f3](https://github.com/maxogden/menubar/commit/03d67f3))

### BREAKING CHANGES

- We're using a named export in Typescript now:

```diff
- var menubar = require('menubar');
+ var { menubar } = require('menubar');
```

Alternatively, using ES6/TS syntax:

```javascript
import { menubar } from 'menubar';
```
