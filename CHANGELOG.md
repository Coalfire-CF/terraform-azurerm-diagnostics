# Changelog

## [3.0.1](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v3.0.0...v3.0.1) (2026-12-08)


### Miscellaneous

* **deps:** bump the org-actions group across 1 directory with 7 updates ([#180](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/180)) ([d9d42fb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d9d42fb44eb1b6fb69d82942a34bec8e9f2a2193))
* **deps:** bump the org-actions group with 7 updates ([#181](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/181)) ([8bc8908](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8bc8908d06436a380d1903af5a2f28275d47d6a3))


### Documentation

* wrap Markdown lines at 120 characters (Coalfire-CF/Actions[#375](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/375)) ([#176](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/176)) ([6c3393b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/6c3393b42a5b6f586075afc194e6c1d0529684dc))

## [3.0.0](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v2.0.0...v3.0.0) (2026-10-21)


### ⚠ BREAKING CHANGES

* Terraform >= 1.16.6, azurerm ~> 5.10. Per-type resources become azurerm_monitor_diagnostic_setting.this["<key>"] and many setting names change; in-place upgrade from v2 is unsupported. SQL servers get a master database setting. Recovery vaults get one setting. Callers need diagnosticSettingsCategories/read and must pass a real resource id. New resource_type rdedb.

### Features

* require Terraform 1.16.6 and azurerm 5.10 ([#174](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/174)) ([09ecd79](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/09ecd7923317379dc076ef7700d719e1d200fb1f))

## [2.0.0](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.6...v2.0.0) (2026-10-20)


### ⚠ BREAKING CHANGES

* consumers on azurerm 4.x or Terraform below 1.16 must upgrade.

### Features

* require Terraform 1.16 and azurerm 5.7 ([#169](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/169)) ([68b3c30](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/68b3c304fe829d9994e8e644d5f3dc4f8d374f7e))


### Miscellaneous

* **deps:** bump the org-actions group with 7 updates ([#172](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/172)) ([34174d0](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/34174d07ee5b7837ca4791f25b51194f4704e50b))

## [1.1.6](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.5...v1.1.6) (2026-10-20)


### Bug Fixes

* **ci:** remove retired org-checkov caller (Checkov retired org-wide — ADR-0017, Actions[#130](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/130)) ([#127](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/127)) ([cd6261e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/cd6261e68f8ddd8f191b2ed6004c291bfd959034))


### Miscellaneous

* adopt Actions v0.12.1 (bypass auto-merge + event-driven re-merge) ([f713cf3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f713cf3756cdbbf6d3f11553764114284ef553e4))
* **ci:** adopt Coalfire-CF/Actions v0.11.3 ([#146](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/146)) ([2a2e9bb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/2a2e9bba0b6692bb7eb9f8165116f797fb99e373))
* **ci:** re-pin org workflows to Actions v0.8.1 + dependabot auto-merge ([#129](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/129)) ([9624aed](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9624aedd43234bfeaf9869e86c4e9ec09eec2fec))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot-auto-merge.yml ([#141](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/141)) ([1cf0d6d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/1cf0d6db38feaec6150d7a5c435b28f93b03f3aa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#136](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/136)) ([2cab874](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/2cab874c9ec9cdb5223075b0a83ad50473dac6f8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.8.2 to 0.10.0 ([#139](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/139)) ([0f727ba](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0f727ba02bd8e0e78e3f2e85c44bd8fba972d40e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#134](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/134)) ([ff9410c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/ff9410c4e2f6ad0e77b628d1dee82598cb1042b1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#135](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/135)) ([2189f6b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/2189f6bef99c5e56ce54001e07a3c70a2b599f33))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#137](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/137)) ([01f04f8](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/01f04f84356e15ca945854ac16056be2438c856e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.8.1 to 0.8.2 ([#138](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/138)) ([74142a0](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/74142a0992a0e450e2cf5201b020e7847325a6d4))
* **deps:** bump the org-actions group across 1 directory with 7 updates ([#159](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/159)) ([249d045](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/249d045091328d33d7a62d28c6a2aaee9a022041))
* **deps:** bump the org-actions group with 6 updates ([#144](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/144)) ([de0bc81](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/de0bc810b7c3c2568bae21438bbe36db8af4dba4))
* **deps:** bump the org-actions group with 7 updates ([#153](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/153)) ([3769148](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/3769148b8966a6b6e187421950257f7ee4a7e051))
* **deps:** bump the org-actions group with 7 updates ([#171](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/171)) ([91c4f3e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/91c4f3e420a0a1655d1b62c42337b7784b3437e3))
* **deps:** bump the org-actions group with 8 updates ([#147](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/147)) ([9b4bedc](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9b4bedc56ff83d1549e3f70ad408eb5bee6944f6))
* **deps:** bump the org-actions group with 8 updates ([#148](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/148)) ([2f3ebee](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/2f3ebee338d41ac1616e556545846490c24e0276))
* **deps:** bump the org-actions group with 8 updates ([#149](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/149)) ([9d94fbd](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9d94fbd3f5683faaab59fba2e40ec04ff9a3a279))
* **deps:** bump the org-actions group with 8 updates ([#150](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/150)) ([3463582](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/3463582ec3904c34ebe50f4f40baaf03de450014))
* **docs:** generate README from _header.md and _footer.md ([#157](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/157)) ([c2e4bda](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c2e4bda52662bdbd8fc22db65e72f3e90d08ed49))
* retire org-tree-readme ([#151](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/151)) ([0a92786](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0a92786aba5b67fa94260f9b5e42ff24579e573b))

## [1.1.5](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.4...v1.1.5) (2026-04-27)


### Bug Fixes

* tf validate workflow ([853d6c5](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/853d6c5ffb22c9135b1cab20da0c811e5ca9e710))
* tf validate workflow ([f876448](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f8764482825a0cf6ff99e749c33131385e39fb7f))
* update license year to 2026 ([#42](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/42)) ([09b7830](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/09b7830d4da9ae2ec696b848dd19ca26775be2ef))


### Miscellaneous

* add CODEOWNERS file for PR review requirements ([#51](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/51)) ([f0b89b5](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f0b89b502686b92f018ffd3a1ca3145416411979))
* **deps:** bump actions/create-github-app-token from 2 to 3 ([#96](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/96)) ([badb221](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/badb22106f75b8e1b21cbf9a23670546de05d4fd))
* **deps:** bump actions/github-script from 8 to 9 ([#119](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/119)) ([bca52eb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/bca52eb9405998387f88e84026de8377ba41d306))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([dcaa4fb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/dcaa4fb18b446bc97caeb99c27bdbd310c006ec3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([cd7b6fa](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/cd7b6fa49de8381e05483780c989605eac19700f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([b599bb3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/b599bb3cd3c528d74a1147269df7856524a3889f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([615dd00](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/615dd00a44a86ab262dcdecbcffe74c61f1da1e1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([fa80989](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/fa809896526e56fbefa64c473df60266743c3431))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([6d2ffed](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/6d2ffed541e769251471f55ccde56bc762861e6c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([225c0b3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/225c0b35b265847c20ba72e4383130294006d807))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml ([37c1248](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/37c12489322d62106e249af798c9fc40d3be6d87))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.1.0 to 0.2.1 ([4a7890e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/4a7890e6b5fa9dfa8583dc8e7aa080aa03ed4cfc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.1 to 0.2.2 ([aa72c68](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/aa72c68120e31d7f3f116b6e92a22978712d8a33))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.2 to 0.2.4 ([618e56f](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/618e56ff6a72c2b168086699f129b11560c921a3))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.2.4 to 0.3.0 ([d061e0a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d061e0a8bd3b3611fd60abae0f2a8471ba4fcea7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.0 to 0.3.1 ([d91b702](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d91b70237525a2f7afd79d7f1986a355fe6f7124))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.1 to 0.3.2 ([76c393b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/76c393b5a6b635b0cf3336f3ea3fdf93ba1ac423))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.3.2 to 0.4.1 ([a1dce05](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a1dce05781f3c1f918bf22fb684da71a2f6cfee7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-checkov.yml from 0.4.1 to 0.5.1 ([51f9c15](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/51f9c15b7495b7c9705373387f25d168a212e999))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([c7ad5ee](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c7ad5ee2bea590b492a7c4cdef467f95964eefb8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([d63a315](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d63a3157d2253d9c56ae6a65e34837705b1ae068))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([9bb99d3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9bb99d365efc14c3ae67fdad265c110dbdc35641))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([27dd19e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/27dd19ebceb5fe5f06590e7443a4393d84e0c486))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([98b5a3c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/98b5a3c953c0110a707a5c3fffb79662ba4d69db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([979488a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/979488ad0e7d115bd9681502f1089c05b19d7994))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([d1fb8be](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d1fb8be3049bbc31a0aa99dac5d2a53909167a4f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([6a42211](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/6a42211355dd41a599dd873320ef6c518bd7042e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#37](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/37)) ([92ceaef](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/92ceaefd888b61f3a740e82e8922e8e12381e653))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml ([#45](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/45)) ([b767c94](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/b767c94a6a774f89bdfa492b7b20c182b06f33ff))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.0 to 0.2.1 ([fe61920](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/fe619208957a937544ca823f2506e1c5ce99663a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.1 to 0.2.2 ([df07b9d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/df07b9de18f527f2764f95b620968eefce47c744))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.2 to 0.2.4 ([46f32f4](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/46f32f4d095e1f801ffa276000b1fb23641c8000))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.2.4 to 0.3.0 ([bcaf3d3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/bcaf3d346e64bad6549f18e2eebb19b252b93f0c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.0 to 0.3.1 ([9885138](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/98851386115164c041ef09cbeb18cee90c73b5b8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.1 to 0.3.2 ([f0157e9](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f0157e98075374a5707ade170fe9fb56de8e57cf))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.3.2 to 0.4.1 ([c27a42e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c27a42ed773597f09456fb4c9d72b131996430a9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-dependabot.yml from 0.4.1 to 0.5.1 ([872b759](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/872b759c0b8b1ae387b9385286270c695c02ffc9))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([eb7a1e6](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/eb7a1e6c6dcb35d4c60d5272b10c82a0abd5c6db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([408dbe4](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/408dbe4fd010d7dfef069e0fb665471638f5dfca))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([219c913](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/219c913d056ec79ea000ddae457b2f179c6cfa2d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([df5c4e7](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/df5c4e7f670c80beb6b4b69d78d013a545d7c3d4))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([9406eed](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9406eed49ef272e5fc54778a3c1688902b28e66d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([a9f2954](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a9f2954b3d2fe21f2d0f0597be65aafc73e9f497))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([380c8f2](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/380c8f2853ba945d2cb2284ca4022fb5b5a67cdd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml ([#40](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/40)) ([4f3f491](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/4f3f49133da80da0cf5232eed5c2244cfb762b55))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.1.1 to 0.2.1 ([2198d0d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/2198d0d24e0d6baa61b2c9040008a2016ffc3a3a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.1 to 0.2.4 ([83b23b1](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/83b23b190fec9e1bfb00d0b28f8d55b92d002ba8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.2.4 to 0.3.0 ([e733709](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e733709a389d2164018a69020c6c6cb3d7a4f57c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.0 to 0.3.1 ([c773b87](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c773b87b0e213255f9e38a122a2af3fc636b3c07))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.1 to 0.3.2 ([810bcf5](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/810bcf578294d4548972e16d6288fcc689cc3ea5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.3.2 to 0.4.1 ([c7e466c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c7e466cff951b03194783d048a7f96064c57a268))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-markdown-lint.yml from 0.4.1 to 0.5.1 ([e1f84ba](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e1f84bac00f7a3322089bb64b2d12e53057e7eb6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([231c2ad](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/231c2ad72d9f3d606242891fd0e4a8b3bc9b7bfd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([ef1d66c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/ef1d66c1641ca67d0980eb85e43292a9c72c0242))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([42d3756](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/42d3756ef731c6030d3bc6f6f863803ef16ce93e))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([efa5cbb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/efa5cbbf361794a30a6a3581d1078dc6f84fbe8c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([a4c9f9d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a4c9f9d7659a2fec6489736f940b0961e42fb22b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml ([#41](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/41)) ([856aa8f](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/856aa8fe9ae4e6324146105f4a277a2b5833d555))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.1 to 0.2.4 ([a0f92ab](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a0f92abbaee8952e94f94a674674ac2eba1ba3fc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.2.4 to 0.3.1 ([9af252a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9af252a483b8f1c5f645091067bee4e65092b82c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.1 to 0.3.2 ([0f2fd71](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0f2fd71126fc612b9463d3db2b459d023907962f))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.3.2 to 0.4.1 ([35e78c6](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/35e78c6bcce139df434f89a759bd89b644d85d2a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-release.yml from 0.4.1 to 0.5.1 ([d6bd38f](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d6bd38fb287c1acc36f458531495be72a41d171c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([876e0e6](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/876e0e63c931f520a3328247c0843bee925fcba0))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([522d089](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/522d08965abb5b1280301bde1635488e9be7a981))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([be264a7](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/be264a72f41c319a5c7c02800f20dfa4ac793f53))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([7a59315](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/7a5931512acbf1b81c751fcdb042ee05ae5f3a40))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([ba786b3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/ba786b3f1f03680a1ddf50a57700887bea08d924))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([7a5d141](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/7a5d141cfcdbed2b6d0652cc17e0f715c1975616))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([e87d96c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e87d96ce3749dd53ccba58f11e034fabc2ae2a53))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml ([#39](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/39)) ([449e252](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/449e2525d9777d06bb33786212057c5ebcbbb571))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.1.1 to 0.2.1 ([fa0170a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/fa0170a808c4ad5cf018bdf58c30a235fb46981d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.1 to 0.2.4 ([fcdd9fd](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/fcdd9fd793230aa0e00c37a8ced47d3c1958d7ac))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.2.4 to 0.3.0 ([e877211](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e877211ed57add93d28b0be5e33ca71f22b15e07))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.0 to 0.3.1 ([68d1c39](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/68d1c3989bc34ec1aa5c104ea4e923a59ca94a48))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.1 to 0.3.2 ([4a32985](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/4a329853149f8d81a351faac48c3b3661931e647))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.3.2 to 0.4.1 ([8757f59](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8757f59f6d0ec81212056f2e560de0fc8f09838b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-docs.yml from 0.4.1 to 0.5.1 ([0635279](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0635279c72f2c732aa970345f5502002db8f790c))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([d55042e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d55042e565528f4b2ced38d47496b226515f0ff1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([a1591b7](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a1591b70c2c3151fcd394bc754e6f52b00ee5045))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([7b1c9f6](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/7b1c9f6225753d8e378a9ccfed41207de106f3d2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([0cddb56](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0cddb5627c04af608a111f0d45bdccf180c39728))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([7cbe347](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/7cbe3472d866297523771cb50e2691988b6185bd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml ([01acd08](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/01acd08c4d4777d1cdaed31af5d99ed562593dfd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.1.0 to 0.2.1 ([8b6b602](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8b6b6025797af5e3a125c7a35028a89737d6c3cd))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.1 to 0.2.4 ([6d81211](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/6d812119855d69d9e37ab5ff4934aee0f55716db))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.2.4 to 0.3.1 ([31fbb15](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/31fbb152995c60323785e964c50762a81a311a70))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.1 to 0.3.2 ([b9a0f88](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/b9a0f88e865078e590d1e1bc9f261ca96e68c9ad))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.3.2 to 0.4.1 ([3f08771](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/3f08771e4f05fe0c006d9b711e29c5b427e523f6))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-fmt.yml from 0.4.1 to 0.5.1 ([7f108e9](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/7f108e9ae3592902e027c0ea9fa710a6248eb812))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([511e74d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/511e74d5383af4456e95318a6bd961f0e582aa76))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([d39d079](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d39d079174502cec0eea295617fac69a0b63e387))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([16a3a7f](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/16a3a7f5577561eec292039ab9cfea7815433b3a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([dd37909](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/dd379090049118f61a10fbe5cc4f3af2c81a6a98))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([854593c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/854593cdb2ca608602c8386a8809cf3a2bd0eb34))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([258cc47](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/258cc474dcb29c22c020a6fca3a8783652fbd8a5))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml ([#38](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/38)) ([f1014d2](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f1014d2bb00f752c424854a2c6b8449023ddae09))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.1.1 to 0.2.1 ([c4a6adf](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/c4a6adfe0a8730f1538832365fc70397087175c1))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.2 to 0.2.4 ([bd18c1e](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/bd18c1ec6d73648837c43952e7892297957ebc8a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.2.4 to 0.3.1 ([74cca8c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/74cca8c4ad88d225c36bc66b26684d8e1e51fc92))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.1 to 0.3.2 ([0b75653](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0b7565372ad87255b5a5020998a26e934140593d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.3.2 to 0.4.1 ([e1e25f1](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e1e25f17132017ad5f2e86d27ba0966ace9fe367))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-terraform-validate.yml from 0.4.1 to 0.5.1 ([75c8613](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/75c86137aa01280a3459aae1913f548e3d62e69a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([1d3d24b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/1d3d24b2953628a6e4e83d60448d6d1a9801e7b7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([ab9f8e2](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/ab9f8e299bbc875b114d0e14f662a3b7947f06da))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([d1bc7c7](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d1bc7c7da5aa8759c8c802fd2f51d57050c3dcb2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([3ef3f1c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/3ef3f1cfbc9ae20fabc906b7b69a9dd39946f9cf))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([edd07fa](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/edd07fa6c656a00efac3ed02900530d6599fc564))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([e3fc2c8](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e3fc2c8cb8a13ebf0ecb44043e8349756aa56abc))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml ([0b7437a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0b7437a05a60ed92d1991635663a042ecf3daec7))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.1.0 to 0.2.1 ([163b885](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/163b88590e5df60c068a6eee21438e0942d248fa))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.1 to 0.2.4 ([9fb2d37](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/9fb2d375b1b1b32de35e08ee2d0676dda26e3f7a))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.2.4 to 0.3.0 ([0a92646](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0a9264613ab4e9a17ef354c574df06036c9bd90d))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.0 to 0.3.1 ([e7a9c5a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e7a9c5a32c02f5d05300759e3e6226d637f95d7b))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.1 to 0.3.2 ([008cff4](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/008cff49f883958622172c635a01fd5fa2d2feb2))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.3.2 to 0.4.1 ([a5a8c94](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a5a8c941fd62959c49f60bec21cd1b9823dffff8))
* **deps:** bump Coalfire-CF/Actions/.github/workflows/org-tree-readme.yml from 0.4.1 to 0.5.1 ([52494eb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/52494eb63206007cbbb9ceaceb11a168cdfae7c1))
* mass update push by coalforge ([d26bf4c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d26bf4c75618c13053c1c81af7453e4350017065))
* remove obsolete update-readme-tree.sh script ([fc1652c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/fc1652c548af54da1bd2a265d68a498881722b97))
* remove obsolete update-readme-tree.sh script ([990899c](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/990899c2e14875d83746a92811877590d7e07043))
* remove old LICENSE file ([f5356fb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/f5356fbe3b67688291097ec7fa528be18f26dc39))
* remove old LICENSE file ([0ce6402](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0ce640254e3093a0f4a50b5ae9a6523dcd7e90e8))
* update org-release.yml to v0.2.1 ([#50](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/issues/50)) ([22add11](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/22add110d65adbd842953ba43793d7294fd1058e))
* update PR template ([15de54d](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/15de54d216ef82028fd0267a8494bfc938691c62))
* update README tree ([ece1e81](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/ece1e81fe0e9facbcec47a1c2b70d6fb1459d0e4))
* update README tree ([3a961eb](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/3a961eba80f66284823f3020fc36b5864bc924e4))

## [1.1.4](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.3...v1.1.4) (2025-11-04)


### Bug Fixes

* tf req version ([e503fe8](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e503fe8bc1dc3824549a06ae283c0e54a1b522ef))
* tf req version ([66b4922](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/66b49226b0d32b6fb187296f63924ba53269ad7c))

## [1.1.3](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.2...v1.1.3) (2025-11-04)


### Bug Fixes

* cleanup duplicate versioning req files ([996118b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/996118b0b66aba6adab1be098a8d5cd732272ac3))
* cleanup duplicate versioning req files ([b248c42](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/b248c428436888f9f30e10511f427587fff88d6a))


### Miscellaneous

* update README tree ([bf98892](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/bf988920135eab7fa5e073d7b0c6a8fde5b3f81e))

## [1.1.2](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.1...v1.1.2) (2025-11-04)


### Bug Fixes

* enabled_metrics requires azurerm ~&gt;4.31 ([8e2ec21](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8e2ec219413fc1b146116826de6cb67c3f901d5d))
* enabled_metrics requires azurerm ~&gt;4.31 ([310d7ea](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/310d7ea8a6661aae45a728c5c75cb5edd0eff359))


### Miscellaneous

* update README tree ([6db5104](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/6db51042be54a02b4a5ab2df01079359f178a94b))

## [1.1.1](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.1.0...v1.1.1) (2025-10-21)


### Bug Fixes

* **diagnostics:** address feedback and remove disabled metrics ([0f98255](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/0f98255132cbf77aa60430c86b9c52205910d1b4))
* **diagnostics:** address PR comments ([adf4b37](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/adf4b37f16e92ad76498feea4b1bdd40f8cfaf8d))
* **diagnostics:** cleanup cosmos.tf ([11521fe](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/11521fe963eb53c201a44e68be7f8cbb40473cea))
* **diagnostics:** correct provider config and diagnostic metric blocks ([8bb93b9](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8bb93b9afdd0907745820e812e98de0962063cc2))
* **diagnostics:** correct provider config and diagnostic metric blocks ([4dccdc4](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/4dccdc48ffee55415799560721131d4725c21e25))
* **diagnostics:** update Readme ([d9c2ce7](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d9c2ce7d4751d0f35e6d5ed81ee8bcf9603c6e81))


### Miscellaneous

* update README tree ([4345246](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/4345246feb317c5595a560bdc35e777327b32f6f))
* update README tree ([d1b8476](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/d1b84767700da25c8bd2fe22a779c88f2c2b5b0f))


### Documentation

* **readme:** update variable table with terraform-docs ([feee268](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/feee268409cce4f62dfe92a717dee7e9e71e0c16))

## [1.1.0](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/compare/v1.0.4...v1.1.0) (2025-10-14)


### Features

* initialize dependabot (coalforge) ([30ca303](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/30ca303dc0954faaaae3094be9bb8fb6b5af1146))
* initialize dependabot (coalforge) ([e7a2630](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/e7a2630c4ba661bb02f610452e3c923cabeb1e57))
* initialize release-please (coalforge) ([a933816](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/a933816230e2b59f2d6ef81d01311dd3ea69a8fb))
* initialize release-please (coalforge) ([db7c570](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/db7c570624b7a2f7dedfd0791c5b8a83b2867109))


### Miscellaneous

* refresh dependabot.yml & TF sources ([8c87f6b](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/8c87f6bb059b74dd40499b485ef7a72fea375f41))
* Sync template files ([435d21a](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/435d21ad0cf21be6050c6b293bf83fbd00ed0814))
* Sync template files from Coalfire-CF/CS-ToolingTemplate ([b29bcba](https://github.com/Coalfire-CF/terraform-azurerm-diagnostics/commit/b29bcba25696d88db69745fd2ae25b9869b667f9))
