# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0](https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.3.0...v0.4.0) (2026-12-25)


### Features

* **spec-design:** add a greenfield path for projects without a look ([44ed157](https://github.com/elmerjacobo97/spec-flow-skills/commit/44ed157bc10932c97fa77aa79ff92c7cbf97904e))
* **spec-design:** add designer skill for specs with screens ([90a9333](https://github.com/elmerjacobo97/spec-flow-skills/commit/90a93334598af2866cba4355de942986e11b05ed))
* **spec-design:** decide how every interactive part is operated ([ac3a35d](https://github.com/elmerjacobo97/spec-flow-skills/commit/ac3a35d96f3742f7f96642d4df63e0ea4d6db084))
* **spec-design:** show unknown facts as placeholders in prototypes ([ec13dd7](https://github.com/elmerjacobo97/spec-flow-skills/commit/ec13dd7cd6f653ad46aee1e8b4524ceb4e577bea))
* **spec-impl:** suggest spec-ui-review for specs with screens ([a4db9db](https://github.com/elmerjacobo97/spec-flow-skills/commit/a4db9db168c33903a127b7104a96d2a91591fbf1))
* **spec-init:** add project foundation skill ([bbfd362](https://github.com/elmerjacobo97/spec-flow-skills/commit/bbfd3624b2c6767fc301990dc4a01231d74b000b))
* **spec-init:** keep AGENTS.md as the single memory file ([1f6d408](https://github.com/elmerjacobo97/spec-flow-skills/commit/1f6d408ef2dd63a7782e49accddb3b6b649ecbe0))
* **spec-qa:** add black-box acceptance testing skill ([5a4671f](https://github.com/elmerjacobo97/spec-flow-skills/commit/5a4671f282e4e37229f2e51dfc0aa2f7c9ab30e1))
* **spec-qa:** end the report with a recommendation and ready-to-copy steps ([087b078](https://github.com/elmerjacobo97/spec-flow-skills/commit/087b0786789fea458a64f039fce479b5041bebcd))
* **spec-ui-review:** add visual and interaction review in a real browser ([417e101](https://github.com/elmerjacobo97/spec-flow-skills/commit/417e1016e7e5bf2b73961d997ff487bc01e726a0))
* **spec-ui-review:** end the report with a recommendation and ready-to-copy steps ([ee12f05](https://github.com/elmerjacobo97/spec-flow-skills/commit/ee12f05370476fb002482cd03c08cb38ea789246))
* **spec-verify:** add security baseline to Axis 2 standards ([9effc7d](https://github.com/elmerjacobo97/spec-flow-skills/commit/9effc7dfcf28e0444200148e2b3b9e97339e1932))
* **spec-verify:** end the audit with a recommendation and ready-to-copy steps ([5645883](https://github.com/elmerjacobo97/spec-flow-skills/commit/56458839252a1213e26a2f8f3fad6082816e3486))
* **spec-verify:** run the audit in a forked subagent ([3736566](https://github.com/elmerjacobo97/spec-flow-skills/commit/3736566110eeb913634eaf759dd4d7edf4b06f93))
* **spec:** add Interface section and dependency checks ([8288621](https://github.com/elmerjacobo97/spec-flow-skills/commit/82886219984788956a2a06aab12095a5a5339144))
* **spec:** suggest /spec-init when project rules are missing ([fdcd9f7](https://github.com/elmerjacobo97/spec-flow-skills/commit/fdcd9f7532b3d37c53a2b071090ff578aaf816b5))
* wire spec-design and spec-qa into the spec chain ([451c703](https://github.com/elmerjacobo97/spec-flow-skills/commit/451c7032f4d37e5c1d9cef9022d034fc5dc668d5))


### Bug Fixes

* edit the imported memory file when the first hit is a pointer ([5f4fe96](https://github.com/elmerjacobo97/spec-flow-skills/commit/5f4fe96d870f8732e6b135cd19d3035f72b7aec7))
* say when to run spec-impl instead of pasting a fix block ([9cb1437](https://github.com/elmerjacobo97/spec-flow-skills/commit/9cb1437384ecfcee5ca1ecd8b420c822b105bc5e))
* **spec-init:** keep coding standards in docs/ and add a file naming rule ([cb40c9b](https://github.com/elmerjacobo97/spec-flow-skills/commit/cb40c9b807e343534daa2720b19a2c684359c285))
* **spec-ui-review:** never start dev servers or take ports ([c03911e](https://github.com/elmerjacobo97/spec-flow-skills/commit/c03911e6adffb5511feef0fe672626557bfd836e))
* **spec:** use the spec's language for header labels in a new repo ([0c67e58](https://github.com/elmerjacobo97/spec-flow-skills/commit/0c67e58af3ff8064edf9c77b8dde8d6e55c065c1))

## [0.3.0](https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.2.0...v0.3.0) (2026-12-11)


### Features

* extract spec close flow into /spec-close skill ([e058998](https://github.com/elmerjacobo97/spec-flow-skills/commit/e058998d7a29f025b64541eece75ab9171e6b74f))
* **spec-close:** auto-include the spec's own files in the close commit ([006b639](https://github.com/elmerjacobo97/spec-flow-skills/commit/006b6393833acd2471a4abd307cc13c1ca0d24fb))
* **spec-close:** sync project memory on close ([fe7cb87](https://github.com/elmerjacobo97/spec-flow-skills/commit/fe7cb874e1e312af6f194c7dff831d1b52f7634e))
* **spec-edit:** add in-place spec revision skill ([3dfb035](https://github.com/elmerjacobo97/spec-flow-skills/commit/3dfb0355c60d020901e8d5085edf6dea466facbb))
* **spec-impl:** accept the close-spec request in any language ([2dfaed8](https://github.com/elmerjacobo97/spec-flow-skills/commit/2dfaed867a7b25310e1b3692a2e0b2ff5b95473f))
* **spec-impl:** add CloseMode (local vs MR flow) and post-merge cleanup ([72dc6ba](https://github.com/elmerjacobo97/spec-flow-skills/commit/72dc6ba56b39559933c15d742e3a282f540b700b))
* **spec-impl:** close the spec on request (state, commit, merge, delete branch) ([f28f623](https://github.com/elmerjacobo97/spec-flow-skills/commit/f28f623e0abe4688cd0559c7f0efa650ed0e5284))
* **spec-impl:** implement group by group with in-spec checkboxes and --one-shot ([c54cbbc](https://github.com/elmerjacobo97/spec-flow-skills/commit/c54cbbc23681e7b414a1364c3db19682e11421a1))
* **spec-impl:** keep existing work branch when running in ticket flow ([49a9b7b](https://github.com/elmerjacobo97/spec-flow-skills/commit/49a9b7b8b32386fa5165b1981a40d989f8bb8467))
* **spec-impl:** project branch convention, natural pacing, scope-stop rule and agnostic close ([2375bad](https://github.com/elmerjacobo97/spec-flow-skills/commit/2375bad9159f7340b514216d447eeb4efb821c37))
* **spec-verify,spec-status,spec-explore:** add auxiliary audit, board, and explore skills ([c41a9d0](https://github.com/elmerjacobo97/spec-flow-skills/commit/c41a9d04c1c3cf94068fc30621e5b3aad36f790e))
* **spec:** clearer questions, plain-chat options, edge-case criteria and pre-save check ([33b6e09](https://github.com/elmerjacobo97/spec-flow-skills/commit/33b6e097496145c9a7d6eabef925ff8b9d88b771))
* **spec:** use the selection tool only for decision questions ([e87be30](https://github.com/elmerjacobo97/spec-flow-skills/commit/e87be3095a1cf4e1e73c04cd97c308d3353f8f2c))


### Bug Fixes

* **spec-verify:** make frontmatter valid YAML so skills.sh can index it ([1c82050](https://github.com/elmerjacobo97/spec-flow-skills/commit/1c8205004ff64f1e2fb50b7043a1fbec426c7e80))
* **spec:** label grouped questions with letters to avoid ambiguous numbering ([f85559f](https://github.com/elmerjacobo97/spec-flow-skills/commit/f85559f05394b105c5c7176ac6725af6fc1acd80))

## [0.2.0](https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.1.2...v0.2.0) (2026-06-29)


### Features

* **spec:** introduce AutoCreateBranch configuration for branch management ([1273a5c](https://github.com/elmerjacobo97/spec-flow-skills/commit/1273a5c1a152711f024c0afc336c2cb2a3b019cd))

## [0.1.2](https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.1.1...v0.1.2) (2026-06-26)


### Bug Fixes

* **spec:** improve metadata formatting in spec template ([96e4c64](https://github.com/elmerjacobo97/spec-flow-skills/commit/96e4c64f04c8992260fe1e24c96fc05a9981d47e))

## [0.1.1](https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.1.0...v0.1.1) (2026-05-23)


### Bug Fixes

* remove shell command directives to pass Gen Agent Trust Hub audit ([b5d4402](https://github.com/elmerjacobo97/spec-flow-skills/commit/b5d4402e3ffe6305971104882487192d0e603a53))
* remove shell injection vector in spec-impl Phase 2 ([b946f46](https://github.com/elmerjacobo97/spec-flow-skills/commit/b946f46f752e71a74c85080a85ce20c478d8df99))
* **spec:** stop after saving spec and point to /spec-impl ([1cbde98](https://github.com/elmerjacobo97/spec-flow-skills/commit/1cbde987627171305411d2be20ff0caad2739c20))
* use single quotes for argument-hint in spec SKILL.md ([7f6252a](https://github.com/elmerjacobo97/spec-flow-skills/commit/7f6252a5f16a05cc4b4469366697aaf892809f23))

## [Unreleased]

## [0.1.0] - 2026-05-07

### Added

- `/spec` skill — guides Claude through a four-phase spec authoring workflow (context → clarification → section-by-section drafting → save). Writes specs to `specs/NN-slug.md` with status `Draft`.
- `/spec-impl` skill — validates spec status is `Approved`, creates a dedicated git branch (`spec-NN-slug`), and implements the spec step by step with diff pauses between each step.
- `scripts/link-skills.sh` — symlinks all skills into `~/.claude/skills/` for local development.
- `scripts/install-to-agent.sh` — translates skills for Cursor, Codex, and Antigravity agents.
- `scripts/list-skills.sh` — lists all available skills.

[Unreleased]: https://github.com/elmerjacobo97/spec-flow-skills/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/elmerjacobo97/spec-flow-skills/releases/tag/v0.1.0
