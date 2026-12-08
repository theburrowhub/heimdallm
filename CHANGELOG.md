# Changelog

> **Note:** Versions 0.1.0–0.1.3 were originally published under [`theburrowhub/heimdallr-docker`](https://github.com/theburrowhub/heimdallr-docker) (now archived). The project was unified into this repository and renamed to Heimdallm in v0.1.1.

## Unreleased

### Upgrade Notes

* **issues:** issue classification now follows the state-machine order `skip > blocked > review_only > refinement > develop > default_action`. If a repo intentionally double-labels issues with triage/review and develop labels, the earlier stage now wins so Heimdallm does not skip triage or refinement during promotion.
* **issues:** `auto_promote_triage` defaults on only when `refinement_labels` is configured. Repos without a refinement target keep their previous review-only behavior; set `auto_promote_triage = false` explicitly to keep refinement manual even when refinement labels exist.
* **pipeline (PR reviews):** a push (new HEAD SHA) on a previously-reviewed PR no longer triggers an automatic re-review on its own. Heimdallm now requires an explicit `review_requested` event for the bot — i.e. someone (or some automation) pressing "Re-request review" — newer than the previous review's `CreatedAt`. The SHA-unchanged dedup (#322 Bug 5) and this SHA-changed gate now share the same predicate, so the contract is "review iff explicitly re-requested" regardless of whether the commit changed. Workflows that relied on push-triggered re-reviews — typically repos with "Dismiss stale reviews on push" or CODEOWNERS auto-request workflows that auto-re-added the bot to `requested_reviewers` — must now explicitly re-request the review (manually in the UI, or via a GitHub Action calling `gh pr edit --add-reviewer`). Skipped pushes surface as a `review_skipped` SSE with reason `no_rereview_request` (distinct from `sha_unchanged`) so dashboards can tell the two cases apart. Closes #509.

## [0.10.12](https://github.com/theburrowhub/heimdallm/compare/v0.10.11...v0.10.12) (2026-12-08)


### Bug Fixes

* **executor:** parse the review, not the first JSON object in the prose ([#932](https://github.com/theburrowhub/heimdallm/issues/932)) ([3eb6a62](https://github.com/theburrowhub/heimdallm/commit/3eb6a6285aa2530d4b9a90986340a5cc299df20b))

## [0.10.11](https://github.com/theburrowhub/heimdallm/compare/v0.10.10...v0.10.11) (2026-12-02)


### Bug Fixes

* **daemon:** let "Enable monitoring for this org" stick ([#930](https://github.com/theburrowhub/heimdallm/issues/930)) ([a0a7733](https://github.com/theburrowhub/heimdallm/commit/a0a77331d136d4470c7d0149837ffd4ed7559d98))

## [0.10.10](https://github.com/theburrowhub/heimdallm/compare/v0.10.9...v0.10.10) (2026-11-26)


### Features

* **gui:** give empty board lanes less room and spread busy lanes over columns ([#924](https://github.com/theburrowhub/heimdallm/issues/924)) ([10aa81f](https://github.com/theburrowhub/heimdallm/commit/10aa81f271cd9a788d289620e691ecb4e9e90f10))

## [0.10.9](https://github.com/theburrowhub/heimdallm/compare/v0.10.8...v0.10.9) (2026-11-26)


### Features

* **gui:** Activity as a board with one sidebar ([#921](https://github.com/theburrowhub/heimdallm/issues/921)) ([aabb2d5](https://github.com/theburrowhub/heimdallm/commit/aabb2d54dfb940153658d2aaddf1231a3dfbd6e7))

## [0.10.8](https://github.com/theburrowhub/heimdallm/compare/v0.10.7...v0.10.8) (2026-11-19)


### Features

* **gui:** Activity as an inbox with buckets, compact list and review preview ([#912](https://github.com/theburrowhub/heimdallm/issues/912)) ([299a304](https://github.com/theburrowhub/heimdallm/commit/299a304e65523dc9f461c1a41970a616d59dfe8c))
* **gui:** keyboard navigation and a daemon card in the Activity inbox ([#914](https://github.com/theburrowhub/heimdallm/issues/914)) ([84d548c](https://github.com/theburrowhub/heimdallm/commit/84d548c9709b728c118a7a1b87b2a2d8f613a377))
* **gui:** Your PRs row in the inbox and the app navigation as a source list ([#916](https://github.com/theburrowhub/heimdallm/issues/916)) ([9c3a8ac](https://github.com/theburrowhub/heimdallm/commit/9c3a8acaefbb3930175cedc8287b5a9f5da5ccf6))

## [0.10.7](https://github.com/theburrowhub/heimdallm/compare/v0.10.6...v0.10.7) (2026-11-19)


### Features

* **gui:** native desktop chrome (seamless macOS title bar, flat app bar) ([#903](https://github.com/theburrowhub/heimdallm/issues/903)) ([12e70c7](https://github.com/theburrowhub/heimdallm/commit/12e70c7c9af359284ef3b76b62788636eafed57a))
* **gui:** PR detail as a review workspace ([#905](https://github.com/theburrowhub/heimdallm/issues/905)) ([784d88e](https://github.com/theburrowhub/heimdallm/commit/784d88eb120d1674f5ae307e94343a869fd9f877))
* **gui:** show on each review whether it reached GitHub ([#901](https://github.com/theburrowhub/heimdallm/issues/901)) ([ea814e7](https://github.com/theburrowhub/heimdallm/commit/ea814e70c9ceeef082f364f53cc62dfdc9c5456b))


### Bug Fixes

* **executor:** reject agent answers that are not a review ([#891](https://github.com/theburrowhub/heimdallm/issues/891)) ([775122b](https://github.com/theburrowhub/heimdallm/commit/775122b71de419c0e781d55a27aba7c3b37cb438))
* **executor:** retry a review that ran out of the token-saving turn cap when claude exits 1 ([#909](https://github.com/theburrowhub/heimdallm/issues/909)) ([6e78e0e](https://github.com/theburrowhub/heimdallm/commit/6e78e0eb43f34cffd9bb093732108d943a064898))
* **executor:** truncate oversized diffs on line boundaries and name the files cut ([#893](https://github.com/theburrowhub/heimdallm/issues/893)) ([53fe2a1](https://github.com/theburrowhub/heimdallm/commit/53fe2a1c1b04b2b5c5fa6f53478cd08e7a2052cc))
* **pipeline:** tell the review agent its checkout may not contain the PR ([#896](https://github.com/theburrowhub/heimdallm/issues/896)) ([e4fc083](https://github.com/theburrowhub/heimdallm/commit/e4fc083db31bf93434e1e2677b212d65b0833788))
* report failing GitHub polls in /health and heimdallm-cli status ([#898](https://github.com/theburrowhub/heimdallm/issues/898)) ([11ae297](https://github.com/theburrowhub/heimdallm/commit/11ae297882b1032f8ad6b5e4546c844268a566de))

## [0.10.6](https://github.com/theburrowhub/heimdallm/compare/v0.10.5...v0.10.6) (2026-11-12)


### Features

* exempt GitHub teams from the never-approve gate and autocomplete the exempt list ([#888](https://github.com/theburrowhub/heimdallm/issues/888)) ([143c840](https://github.com/theburrowhub/heimdallm/commit/143c840b80e76c66f835f7afcc996c497b1b556a))

## [0.10.5](https://github.com/theburrowhub/heimdallm/compare/v0.10.4...v0.10.5) (2026-11-12)


### Features

* **app:** render agent settings from schemas and edit custom agents ([#875](https://github.com/theburrowhub/heimdallm/issues/875)) ([d2c53e0](https://github.com/theburrowhub/heimdallm/commit/d2c53e0a7fc673fa838fc114289cf82c79739c89))
* **cli:** schema-driven agent settings and a custom agent wizard ([#877](https://github.com/theburrowhub/heimdallm/issues/877)) ([b95b97a](https://github.com/theburrowhub/heimdallm/commit/b95b97a4da60ce389b63dd8d38bffb90b49a0b19))
* **compat:** daemon API version and per-component compatibility matrix ([#874](https://github.com/theburrowhub/heimdallm/issues/874)) ([bbcb2b4](https://github.com/theburrowhub/heimdallm/commit/bbcb2b4d9ad1be1fa44ed957b8a2313a2bcfa83b))
* **daemon:** schema-driven agent options and custom CLI agents ([#873](https://github.com/theburrowhub/heimdallm/issues/873)) ([20ad82e](https://github.com/theburrowhub/heimdallm/commit/20ad82edc183c2bf7064dc25602c44d1f9fea685))
* exempt listed PR authors from the never-approve gate ([#884](https://github.com/theburrowhub/heimdallm/issues/884)) ([6ba6784](https://github.com/theburrowhub/heimdallm/commit/6ba67844ea18e8b9df6f6d312b7309198ddd2a67))
* **release:** per-component releases next to the unified installer ([#872](https://github.com/theburrowhub/heimdallm/issues/872)) ([5c6a52f](https://github.com/theburrowhub/heimdallm/commit/5c6a52f2d32aa82852262a43fb902915b08dd818))


### Bug Fixes

* **cli:** apply the daemon's custom schema rules in ValidateCustom ([#881](https://github.com/theburrowhub/heimdallm/issues/881)) ([0ad5408](https://github.com/theburrowhub/heimdallm/commit/0ad54081e5911115271156a3c3a80a7c1b8c0537))
* **daemon:** deny interpreter names that end in letters or trailing dots ([#879](https://github.com/theburrowhub/heimdallm/issues/879)) ([46d5738](https://github.com/theburrowhub/heimdallm/commit/46d5738464784374093aa4b7b1d42cf585af586e))

## [0.10.4](https://github.com/theburrowhub/heimdallm/compare/v0.10.3...v0.10.4) (2026-10-19)


### Features

* **github:** batched GraphQL executor and persistent ETag/diff caches ([#865](https://github.com/theburrowhub/heimdallm/issues/865)) ([12afd99](https://github.com/theburrowhub/heimdallm/commit/12afd99e06dd658ed80788816b0f5faeebb95552))

## [0.10.3](https://github.com/theburrowhub/heimdallm/compare/v0.10.2...v0.10.3) (2026-10-14)


### Features

* agent autodiscovery, Copilot and Cursor CLI reviews, agent catalog ([#841](https://github.com/theburrowhub/heimdallm/issues/841)) ([a508130](https://github.com/theburrowhub/heimdallm/commit/a50813035da98c9312e8217fda2e085bc8209e77))
* OpenRouter review agent with Heimdallm's own review harness ([#843](https://github.com/theburrowhub/heimdallm/issues/843)) ([1b75bb9](https://github.com/theburrowhub/heimdallm/commit/1b75bb964a7b36065eccaf1436da3659a2965741))
* review flows as decision graphs with a visual editor and an AI assistant ([#862](https://github.com/theburrowhub/heimdallm/issues/862)) ([4a7d0d6](https://github.com/theburrowhub/heimdallm/commit/4a7d0d6cacb69f05a078e9e13e6a1fe112250566))
* review flows that pick the agent by schedule and remaining quota ([#845](https://github.com/theburrowhub/heimdallm/issues/845)) ([77f9747](https://github.com/theburrowhub/heimdallm/commit/77f97470134da46e8a3d8c1cd42f7afdfdcbfdb3))
* review limits per minute, hour and day ([#837](https://github.com/theburrowhub/heimdallm/issues/837)) ([8539924](https://github.com/theburrowhub/heimdallm/commit/8539924389e6815eeb765b24a9aa0c2d31486a2d))
* token-saving measures and per-review token usage ([#839](https://github.com/theburrowhub/heimdallm/issues/839)) ([8128839](https://github.com/theburrowhub/heimdallm/commit/81288397a3bf77542c2f3504f3e4ed14ed41ea65))


### Bug Fixes

* keep agent usage current and show every Claude window and credit ([#859](https://github.com/theburrowhub/heimdallm/issues/859)) ([343ca46](https://github.com/theburrowhub/heimdallm/commit/343ca468a567f2affd811fd783e8ee73a37c9bf1))
* make the OpenRouter model a required pick from the live list ([#857](https://github.com/theburrowhub/heimdallm/issues/857)) ([75bc4f1](https://github.com/theburrowhub/heimdallm/commit/75bc4f1acf5e954b44950f5ca6b56d2301baee2e))
* open the right section from every sidebar rail entry ([#853](https://github.com/theburrowhub/heimdallm/issues/853)) ([0b02cda](https://github.com/theburrowhub/heimdallm/commit/0b02cda86781f4936a297fa3da51c8ec0987ffed))
* parse agent JSON with raw newlines and fall back on any agent failure ([#855](https://github.com/theburrowhub/heimdallm/issues/855)) ([7343591](https://github.com/theburrowhub/heimdallm/commit/734359180653bc17c7e94f1416636005dcb9fe17))
* resolve the residual review findings from [#849](https://github.com/theburrowhub/heimdallm/issues/849) ([#850](https://github.com/theburrowhub/heimdallm/issues/850)) ([227b23d](https://github.com/theburrowhub/heimdallm/commit/227b23d0d82210ebd5aeb077eab5a69e3a07f8fb))
* stop re-evaluating PRs that have no re-review request ([#835](https://github.com/theburrowhub/heimdallm/issues/835)) ([b0a4733](https://github.com/theburrowhub/heimdallm/commit/b0a47336426101f4cd909cf41b9e32b58a3dfa7b)), closes [#834](https://github.com/theburrowhub/heimdallm/issues/834)

## [0.10.2](https://github.com/theburrowhub/heimdallm/compare/v0.10.1...v0.10.2) (2026-10-06)


### Features

* notification mode setting (sound / silent / off) ([#832](https://github.com/theburrowhub/heimdallm/issues/832)) ([6a3cf3d](https://github.com/theburrowhub/heimdallm/commit/6a3cf3d674fb0456eff2506d4f469d7dc52ab609))

## [0.10.1](https://github.com/theburrowhub/heimdallm/compare/v0.10.0...v0.10.1) (2026-10-05)


### Features

* support excluding an entire organization from monitoring ([#829](https://github.com/theburrowhub/heimdallm/issues/829)) ([dbdafe1](https://github.com/theburrowhub/heimdallm/commit/dbdafe1dcdd64900f43588b8138340779e08578d))

## [0.10.0](https://github.com/theburrowhub/heimdallm/compare/v0.9.1...v0.10.0) (2026-10-02)


### Features

* My PRs watch, prune merged PRs and sidebar toggle in the rail ([#825](https://github.com/theburrowhub/heimdallm/issues/825)) ([c7d380a](https://github.com/theburrowhub/heimdallm/commit/c7d380abfb21d2fd170a0e5f781109b0432ce9da))


### Miscellaneous

* release 0.10.0 ([#827](https://github.com/theburrowhub/heimdallm/issues/827)) ([73be193](https://github.com/theburrowhub/heimdallm/commit/73be1933b1374bc67a9dafb4bfdff9ee6bb2f892))

## [0.9.1](https://github.com/theburrowhub/heimdallm/compare/v0.9.0...v0.9.1) (2026-09-28)


### Features

* **review:** request changes instead of commenting when findings meet the never-approve threshold ([#820](https://github.com/theburrowhub/heimdallm/issues/820)) ([bddd8e8](https://github.com/theburrowhub/heimdallm/commit/bddd8e8ff6f503d00f75498ae114c6271db53c78)), closes [#819](https://github.com/theburrowhub/heimdallm/issues/819)

## [0.9.0](https://github.com/theburrowhub/heimdallm/compare/v0.8.27...v0.9.0) (2026-09-24)


### ⚠ BREAKING CHANGES

* the issue pipelines, autonomous mode and their HTTP API, SSE events and configuration keys are removed.

### Features

* make Heimdallm a PR review agent only ([#816](https://github.com/theburrowhub/heimdallm/issues/816)) ([15ae11c](https://github.com/theburrowhub/heimdallm/commit/15ae11ca559c7a03305552c89cbbc5822340fdd5))

## [0.8.27](https://github.com/theburrowhub/heimdallm/compare/v0.8.26...v0.8.27) (2026-09-21)


### Features

* **gui:** unify toolbars and list/grid rows onto the design system ([#813](https://github.com/theburrowhub/heimdallm/issues/813)) ([a05bcb8](https://github.com/theburrowhub/heimdallm/commit/a05bcb86e4efe52a189cf20af73cde20d628be0d))

## [0.8.26](https://github.com/theburrowhub/heimdallm/compare/v0.8.25...v0.8.26) (2026-09-18)


### Features

* **gui:** add Mix design system foundation and migrate shared components ([#802](https://github.com/theburrowhub/heimdallm/issues/802)) ([38e0c07](https://github.com/theburrowhub/heimdallm/commit/38e0c0735fd037e8d3f5ce89a6433a492bbce834))
* **gui:** migrate Activity, Issues, Merge tracking and Stats to Mix ([#804](https://github.com/theburrowhub/heimdallm/issues/804)) ([8787540](https://github.com/theburrowhub/heimdallm/commit/8787540327c45b618abbeda643e860650ba7c64e))
* **gui:** migrate Prompts and CLI Agents screens to Mix ([#806](https://github.com/theburrowhub/heimdallm/issues/806)) ([f6aaa77](https://github.com/theburrowhub/heimdallm/commit/f6aaa77172867c5e5c740b88e4d8c2d957513fd5))
* **gui:** migrate Repositories and Organizations to Mix ([#805](https://github.com/theburrowhub/heimdallm/issues/805)) ([b362d78](https://github.com/theburrowhub/heimdallm/commit/b362d780840f5c4bf4837409db43dc0952dc8083))
* **gui:** replace 9-tab dashboard with responsive navigation shell ([#803](https://github.com/theburrowhub/heimdallm/issues/803)) ([2f1e3d6](https://github.com/theburrowhub/heimdallm/commit/2f1e3d63ec7816a6a9ad66568fbf01d9991733ce))
* **gui:** restructure Settings screen with Mix design system ([#807](https://github.com/theburrowhub/heimdallm/issues/807)) ([37968cb](https://github.com/theburrowhub/heimdallm/commit/37968cb9c32bc76957509b6275be33509909e612))

## [0.8.25](https://github.com/theburrowhub/heimdallm/compare/v0.8.24...v0.8.25) (2026-09-15)


### Bug Fixes

* **cluster:** dispatch reviews by stable PR identity, not a rowid ([#801](https://github.com/theburrowhub/heimdallm/issues/801)) ([3464382](https://github.com/theburrowhub/heimdallm/commit/3464382be687d3ea8f86e4aa2155b93f7586a770)), closes [#800](https://github.com/theburrowhub/heimdallm/issues/800)


### Documentation

* bind_addr defaults to 127.0.0.1, not 0.0.0.0 ([#798](https://github.com/theburrowhub/heimdallm/issues/798)) ([4d56be9](https://github.com/theburrowhub/heimdallm/commit/4d56be940332d153102925047d7ef656a61f5a7f)), closes [#766](https://github.com/theburrowhub/heimdallm/issues/766)

## [0.8.24](https://github.com/theburrowhub/heimdallm/compare/v0.8.23...v0.8.24) (2026-09-11)


### Features

* **cluster:** discover instances on the local network via mDNS ([#769](https://github.com/theburrowhub/heimdallm/issues/769)) ([6531727](https://github.com/theburrowhub/heimdallm/commit/6531727319d063ac6862af7eff9c5cc2a14ba5a8))
* **lan:** mDNS advertise and browse over an injectable transport ([#771](https://github.com/theburrowhub/heimdallm/issues/771)) ([a0b2fef](https://github.com/theburrowhub/heimdallm/commit/a0b2fef8877fdcea854b0231c19196629d504c67)), closes [#766](https://github.com/theburrowhub/heimdallm/issues/766)


### Documentation

* correct when a base_url hostname is re-resolved ([#797](https://github.com/theburrowhub/heimdallm/issues/797)) ([e2e720a](https://github.com/theburrowhub/heimdallm/commit/e2e720ae3531c4bcde90ba6f3c052b95eea6b811)), closes [#766](https://github.com/theburrowhub/heimdallm/issues/766)

## [0.8.23](https://github.com/theburrowhub/heimdallm/compare/v0.8.22...v0.8.23) (2026-09-10)


### Features

* **pipeline:** report the build version in the review footer ([#790](https://github.com/theburrowhub/heimdallm/issues/790)) ([4153c97](https://github.com/theburrowhub/heimdallm/commit/4153c971ba1d805b5eb0a18e4af20aff4a979e06))

## [0.8.22](https://github.com/theburrowhub/heimdallm/compare/v0.8.21...v0.8.22) (2026-09-09)


### Bug Fixes

* **app:** explain the real reason Linux updates are unavailable ([#787](https://github.com/theburrowhub/heimdallm/issues/787)) ([f73c542](https://github.com/theburrowhub/heimdallm/commit/f73c542f6d1c5ac7f469e867f8e977b5d88002a4))

## [0.8.21](https://github.com/theburrowhub/heimdallm/compare/v0.8.20...v0.8.21) (2026-09-09)


### Bug Fixes

* **cluster:** recognise pre-[#756](https://github.com/theburrowhub/heimdallm/issues/756) review bodies as Heimdallm's in the peer-review guard ([#783](https://github.com/theburrowhub/heimdallm/issues/783)) ([f5f1f94](https://github.com/theburrowhub/heimdallm/commit/f5f1f94cf9255167e2e4f7bce534416f66e7276d))
* **cluster:** say whose review covered the commit when a peer_published skip fires ([#784](https://github.com/theburrowhub/heimdallm/issues/784)) ([8bb3bbe](https://github.com/theburrowhub/heimdallm/commit/8bb3bbec6d6e87b950f8f7ff6d45ac85caebd973))

## [0.8.20](https://github.com/theburrowhub/heimdallm/compare/v0.8.19...v0.8.20) (2026-09-09)


### Bug Fixes

* **cluster:** scope the peer-review claim to the daemon's own GitHub login ([#779](https://github.com/theburrowhub/heimdallm/issues/779)) ([abff0c9](https://github.com/theburrowhub/heimdallm/commit/abff0c905ef7509abf5dce3a4919c3b6d684a8ef))

## [0.8.19](https://github.com/theburrowhub/heimdallm/compare/v0.8.18...v0.8.19) (2026-09-07)


### Bug Fixes

* **cluster:** reconcile a review's stored HEAD after GitHub reanchors it ([#774](https://github.com/theburrowhub/heimdallm/issues/774)) ([06ec3f1](https://github.com/theburrowhub/heimdallm/commit/06ec3f18488b512cc020c1ea2807f8062cacfdb4))

## [0.8.18](https://github.com/theburrowhub/heimdallm/compare/v0.8.17...v0.8.18) (2026-09-04)


### Bug Fixes

* **cluster:** stop a worker with no partition from reviewing everything ([#770](https://github.com/theburrowhub/heimdallm/issues/770)) ([da8a8b4](https://github.com/theburrowhub/heimdallm/commit/da8a8b42ef10d303c17772ef9d290e31b07ee9b8))
* **cluster:** stop an unreachable routed instance producing duplicate reviews ([#767](https://github.com/theburrowhub/heimdallm/issues/767)) ([56fcb57](https://github.com/theburrowhub/heimdallm/commit/56fcb57d9c1df159add577cd32e4fa07ddaf43ea)), closes [#765](https://github.com/theburrowhub/heimdallm/issues/765)
* **stats:** GitHub API limits card shows real usage instead of always-max ([#763](https://github.com/theburrowhub/heimdallm/issues/763)) ([b841a28](https://github.com/theburrowhub/heimdallm/commit/b841a281b39a889d6dd6b4433985939e3b7af5b3))

## [0.8.17](https://github.com/theburrowhub/heimdallm/compare/v0.8.16...v0.8.17) (2026-09-03)


### Bug Fixes

* **cluster:** stop dropping reviews, fix identity, unblock health probes ([#760](https://github.com/theburrowhub/heimdallm/issues/760)) ([0d05cda](https://github.com/theburrowhub/heimdallm/commit/0d05cda2407830b07bdc8d2e84aa199aec5b26ae))

## [0.8.16](https://github.com/theburrowhub/heimdallm/compare/v0.8.15...v0.8.16) (2026-09-03)


### Bug Fixes

* **cluster:** seal instance_id into config.toml on first cluster edit ([#758](https://github.com/theburrowhub/heimdallm/issues/758)) ([3de392d](https://github.com/theburrowhub/heimdallm/commit/3de392d5a51203b85844271e8439641e3b04fd31))

## [0.8.15](https://github.com/theburrowhub/heimdallm/compare/v0.8.14...v0.8.15) (2026-09-02)


### Bug Fixes

* **pipeline:** move review attribution from heading to footer ([#756](https://github.com/theburrowhub/heimdallm/issues/756)) ([4172a14](https://github.com/theburrowhub/heimdallm/commit/4172a14b94c2bcb5300a5b82bb614cdc747b08da))

## [0.8.14](https://github.com/theburrowhub/heimdallm/compare/v0.8.13...v0.8.14) (2026-09-02)


### Features

* **gui:** let a daemon become a cluster hub from the GUI ([#753](https://github.com/theburrowhub/heimdallm/issues/753)) ([0393f1d](https://github.com/theburrowhub/heimdallm/commit/0393f1d14e395bf4a371ccf7da148cf6bfcf3003))

## [0.8.13](https://github.com/theburrowhub/heimdallm/compare/v0.8.12...v0.8.13) (2026-09-02)


### Bug Fixes

* **gui:** add always-visible Instances tab ([#751](https://github.com/theburrowhub/heimdallm/issues/751)) ([87a81e3](https://github.com/theburrowhub/heimdallm/commit/87a81e34f7b4e726a99ba9ee1b78691b0632bf7a))

## [0.8.12](https://github.com/theburrowhub/heimdallm/compare/v0.8.11...v0.8.12) (2026-09-01)


### Features

* manage multiple Heimdallm instances from one GUI ([#749](https://github.com/theburrowhub/heimdallm/issues/749)) ([b26824c](https://github.com/theburrowhub/heimdallm/commit/b26824c88f8d821bcefdcea863f06188778045e2))

## [0.8.11](https://github.com/theburrowhub/heimdallm/compare/v0.8.10...v0.8.11) (2026-08-31)


### Bug Fixes

* **ci:** make daemon coverage deterministic ([#748](https://github.com/theburrowhub/heimdallm/issues/748)) ([0a931f3](https://github.com/theburrowhub/heimdallm/commit/0a931f3ea2be2fdbb8662b2ab51af47be68b9fc6))
* **gui:** expose merge tracking overrides by scope ([#747](https://github.com/theburrowhub/heimdallm/issues/747)) ([da6a45d](https://github.com/theburrowhub/heimdallm/commit/da6a45d19ddcd0cad868be1f9e42b9f0b15fee37))
* **macOS:** simplify updates to direct DMG replacement ([#746](https://github.com/theburrowhub/heimdallm/issues/746)) ([5469ef2](https://github.com/theburrowhub/heimdallm/commit/5469ef2b6987fa6a4530226f6735a2fc01abd4ab))
* **merge-tracking:** keep branch sync responsive ([#744](https://github.com/theburrowhub/heimdallm/issues/744)) ([40fdfff](https://github.com/theburrowhub/heimdallm/commit/40fdfff65f4b63b590cc8438afd0cf7d285fdb36))

## [0.8.10](https://github.com/theburrowhub/heimdallm/compare/v0.8.9...v0.8.10) (2026-08-30)


### Bug Fixes

* **merge-tracking:** make the feature usable ([#741](https://github.com/theburrowhub/heimdallm/issues/741)) ([debbd1c](https://github.com/theburrowhub/heimdallm/commit/debbd1c3d57b4fae4a42b8289eac199644532d63))

## [0.8.9](https://github.com/theburrowhub/heimdallm/compare/v0.8.8...v0.8.9) (2026-08-28)


### Features

* **merge-tracking:** track your own PRs and automate the path to merge ([#738](https://github.com/theburrowhub/heimdallm/issues/738)) ([c18e20f](https://github.com/theburrowhub/heimdallm/commit/c18e20fb2c44bd46c2f099f2207a533a2b95e9d1))

## [0.8.8](https://github.com/theburrowhub/heimdallm/compare/v0.8.7...v0.8.8) (2026-08-28)


### Bug Fixes

* keep GitHub API limits live ([#736](https://github.com/theburrowhub/heimdallm/issues/736)) ([8753a9b](https://github.com/theburrowhub/heimdallm/commit/8753a9ba32793e1f2ec4c7919c4576a7686ff00c))

## [0.8.7](https://github.com/theburrowhub/heimdallm/compare/v0.8.6...v0.8.7) (2026-08-28)


### Bug Fixes

* recover from missing activation socket directory ([#735](https://github.com/theburrowhub/heimdallm/issues/735)) ([9b67c14](https://github.com/theburrowhub/heimdallm/commit/9b67c1420c98d855a632b5afd085245ab22f817c))
* restore temporary static agent model selection after unsafe discovery ([e2d2e53](https://github.com/theburrowhub/heimdallm/commit/e2d2e530c2629b7024c89715e42a169d45a8515a))

## [0.8.6](https://github.com/theburrowhub/heimdallm/compare/v0.8.5...v0.8.6) (2026-08-27)


### Bug Fixes

* keep clean approvals concise ([#727](https://github.com/theburrowhub/heimdallm/issues/727)) ([5ccd4fb](https://github.com/theburrowhub/heimdallm/commit/5ccd4fb93328ceb2c86ebc7ce6defc5c5d8f4cfa))

## [0.8.5](https://github.com/theburrowhub/heimdallm/compare/v0.8.4...v0.8.5) (2026-08-26)


### Bug Fixes

* **breaker:** count only completed PR reviews ([#718](https://github.com/theburrowhub/heimdallm/issues/718)) ([125ee14](https://github.com/theburrowhub/heimdallm/commit/125ee14ba4de9b73a3ee2b48b80c1daac960d0a7))
* **ci:** allow complete draft release recovery ([#721](https://github.com/theburrowhub/heimdallm/issues/721)) ([836a5bc](https://github.com/theburrowhub/heimdallm/commit/836a5bc92f2d1edc584606bb72a2cb478dda8723))
* **ci:** bind release finalizer to repository ([#725](https://github.com/theburrowhub/heimdallm/issues/725)) ([5b35077](https://github.com/theburrowhub/heimdallm/commit/5b35077be8623b66d54981656f13f293a8acc99d))
* **ci:** pass lipo input before architecture checks ([#722](https://github.com/theburrowhub/heimdallm/issues/722)) ([3858005](https://github.com/theburrowhub/heimdallm/commit/38580054ef82224bb77a30ff58836439c05be1c2))
* **ci:** publish certificate-free macOS updates ([#723](https://github.com/theburrowhub/heimdallm/issues/723)) ([ee13ed0](https://github.com/theburrowhub/heimdallm/commit/ee13ed0b88a014447864692db62a8c5f9b62d35c))
* **ci:** use current tooling for draft recovery ([#724](https://github.com/theburrowhub/heimdallm/issues/724)) ([cbe067c](https://github.com/theburrowhub/heimdallm/commit/cbe067c079618ff12b72451d4e134211bc7caab4))
* **macos:** disable hardened runtime for ad-hoc releases ([#726](https://github.com/theburrowhub/heimdallm/issues/726)) ([bc01de3](https://github.com/theburrowhub/heimdallm/commit/bc01de3e716d1ff9be1a6caea7e20f8f5db2182c))
* make PR reviews visible and controllable ([#720](https://github.com/theburrowhub/heimdallm/issues/720)) ([b458755](https://github.com/theburrowhub/heimdallm/commit/b4587555682d137a9cc045e1d9352af90b4aaa2d))

## [0.8.4](https://github.com/theburrowhub/heimdallm/compare/v0.8.3...v0.8.4) (2026-08-23)


### Features

* **activity:** "ADD" — add a PR by GitHub link and review it now ([#603](https://github.com/theburrowhub/heimdallm/issues/603)) ([8ccc903](https://github.com/theburrowhub/heimdallm/commit/8ccc9031cd68cf5240779b6e77d4fb80c9c8f8b0))
* add integrated cross-platform auto-updates ([#704](https://github.com/theburrowhub/heimdallm/issues/704)) ([75cebfd](https://github.com/theburrowhub/heimdallm/commit/75cebfd55162a1a1143354120b5cd343b4cd369e))


### Bug Fixes

* **daemon:** enforce a single supervised lifecycle ([#700](https://github.com/theburrowhub/heimdallm/issues/700)) ([613a16e](https://github.com/theburrowhub/heimdallm/commit/613a16e706057072ac4f8705e703851e96e215f2))
* keep GUI-daemon streams connected ([#705](https://github.com/theburrowhub/heimdallm/issues/705)) ([db35fa9](https://github.com/theburrowhub/heimdallm/commit/db35fa9e54c61b66e4a9d6cb171649cab66365df))
* reduce PR ingestion latency ([#706](https://github.com/theburrowhub/heimdallm/issues/706)) ([efd9adc](https://github.com/theburrowhub/heimdallm/commit/efd9adc7a6fb1ea9246ea6f4a919a6875990a38b))

## [0.8.3](https://github.com/theburrowhub/heimdallm/compare/v0.8.2...v0.8.3) (2026-08-13)


### Bug Fixes

* **executor:** extract JSON with a balanced object scan ([#698](https://github.com/theburrowhub/heimdallm/issues/698)) ([203af11](https://github.com/theburrowhub/heimdallm/commit/203af118c8e91f24d0264b2f2ef9f270247ef6d2))

## [0.8.2](https://github.com/theburrowhub/heimdallm/compare/v0.8.1...v0.8.2) (2026-08-07)


### Bug Fixes

* **repoctx:** reject non-git review workdirs ([#696](https://github.com/theburrowhub/heimdallm/issues/696)) ([4e5a17c](https://github.com/theburrowhub/heimdallm/commit/4e5a17c6c513382cf9bf9546e031b6533510d37f)), closes [#695](https://github.com/theburrowhub/heimdallm/issues/695)

## [0.8.1](https://github.com/theburrowhub/heimdallm/compare/v0.8.0...v0.8.1) (2026-08-05)


### Bug Fixes

* **breaker:** count review runs, not published reviews ([#668](https://github.com/theburrowhub/heimdallm/issues/668)) ([17215c0](https://github.com/theburrowhub/heimdallm/commit/17215c0d797dea4a9d8e74fca43e71639112bee8))
* **daemon:** kill git's process group on timeout and reap orphans in PID 1 ([#667](https://github.com/theburrowhub/heimdallm/issues/667)) ([4a9f8bf](https://github.com/theburrowhub/heimdallm/commit/4a9f8bf916b80d8139f89a5bb98111df05a656dc))
* **pipeline:** re-check HEAD SHA before publishing a review ([#666](https://github.com/theburrowhub/heimdallm/issues/666)) ([d664aa8](https://github.com/theburrowhub/heimdallm/commit/d664aa871bd3ff39db40b1f221c23ea49eec9f41))

## [0.8.0](https://github.com/theburrowhub/heimdallm/compare/v0.7.13...v0.8.0) (2026-08-03)


### ⚠ BREAKING CHANGES

* with never_approve_with_issues on and never_approve_min_severity unset, reviews whose findings are all low-severity now publish as APPROVE instead of COMMENT. Set never_approve_min_severity = "low" to keep the previous behaviour.

### Features

* expose never-approve severity threshold in the UI, default it to medium ([#658](https://github.com/theburrowhub/heimdallm/issues/658)) ([5ebe9c4](https://github.com/theburrowhub/heimdallm/commit/5ebe9c49d94c271ef03209dd07b2f6462a272d6a))

## [0.7.13](https://github.com/theburrowhub/heimdallm/compare/v0.7.12...v0.7.13) (2026-08-03)


### Bug Fixes

* **review:** keep tier3 on repoctx, give codex a workspace, kill process groups ([#656](https://github.com/theburrowhub/heimdallm/issues/656)) ([2b9eb0a](https://github.com/theburrowhub/heimdallm/commit/2b9eb0aa8817416e924e04a74515f8de21e9ee21))

## [0.7.12](https://github.com/theburrowhub/heimdallm/compare/v0.7.11...v0.7.12) (2026-07-31)


### Features

* **daemon:** GitHub API efficiency — ETag, aggregated search, GH-aware throttle, adaptive polling, GraphQL ([#651](https://github.com/theburrowhub/heimdallm/issues/651)) ([356c66c](https://github.com/theburrowhub/heimdallm/commit/356c66cd0c18bf19b6c74ae94573867113d640f0))

## [0.7.11](https://github.com/theburrowhub/heimdallm/compare/v0.7.10...v0.7.11) (2026-07-31)


### Bug Fixes

* **build:** stamp daemon version into binaries (closes [#645](https://github.com/theburrowhub/heimdallm/issues/645)) ([#648](https://github.com/theburrowhub/heimdallm/issues/648)) ([25d10c4](https://github.com/theburrowhub/heimdallm/commit/25d10c47d2730538cc387b490b17a81b7eb22e00))

## [0.7.10](https://github.com/theburrowhub/heimdallm/compare/v0.7.9...v0.7.10) (2026-07-31)


### Bug Fixes

* **executor:** resolve AI CLIs from well-known installer directories ([#644](https://github.com/theburrowhub/heimdallm/issues/644)) ([a37c140](https://github.com/theburrowhub/heimdallm/commit/a37c140daacc8e64e319e2448be22e62db6fbd46))
* **security:** enforce AI execution policy at subprocess boundary ([#640](https://github.com/theburrowhub/heimdallm/issues/640)) ([3296bea](https://github.com/theburrowhub/heimdallm/commit/3296bea36fc68f1a972fea4d9f21b7c34a84b057))
* **server:** serve the daemon's own log when the LaunchAgent log is absent or stale ([a37c140](https://github.com/theburrowhub/heimdallm/commit/a37c140daacc8e64e319e2448be22e62db6fbd46)), closes [#643](https://github.com/theburrowhub/heimdallm/issues/643)
* **test:** isolate Compose integration runs from production volumes ([#638](https://github.com/theburrowhub/heimdallm/issues/638)) ([82bf2b5](https://github.com/theburrowhub/heimdallm/commit/82bf2b5d6e43779edf6475d5de7bddffe0bf714b))
* **web:** include shared Flutter assets in the production Docker build ([#639](https://github.com/theburrowhub/heimdallm/issues/639)) ([695ed5e](https://github.com/theburrowhub/heimdallm/commit/695ed5e6300ac1636356829896b07f28647aaf14))

## [0.7.9](https://github.com/theburrowhub/heimdallm/compare/v0.7.8...v0.7.9) (2026-07-29)


### Bug Fixes

* launch installed macOS bundle by exact path ([#636](https://github.com/theburrowhub/heimdallm/issues/636)) ([62663c9](https://github.com/theburrowhub/heimdallm/commit/62663c96a4a6ca725827a240d68a6df60899685b))

## [0.7.8](https://github.com/theburrowhub/heimdallm/compare/v0.7.7...v0.7.8) (2026-07-29)


### Features

* **makefile:** add macOS install and uninstall targets ([#635](https://github.com/theburrowhub/heimdallm/issues/635)) ([858a802](https://github.com/theburrowhub/heimdallm/commit/858a8026ada67453c35ea92d219876410c654c32))
* **review:** clearer never-approve downgrade note + min-severity threshold (closes [#597](https://github.com/theburrowhub/heimdallm/issues/597)) ([#602](https://github.com/theburrowhub/heimdallm/issues/602)) ([4b6704e](https://github.com/theburrowhub/heimdallm/commit/4b6704ed37c0247668b6be21c94504ef768e98d8))


### Bug Fixes

* **pipeline:** manual "Re-review" button now forces a re-review ([#601](https://github.com/theburrowhub/heimdallm/issues/601)) ([9fe0e89](https://github.com/theburrowhub/heimdallm/commit/9fe0e89b731117ae1b03207c50d9f7d3dae24ccc))
* prevent automatic reviews for non-monitored repositories ([#598](https://github.com/theburrowhub/heimdallm/issues/598)) ([46dafc5](https://github.com/theburrowhub/heimdallm/commit/46dafc5639be647d8502fdf7988a7b3769d096f5))

## [0.7.7](https://github.com/theburrowhub/heimdallm/compare/v0.7.6...v0.7.7) (2026-07-10)


### Bug Fixes

* restore macOS entitlements in local package + stop false "Server unavailable" ([#594](https://github.com/theburrowhub/heimdallm/issues/594)) ([280550a](https://github.com/theburrowhub/heimdallm/commit/280550a982e208d073e3b3188f6b73db2895a0ef))

## [0.7.6](https://github.com/theburrowhub/heimdallm/compare/v0.7.5...v0.7.6) (2026-07-10)


### Bug Fixes

* **app:** folder pickers + explicit Org save (no lost edits) ([#592](https://github.com/theburrowhub/heimdallm/issues/592)) ([aeda90c](https://github.com/theburrowhub/heimdallm/commit/aeda90c217bbb07397307eeee529138815ea357b))

## [0.7.5](https://github.com/theburrowhub/heimdallm/compare/v0.7.4...v0.7.5) (2026-07-10)


### Bug Fixes

* **app:** remove redundant "Repos with active PRs" list from Settings ([#590](https://github.com/theburrowhub/heimdallm/issues/590)) ([9def843](https://github.com/theburrowhub/heimdallm/commit/9def84390d1ac12479702563d00a79106a50e4f6))

## [0.7.4](https://github.com/theburrowhub/heimdallm/compare/v0.7.3...v0.7.4) (2026-07-10)


### Bug Fixes

* **executor:** keep coreutils on PATH in CLI-exec tests (Linux release gate) ([#588](https://github.com/theburrowhub/heimdallm/issues/588)) ([823e7ae](https://github.com/theburrowhub/heimdallm/commit/823e7ae9747d4f2e6d612e5bdcf9eb5c0cc34d89))

## [0.7.3](https://github.com/theburrowhub/heimdallm/compare/v0.7.2...v0.7.3) (2026-07-10)


### Features

* **review:** remove PR-review suggestions; rename issue-triage list to next_steps ([#586](https://github.com/theburrowhub/heimdallm/issues/586)) ([aebe3ff](https://github.com/theburrowhub/heimdallm/commit/aebe3ff6a217ea679d0bc21413b8523216c351ab))

## [0.7.2](https://github.com/theburrowhub/heimdallm/compare/v0.7.1...v0.7.2) (2026-07-09)


### Features

* **flutter:** in-tab connection indicator for events_tab SSE drops (closes [#572](https://github.com/theburrowhub/heimdallm/issues/572)) ([#576](https://github.com/theburrowhub/heimdallm/issues/576)) ([1a6c34d](https://github.com/theburrowhub/heimdallm/commit/1a6c34dc5d0a703f0d3fe7e12dfefa60d47add59))
* **gui:** autonomous-mode + circuit-breaker settings in config screen ([#536](https://github.com/theburrowhub/heimdallm/issues/536)) ([e7514cb](https://github.com/theburrowhub/heimdallm/commit/e7514cb08d0292726d5290284a5404c5cc9ef5ed))
* **gui:** unified config — Settings/Organizations/Repos parity + first-class Organizations tab ([#581](https://github.com/theburrowhub/heimdallm/issues/581)) ([60b19c9](https://github.com/theburrowhub/heimdallm/commit/60b19c96a67523f458aae5723c6959cb077467e3))
* never_approve_with_issues (comment instead of approve when review has issues) ([#580](https://github.com/theburrowhub/heimdallm/issues/580)) ([c6bf430](https://github.com/theburrowhub/heimdallm/commit/c6bf430a1ddd664f71a54195dbc67574577076cf))
* **stats:** GitHub API rate-limit section ([#582](https://github.com/theburrowhub/heimdallm/issues/582)) ([fa00ea2](https://github.com/theburrowhub/heimdallm/commit/fa00ea24288b11d9e70eb818b62ba531171ba197))


### Bug Fixes

* **config:** bound retention.max_days to [0,3650]; guard negative purge (closes [#551](https://github.com/theburrowhub/heimdallm/issues/551)) ([#567](https://github.com/theburrowhub/heimdallm/issues/567)) ([4834542](https://github.com/theburrowhub/heimdallm/commit/483454240a7cf575ccf308cfa5e083c1c3762938))
* **config:** render poll_interval bounds as 1m/24h in error, not 1m0s/24h0s (review [#539](https://github.com/theburrowhub/heimdallm/issues/539)) ([#542](https://github.com/theburrowhub/heimdallm/issues/542)) ([e9f2c82](https://github.com/theburrowhub/heimdallm/commit/e9f2c82128368fae66c8efdad650a2ec2b98d20e))
* **daemon:** GitHub rate-limit handling, honor non_monitored, non-blocking config saves ([#583](https://github.com/theburrowhub/heimdallm/issues/583)) ([2efdd18](https://github.com/theburrowhub/heimdallm/commit/2efdd18cb3e518c37e4bdf6b097402c8e5271064))
* **daemon:** recover from panics in the SSE→NATS bridge goroutine (closes [#548](https://github.com/theburrowhub/heimdallm/issues/548)) ([#558](https://github.com/theburrowhub/heimdallm/issues/558)) ([54aef09](https://github.com/theburrowhub/heimdallm/commit/54aef094d03c930239ba2fbe0975bb051b6b1190))
* **flutter:** surface SSE transport errors to listeners (closes [#554](https://github.com/theburrowhub/heimdallm/issues/554)) ([#571](https://github.com/theburrowhub/heimdallm/issues/571)) ([a4148f5](https://github.com/theburrowhub/heimdallm/commit/a4148f5fa5439a02449ead4fad539a86603c2494))
* **github:** deterministic same-second timeline order so re-requests win re-review (refs ai-platform-workspace[#602](https://github.com/theburrowhub/heimdallm/issues/602)) ([#577](https://github.com/theburrowhub/heimdallm/issues/577)) ([ccfc913](https://github.com/theburrowhub/heimdallm/commit/ccfc913deec2817b22b5e6eb57a2aaa21cb32929))
* **pipeline:** orphan pending reviews with corrupt issues JSON instead of posting empty (closes [#549](https://github.com/theburrowhub/heimdallm/issues/549)) ([#563](https://github.com/theburrowhub/heimdallm/issues/563)) ([ce160cc](https://github.com/theburrowhub/heimdallm/commit/ce160ccfe3ce832eb89cb5bc0926ef1b89b5b274))
* **server:** JSON-escape repo-rename 400 error body (closes [#552](https://github.com/theburrowhub/heimdallm/issues/552)) ([#568](https://github.com/theburrowhub/heimdallm/issues/568)) ([afd07ed](https://github.com/theburrowhub/heimdallm/commit/afd07edf00692c785b68f57301f828c36b9ed3bd))
* **server:** make PUT /config persist atomically (closes [#565](https://github.com/theburrowhub/heimdallm/issues/565)) ([#575](https://github.com/theburrowhub/heimdallm/issues/575)) ([6111bd0](https://github.com/theburrowhub/heimdallm/commit/6111bd064a7b77b040b90f71ba8c1064d0d8e455))
* **server:** PUT /config returns 500 when SetConfig persist fails (closes [#550](https://github.com/theburrowhub/heimdallm/issues/550)) ([#564](https://github.com/theburrowhub/heimdallm/issues/564)) ([d601615](https://github.com/theburrowhub/heimdallm/commit/d6016154f3050a5f64de78d72651c1f10b1d2e6c))
* **store:** propagate ComputeStats query/scan errors (closes [#553](https://github.com/theburrowhub/heimdallm/issues/553)) ([#569](https://github.com/theburrowhub/heimdallm/issues/569)) ([638f1db](https://github.com/theburrowhub/heimdallm/commit/638f1dbf522c9bb5c7e7e0f9aa21f97719a0c08f))

## [0.7.1](https://github.com/theburrowhub/heimdallm/compare/v0.7.0...v0.7.1) (2026-06-19)


### Features

* **config:** accept arbitrary poll_interval in [1m, 24h], drop fixed whitelist ([#539](https://github.com/theburrowhub/heimdallm/issues/539)) ([02b1c1d](https://github.com/theburrowhub/heimdallm/commit/02b1c1dcb58ebc5d7515ec2416094181130c542b)), closes [#538](https://github.com/theburrowhub/heimdallm/issues/538)
* **flutter:** free-form poll_interval input in Settings (closes [#543](https://github.com/theburrowhub/heimdallm/issues/543)) ([#545](https://github.com/theburrowhub/heimdallm/issues/545)) ([12b9751](https://github.com/theburrowhub/heimdallm/commit/12b97513e3ba158aad04861e25bc875dd7c9872e))


### Bug Fixes

* **daemon:** periodic in-flight claim sweep + unconditional startup wipe (closes [#544](https://github.com/theburrowhub/heimdallm/issues/544)) ([#555](https://github.com/theburrowhub/heimdallm/issues/555)) ([b249099](https://github.com/theburrowhub/heimdallm/commit/b24909910a25ec2f6b191935f9cc264683bfeb02))
* **discovery:** keep config consistent when promoting explicit [ai.repos.*] repos (closes [#527](https://github.com/theburrowhub/heimdallm/issues/527)) ([#541](https://github.com/theburrowhub/heimdallm/issues/541)) ([07709a4](https://github.com/theburrowhub/heimdallm/commit/07709a4233408d990abfd47d0b196be79fa96402))
* **pipeline:** fail-safe non-canonical agent severity to high (closes [#547](https://github.com/theburrowhub/heimdallm/issues/547)) ([#556](https://github.com/theburrowhub/heimdallm/issues/556)) ([c5e32cc](https://github.com/theburrowhub/heimdallm/commit/c5e32cc7e06e3ec23e221af99990cf6e6e9c9401))

## [0.7.0](https://github.com/theburrowhub/heimdallm/compare/v0.6.24...v0.7.0) (2026-06-12)


### Features

* **autonomous:** fully unattended end-to-end mode ([#529](https://github.com/theburrowhub/heimdallm/issues/529)) ([eac9ade](https://github.com/theburrowhub/heimdallm/commit/eac9aded800751038b221779d4c32dbca64d8e65))
* **cli:** merge Logs tab into Activity tab ([#389](https://github.com/theburrowhub/heimdallm/issues/389)) ([101406c](https://github.com/theburrowhub/heimdallm/commit/101406c8235d882aff7bda740226d0b877104ec8))
* implement [#327](https://github.com/theburrowhub/heimdallm/issues/327) — feat(cli): Activity tab — load history, show titles, humanize event names ([#530](https://github.com/theburrowhub/heimdallm/issues/530)) ([36f3234](https://github.com/theburrowhub/heimdallm/commit/36f3234b6be47e23c13b9c98a3c66f7b0527b239))
* implement [#328](https://github.com/theburrowhub/heimdallm/issues/328) — feat(cli): PRs tab — show GitHub number instead of DB ID, add author and date columns ([#533](https://github.com/theburrowhub/heimdallm/issues/533)) ([95656b8](https://github.com/theburrowhub/heimdallm/commit/95656b8c7f14066569923ae50d584e7d6e859784))
* implement [#329](https://github.com/theburrowhub/heimdallm/issues/329) — feat(cli): Issues tab — show GitHub number, author, date, PR created, humanize action ([#531](https://github.com/theburrowhub/heimdallm/issues/531)) ([c9b9cb0](https://github.com/theburrowhub/heimdallm/commit/c9b9cb05598668db7e6639cb6e6a68eff8f4d84f))
* implement [#331](https://github.com/theburrowhub/heimdallm/issues/331) — feat(cli): Config tab — show all fields, sections, expand repos and maps ([#532](https://github.com/theburrowhub/heimdallm/issues/532)) ([73100b6](https://github.com/theburrowhub/heimdallm/commit/73100b6b0f00faed7cef52754de60cdd00160d1b))


### Bug Fixes

* **discovery:** include [ai.repos.*] in Tier 2 merge and protect from demotion ([#485](https://github.com/theburrowhub/heimdallm/issues/485)) ([764391c](https://github.com/theburrowhub/heimdallm/commit/764391ce7e1a594d292727bbcbedbc983feb04de)), closes [#281](https://github.com/theburrowhub/heimdallm/issues/281)
* **flutter:** include agent configs in PATCH /config diff ([#358](https://github.com/theburrowhub/heimdallm/issues/358)) ([55f3237](https://github.com/theburrowhub/heimdallm/commit/55f323717ec27553cc45b4d74e94e279babc4d3b)), closes [#285](https://github.com/theburrowhub/heimdallm/issues/285)


### Miscellaneous

* release 0.7.0 ([2efff7f](https://github.com/theburrowhub/heimdallm/commit/2efff7f54cc59575ca66f35e0f430537d801762d))

## [0.6.24](https://github.com/theburrowhub/heimdallm/compare/v0.6.23...v0.6.24) (2026-06-05)


### Features

* **pipeline:** factor PR comments into review approve/request_changes decision ([#525](https://github.com/theburrowhub/heimdallm/issues/525)) ([6c243d3](https://github.com/theburrowhub/heimdallm/commit/6c243d3cdc41b62b129ed15873101242d3e68c9e))
* **pipeline:** persistent per-repo review instructions via PR comment directives (refs ai-platform-workspace[#383](https://github.com/theburrowhub/heimdallm/issues/383)) ([#520](https://github.com/theburrowhub/heimdallm/issues/520)) ([783f47e](https://github.com/theburrowhub/heimdallm/commit/783f47e4ef50b9f47e797565af8e2dfdde0379a3))


### Bug Fixes

* **github:** paginate PR comments to capture newest entries (closes [#512](https://github.com/theburrowhub/heimdallm/issues/512)) ([#516](https://github.com/theburrowhub/heimdallm/issues/516)) ([13ecb25](https://github.com/theburrowhub/heimdallm/commit/13ecb25155cb4daec8161b352f5717d05027c459))
* **github:** reconstruct diff via List PR Files API for PRs over 300 files (closes [#506](https://github.com/theburrowhub/heimdallm/issues/506)) ([#523](https://github.com/theburrowhub/heimdallm/issues/523)) ([f5205c0](https://github.com/theburrowhub/heimdallm/commit/f5205c002a1aed65dd71a25cb6dabf82eee8b64e))
* **github:** return error on timeline pagination cap instead of partial results (closes [#519](https://github.com/theburrowhub/heimdallm/issues/519)) ([#521](https://github.com/theburrowhub/heimdallm/issues/521)) ([1424048](https://github.com/theburrowhub/heimdallm/commit/142404834c90e38716f7a49cebbab395aa435d78))
* **github:** scale body ceiling for paginated comment endpoints (closes [#518](https://github.com/theburrowhub/heimdallm/issues/518)) ([#522](https://github.com/theburrowhub/heimdallm/issues/522)) ([21b474c](https://github.com/theburrowhub/heimdallm/commit/21b474cc59fce156dc33944f89b200975b12f169))


### Documentation

* **landing:** auto-version the hero badge via release-please extra-files (closes [#514](https://github.com/theburrowhub/heimdallm/issues/514)) ([#524](https://github.com/theburrowhub/heimdallm/issues/524)) ([e2793b6](https://github.com/theburrowhub/heimdallm/commit/e2793b655da64489bcf3c91c42da9706671cee8b))
* refresh landing to reflect 0.6.23 product scope ([#513](https://github.com/theburrowhub/heimdallm/issues/513)) ([a994086](https://github.com/theburrowhub/heimdallm/commit/a99408691e8f7692dc9673423b8443e7521ca126))

## [0.6.23](https://github.com/theburrowhub/heimdallm/compare/v0.6.22...v0.6.23) (2026-05-25)


### Bug Fixes

* **pipeline:** require explicit re-request on SHA change (closes [#509](https://github.com/theburrowhub/heimdallm/issues/509)) ([#510](https://github.com/theburrowhub/heimdallm/issues/510)) ([cd44802](https://github.com/theburrowhub/heimdallm/commit/cd448025a784e52e86eb421bc8e941c479cd0c74))

## [0.6.22](https://github.com/theburrowhub/heimdallm/compare/v0.6.21...v0.6.22) (2026-05-21)


### Features

* add liveness heartbeat watchdog ([#504](https://github.com/theburrowhub/heimdallm/issues/504)) ([b7c0172](https://github.com/theburrowhub/heimdallm/commit/b7c01728efdd6dc3393c173424f7bb47d1e0012f))


### Bug Fixes

* persist topic-discovered repos to config even without open PRs ([#508](https://github.com/theburrowhub/heimdallm/issues/508)) ([38525d7](https://github.com/theburrowhub/heimdallm/commit/38525d74caea635fcfa03a7575118d1819f67d28))

## [0.6.21](https://github.com/theburrowhub/heimdallm/compare/v0.6.20...v0.6.21) (2026-05-15)


### Bug Fixes

* avoid poller restart for dynamic config reloads ([#503](https://github.com/theburrowhub/heimdallm/issues/503)) ([5b60cd0](https://github.com/theburrowhub/heimdallm/commit/5b60cd03362dc9bab4dca1bce80479a5e2dfae57))
* hide self-authored PRs from review queue ([#500](https://github.com/theburrowhub/heimdallm/issues/500)) ([fc58697](https://github.com/theburrowhub/heimdallm/commit/fc58697b277efa76e867404c1b0768749ec37ec7))

## [0.6.20](https://github.com/theburrowhub/heimdallm/compare/v0.6.19...v0.6.20) (2026-05-14)


### Bug Fixes

* keep triage suggested assignee when unverified ([#496](https://github.com/theburrowhub/heimdallm/issues/496)) ([a2e6514](https://github.com/theburrowhub/heimdallm/commit/a2e6514327f81adfcf7b8b39045de093ed85843d))
* run codex through non-interactive exec ([#498](https://github.com/theburrowhub/heimdallm/issues/498)) ([f96b0f2](https://github.com/theburrowhub/heimdallm/commit/f96b0f25c0b80f7fe31fa2e85cfbd51bb0031312))

## [0.6.19](https://github.com/theburrowhub/heimdallm/compare/v0.6.18...v0.6.19) (2026-05-14)


### Features

* **rename:** warn on stale non_monitored slugs ([#493](https://github.com/theburrowhub/heimdallm/issues/493)) ([#495](https://github.com/theburrowhub/heimdallm/issues/495)) ([eb0d3dd](https://github.com/theburrowhub/heimdallm/commit/eb0d3dda0838ec6b3414bcdad3764e60d9d2bbe0))


### Bug Fixes

* **rename:** propagate GitHub repo/org renames across daemon state ([#489](https://github.com/theburrowhub/heimdallm/issues/489)) ([#491](https://github.com/theburrowhub/heimdallm/issues/491)) ([e5b7340](https://github.com/theburrowhub/heimdallm/commit/e5b7340df858ecae575ba746bb4e3fd2c52f635d))

## [0.6.18](https://github.com/theburrowhub/heimdallm/compare/v0.6.17...v0.6.18) (2026-05-13)


### Features

* implement [#390](https://github.com/theburrowhub/heimdallm/issues/390) — bug: archived repos not purged from monitored list ([#391](https://github.com/theburrowhub/heimdallm/issues/391)) ([27c8d2c](https://github.com/theburrowhub/heimdallm/commit/27c8d2c846f2ebde8f95907cbb523c1cff1e80c0))
* **issues/tier3:** PR review-state vigilance on auto_implement PRs ([#482](https://github.com/theburrowhub/heimdallm/issues/482)) ([#490](https://github.com/theburrowhub/heimdallm/issues/490)) ([24ef821](https://github.com/theburrowhub/heimdallm/commit/24ef821b053b4722fb85d59cdb93efc244d94df2))
* **tier2:** parallel PR/issue polling + per-repo concurrency ([#481](https://github.com/theburrowhub/heimdallm/issues/481)) ([#486](https://github.com/theburrowhub/heimdallm/issues/486)) ([5b0c21d](https://github.com/theburrowhub/heimdallm/commit/5b0c21d85d4906fd0ec2947adc20b23ea07fe379))


### Bug Fixes

* **issues:** terminate auto_implement no-changes runs cleanly ([#483](https://github.com/theburrowhub/heimdallm/issues/483)) ([#488](https://github.com/theburrowhub/heimdallm/issues/488)) ([f3d8c17](https://github.com/theburrowhub/heimdallm/commit/f3d8c17968c1e0e29943d8b515ce075f47655f5e))


### Documentation

* explain macOS TCC permission dialogs for Music/Downloads ([#371](https://github.com/theburrowhub/heimdallm/issues/371)) ([8ed3fef](https://github.com/theburrowhub/heimdallm/commit/8ed3fefe392411d0d7e8f14dcd36dfa409381386))

## [0.6.17](https://github.com/theburrowhub/heimdallm/compare/v0.6.16...v0.6.17) (2026-05-12)


### Features

* **repoctx:** per-execution git worktrees for concurrent pipelines ([#461](https://github.com/theburrowhub/heimdallm/issues/461)) ([#476](https://github.com/theburrowhub/heimdallm/issues/476)) ([d98b914](https://github.com/theburrowhub/heimdallm/commit/d98b914509ecf8bee1be37d137230250ac222b12))


### Bug Fixes

* **issues:** dispatch re-review by current GitHub labels, not stored action ([#462](https://github.com/theburrowhub/heimdallm/issues/462)) ([#473](https://github.com/theburrowhub/heimdallm/issues/473)) ([82b0f1d](https://github.com/theburrowhub/heimdallm/commit/82b0f1dd4a10728b60f32576e9d62e304aadb537))
* **security:** harden auto_implement against prompt injection ([#478](https://github.com/theburrowhub/heimdallm/issues/478)) ([#480](https://github.com/theburrowhub/heimdallm/issues/480)) ([21f87d5](https://github.com/theburrowhub/heimdallm/commit/21f87d5588a96f9a3b17c84cd14c2b4cba52271f))
* **server:** strip dangerously_skip_perms from PATCH bodies ([#477](https://github.com/theburrowhub/heimdallm/issues/477)) ([#479](https://github.com/theburrowhub/heimdallm/issues/479)) ([0a1e58c](https://github.com/theburrowhub/heimdallm/commit/0a1e58c51a809c522e612f045ed33be6fb280080))
* **server:** structured event cards in Events tab ([#453](https://github.com/theburrowhub/heimdallm/issues/453)) ([#475](https://github.com/theburrowhub/heimdallm/issues/475)) ([3228854](https://github.com/theburrowhub/heimdallm/commit/3228854e7b907144b57f8f550d5c68fcf5bf0823))

## [0.6.16](https://github.com/theburrowhub/heimdallm/compare/v0.6.15...v0.6.16) (2026-05-12)


### Bug Fixes

* **github:** paginate FetchCollaborators via Link header ([#435](https://github.com/theburrowhub/heimdallm/issues/435)) ([9878454](https://github.com/theburrowhub/heimdallm/commit/98784547b2a0e3d5221e672d3ca9802942e473c9))
* **issues:** restore handoff flow + single-flight triage claim per issue ([#458](https://github.com/theburrowhub/heimdallm/issues/458)) ([#459](https://github.com/theburrowhub/heimdallm/issues/459)) ([e838e4a](https://github.com/theburrowhub/heimdallm/commit/e838e4abf2caa909adfb37c60a0793677d81f4ea))
* **issues:** scope auto-promote to daemon assignee + record real PR author ([#456](https://github.com/theburrowhub/heimdallm/issues/456)) ([#457](https://github.com/theburrowhub/heimdallm/issues/457)) ([cbdabf3](https://github.com/theburrowhub/heimdallm/commit/cbdabf37f93eee3240ba14f772296d7c9f064b1b))

## [0.6.15](https://github.com/theburrowhub/heimdallm/compare/v0.6.14...v0.6.15) (2026-05-11)


### Bug Fixes

* **issues:** add Dismiss button to dashboard activity list tiles ([#450](https://github.com/theburrowhub/heimdallm/issues/450)) ([c11485e](https://github.com/theburrowhub/heimdallm/commit/c11485e2f1b13a2ecabca61aed969b7ed081df47))

## [0.6.14](https://github.com/theburrowhub/heimdallm/compare/v0.6.13...v0.6.14) (2026-05-11)


### Bug Fixes

* **notifications:** migrate from local_notifier to flutter_local_notifications ([#448](https://github.com/theburrowhub/heimdallm/issues/448)) ([0c78da1](https://github.com/theburrowhub/heimdallm/commit/0c78da11c0e6082c141116c4e3158c369bf97f44))

## [0.6.13](https://github.com/theburrowhub/heimdallm/compare/v0.6.12...v0.6.13) (2026-05-11)


### Features

* add issue refinement stage ([#402](https://github.com/theburrowhub/heimdallm/issues/402)) ([4305ea0](https://github.com/theburrowhub/heimdallm/commit/4305ea06b917e8c67dffc30437fd8e09971e167c))
* add lightweight issue triage heuristics ([#401](https://github.com/theburrowhub/heimdallm/issues/401)) ([23635ae](https://github.com/theburrowhub/heimdallm/commit/23635aedbce179a94d6949a7a41867c4ddb8fd17))
* add organization config scope ([#398](https://github.com/theburrowhub/heimdallm/issues/398)) ([fd6e609](https://github.com/theburrowhub/heimdallm/commit/fd6e60987331deb8aa2c373a1eed179599ce77f2))
* **app:** expose refinement labels config ([#409](https://github.com/theburrowhub/heimdallm/issues/409)) ([53d0b98](https://github.com/theburrowhub/heimdallm/commit/53d0b98ccbd10a99531d689584b78ae94c9a3173))
* auto-clone repo context for agents ([302ea3f](https://github.com/theburrowhub/heimdallm/commit/302ea3f1c03c2f9b272698e88ca37202a1ccf604))
* implement [#433](https://github.com/theburrowhub/heimdallm/issues/433) — docs: add staged issue flow smoke-test note ([#434](https://github.com/theburrowhub/heimdallm/issues/434)) ([951d755](https://github.com/theburrowhub/heimdallm/commit/951d755166a88090a8d4cc78f7c63922ec6e80ee))
* **issues:** add issue stage promotion state machine ([#404](https://github.com/theburrowhub/heimdallm/issues/404)) ([2a124de](https://github.com/theburrowhub/heimdallm/commit/2a124de8ad3a612a874e9d737395276d7431d068))
* **issues:** smart-promote refinement and record activity ([#421](https://github.com/theburrowhub/heimdallm/issues/421)) ([2b1a9f4](https://github.com/theburrowhub/heimdallm/commit/2b1a9f4449003b4d52b372e46f9214e6c48b621c))
* **server:** GUI Server section ([#397](https://github.com/theburrowhub/heimdallm/issues/397), PR 1/2) ([#406](https://github.com/theburrowhub/heimdallm/issues/406)) ([6e09c83](https://github.com/theburrowhub/heimdallm/commit/6e09c83036361ddf0533921da7260b6d8a5851b0))
* **tui:** Server tab ([#397](https://github.com/theburrowhub/heimdallm/issues/397), PR 2/2) ([#415](https://github.com/theburrowhub/heimdallm/issues/415)) ([0aff057](https://github.com/theburrowhub/heimdallm/commit/0aff05709e8c35966ad37accf835aa4e237792d8))


### Bug Fixes

* **issues:** dedupe stage promotion audits ([#412](https://github.com/theburrowhub/heimdallm/issues/412)) ([590a328](https://github.com/theburrowhub/heimdallm/commit/590a32803852da283089938184cc5d0fb0829ed4))
* **issues:** dedupe stale stage promotion audits ([#425](https://github.com/theburrowhub/heimdallm/issues/425)) ([a0e0fe8](https://github.com/theburrowhub/heimdallm/commit/a0e0fe8c50f5c54859cb5441562f0ede41c832b1))
* **issues:** enforce scoped auto-implementation changes ([#432](https://github.com/theburrowhub/heimdallm/issues/432)) ([2c04848](https://github.com/theburrowhub/heimdallm/commit/2c04848e12381333c141e7ecc7b3e2ed545dbb1d))
* **issues:** process promoted stages within grace ([#417](https://github.com/theburrowhub/heimdallm/issues/417)) ([c12908d](https://github.com/theburrowhub/heimdallm/commit/c12908d14ba093399594decc84c07573e6b9a2dc))
* **issues:** scope staged pipeline by assignee ([#429](https://github.com/theburrowhub/heimdallm/issues/429)) ([deb741a](https://github.com/theburrowhub/heimdallm/commit/deb741afe43efdca0a93f2cdcf3972feb83a9a93))
* **issues:** scope triage breaker to triage runs ([#419](https://github.com/theburrowhub/heimdallm/issues/419)) ([0a30d14](https://github.com/theburrowhub/heimdallm/commit/0a30d14cdf2ab12b5e11730e8a46cb225e9a4df0))
* **ui:** hide Organizations filter at repo scope ([#403](https://github.com/theburrowhub/heimdallm/issues/403)) ([#405](https://github.com/theburrowhub/heimdallm/issues/405)) ([48b07e9](https://github.com/theburrowhub/heimdallm/commit/48b07e9db3f862d000ec29dd827745f7102d2cb8))

## [0.6.12](https://github.com/theburrowhub/heimdallm/compare/v0.6.11...v0.6.12) (2026-05-01)


### Bug Fixes

* **cli:** make j/k/arrows scroll Stats and Config tabs directly ([#387](https://github.com/theburrowhub/heimdallm/issues/387)) ([adc9aaa](https://github.com/theburrowhub/heimdallm/commit/adc9aaa7fbcc4ad729b1eea6784507cdfa15862f)), closes [#388](https://github.com/theburrowhub/heimdallm/issues/388)

## [0.6.11](https://github.com/theburrowhub/heimdallm/compare/v0.6.10...v0.6.11) (2026-04-30)


### Features

* gate PR reviews on requested_reviewers check, remove 2-min grace ([#385](https://github.com/theburrowhub/heimdallm/issues/385)) ([7dad9a6](https://github.com/theburrowhub/heimdallm/commit/7dad9a69564395157cbc99dcbd6807601aae863f))

## [0.6.10](https://github.com/theburrowhub/heimdallm/compare/v0.6.9...v0.6.10) (2026-04-30)


### Features

* add daemon shutdown controls ([#367](https://github.com/theburrowhub/heimdallm/issues/367)) ([ff7efed](https://github.com/theburrowhub/heimdallm/commit/ff7efedbc3c499e141a6f879a3e86eeba196f8c9))
* improve activity log UX ([#375](https://github.com/theburrowhub/heimdallm/issues/375)) ([7db75d5](https://github.com/theburrowhub/heimdallm/commit/7db75d5d968a3df303574711f7d08e929409cb8d))


### Bug Fixes

* allow starting daemon from offline dashboard ([#369](https://github.com/theburrowhub/heimdallm/issues/369)) ([5b9ede7](https://github.com/theburrowhub/heimdallm/commit/5b9ede7c1fdcde4828c6156ed5c8102b23fde1ab))
* avoid duplicate review publish retries ([#380](https://github.com/theburrowhub/heimdallm/issues/380)) ([7640899](https://github.com/theburrowhub/heimdallm/commit/76408997a76174919932449c1abb731cf41b09ea))
* filter PR auto-discovery by discovery_orgs ([#382](https://github.com/theburrowhub/heimdallm/issues/382)) ([ca8313f](https://github.com/theburrowhub/heimdallm/commit/ca8313f8186bdcbf1c305aed9f3f93f65daf82c3))
* keep toml repo lists above store state ([#374](https://github.com/theburrowhub/heimdallm/issues/374)) ([671cce6](https://github.com/theburrowhub/heimdallm/commit/671cce624a1bf8e0b4f772818090f3b3600c2f9a))
* make discovery interval follow poll interval ([#370](https://github.com/theburrowhub/heimdallm/issues/370)) ([4554ab1](https://github.com/theburrowhub/heimdallm/commit/4554ab1305377075674264b739f80a3074d77db3))
* populate activity filter options ([#379](https://github.com/theburrowhub/heimdallm/issues/379)) ([2718c98](https://github.com/theburrowhub/heimdallm/commit/2718c98370843b867046e5d8d8446bf3101e6bbc))
* prevent duplicate SSE notification streams ([#378](https://github.com/theburrowhub/heimdallm/issues/378)) ([81b9d93](https://github.com/theburrowhub/heimdallm/commit/81b9d935efdf9d48e46ba61d5df1a7377f524cd6))
* refresh topic discovery before publishing repos ([#373](https://github.com/theburrowhub/heimdallm/issues/373)) ([92ecb4c](https://github.com/theburrowhub/heimdallm/commit/92ecb4c7c67057c23e7b476af03449193313239f))
* restore docker go test gate ([#372](https://github.com/theburrowhub/heimdallm/issues/372)) ([d9d5cf8](https://github.com/theburrowhub/heimdallm/commit/d9d5cf8689c78afbc94cf2611e41727bf00655c6))
* stop circuit breaker requeue loop ([#381](https://github.com/theburrowhub/heimdallm/issues/381)) ([b2ddae8](https://github.com/theburrowhub/heimdallm/commit/b2ddae86cc3b70a8fcbedb3342896406089a4654))
* use time.Now() in circuit breaker tests to stay within 24h window ([#384](https://github.com/theburrowhub/heimdallm/issues/384)) ([f2f3339](https://github.com/theburrowhub/heimdallm/commit/f2f333974a2160c511e22f110c740d6e380c574e)), closes [#383](https://github.com/theburrowhub/heimdallm/issues/383)

## [0.6.9](https://github.com/theburrowhub/heimdallm/compare/v0.6.8...v0.6.9) (2026-04-25)


### Bug Fixes

* **issues:** bot-comment check must allow mode transitions ([#364](https://github.com/theburrowhub/heimdallm/issues/364)) ([9e50b10](https://github.com/theburrowhub/heimdallm/commit/9e50b10a93ea67f20bcaf24e7ef487e4e5a4445d)), closes [#362](https://github.com/theburrowhub/heimdallm/issues/362)

## [0.6.8](https://github.com/theburrowhub/heimdallm/compare/v0.6.7...v0.6.8) (2026-04-25)


### Bug Fixes

* auto-dismiss legacy items with empty repo from watch_state ([#357](https://github.com/theburrowhub/heimdallm/issues/357)) ([df733ca](https://github.com/theburrowhub/heimdallm/commit/df733ca36caa093b1350725c1eb26fcbb370f861))
* **daemon:** mark review orphan on permanent submit failure (closes [#325](https://github.com/theburrowhub/heimdallm/issues/325)) ([#326](https://github.com/theburrowhub/heimdallm/issues/326)) ([9002737](https://github.com/theburrowhub/heimdallm/commit/9002737df6c7e9c4c2604d2e15625721f630a299))
* **daemon:** silence PR SHA-skip side effects + respect re-request review (closes [#322](https://github.com/theburrowhub/heimdallm/issues/322) bugs 3-5) ([#324](https://github.com/theburrowhub/heimdallm/issues/324)) ([da81a0e](https://github.com/theburrowhub/heimdallm/commit/da81a0ec45ba6d7bef3ffd495ac6bb29986a903a))
* **daemon:** stop issue-triage cost-runaway (closes [#292](https://github.com/theburrowhub/heimdallm/issues/292)) ([#296](https://github.com/theburrowhub/heimdallm/issues/296)) ([38669ba](https://github.com/theburrowhub/heimdallm/commit/38669ba8c15fff4f6b1d31a55258695ce8d4e63b))
* **daemon:** use GitHub ID for PR in-flight claim on cold-start (closes [#359](https://github.com/theburrowhub/heimdallm/issues/359)) ([#360](https://github.com/theburrowhub/heimdallm/issues/360)) ([35a5aa3](https://github.com/theburrowhub/heimdallm/commit/35a5aa3296e283a13b25c87e6d151d5a5ed0f6dc))
* **issues:** break re-triage loop by detecting bot own comments (closes [#362](https://github.com/theburrowhub/heimdallm/issues/362)) ([#363](https://github.com/theburrowhub/heimdallm/issues/363)) ([da19183](https://github.com/theburrowhub/heimdallm/commit/da1918398e4b1bcc00f334a747a73e14bbd32fc8))


### Documentation

* **config:** warn about review_only re-processing loop and excessive API costs ([#347](https://github.com/theburrowhub/heimdallm/issues/347)) ([a894160](https://github.com/theburrowhub/heimdallm/commit/a894160d495d6d5c13f9cfea8534cbed2e1743f5)), closes [#346](https://github.com/theburrowhub/heimdallm/issues/346)

## [0.6.7](https://github.com/theburrowhub/heimdallm/compare/v0.6.6...v0.6.7) (2026-04-23)


### Bug Fixes

* skip GoReleaser validate for Linux packages ([4a89f74](https://github.com/theburrowhub/heimdallm/commit/4a89f74399700f0e9cc11a1ed622d9af71620b8d)), closes [#293](https://github.com/theburrowhub/heimdallm/issues/293)

## [0.6.6](https://github.com/theburrowhub/heimdallm/compare/v0.6.5...v0.6.6) (2026-04-23)


### Bug Fixes

* reset entire worktree before GoReleaser, not just pubspec.lock ([#297](https://github.com/theburrowhub/heimdallm/issues/297)) ([2280d16](https://github.com/theburrowhub/heimdallm/commit/2280d165b544a8fbc19a4434454c5777c9840c48)), closes [#293](https://github.com/theburrowhub/heimdallm/issues/293)

## [0.6.5](https://github.com/theburrowhub/heimdallm/compare/v0.6.4...v0.6.5) (2026-04-23)


### Features

* implement [#293](https://github.com/theburrowhub/heimdallm/issues/293) — bug: Linux packages build fails — GoReleaser rejects dirty tree from pubspec.lock ([#294](https://github.com/theburrowhub/heimdallm/issues/294)) ([cabce44](https://github.com/theburrowhub/heimdallm/commit/cabce4409f3de8f563b54b25c81f79d8b1aa5f35))

## [0.6.4](https://github.com/theburrowhub/heimdallm/compare/v0.6.3...v0.6.4) (2026-04-23)


### Features

* implement [#288](https://github.com/theburrowhub/heimdallm/issues/288) — bug: GoReleaser nfpms fails — Flutter GUI artifacts missing at build time ([#290](https://github.com/theburrowhub/heimdallm/issues/290)) ([8721434](https://github.com/theburrowhub/heimdallm/commit/87214342daaa2dd8ac3e37a66dd04881191e444b))
* implement [#289](https://github.com/theburrowhub/heimdallm/issues/289) — bug: Homebrew formula not updated by GoReleaser — manual formula blocks auto-generation ([#291](https://github.com/theburrowhub/heimdallm/issues/291)) ([e14e36f](https://github.com/theburrowhub/heimdallm/commit/e14e36f1f58010003dfe3227fbf3e1b87e7085ea))


### Bug Fixes

* **daemon:** plumb HEAD SHA through scheduler so in-flight claim fires (closes [#264](https://github.com/theburrowhub/heimdallm/issues/264)) ([#283](https://github.com/theburrowhub/heimdallm/issues/283)) ([c599905](https://github.com/theburrowhub/heimdallm/commit/c599905e342e7a2879c95966f8fd2a4d8e37742a))

## [0.6.3](https://github.com/theburrowhub/heimdallm/compare/v0.6.2...v0.6.3) (2026-04-23)


### Features

* implement [#265](https://github.com/theburrowhub/heimdallm/issues/265) — epic: unify release pipeline under GoReleaser (phased migration) ([#273](https://github.com/theburrowhub/heimdallm/issues/273)) ([b1c9dcd](https://github.com/theburrowhub/heimdallm/commit/b1c9dcd898a1db5b1a6ac998980a5b65f3ab70d8))
* implement [#267](https://github.com/theburrowhub/heimdallm/issues/267) — step 5: document macOS DMG stays as separate build step ([#276](https://github.com/theburrowhub/heimdallm/issues/276)) ([bb34e7e](https://github.com/theburrowhub/heimdallm/commit/bb34e7e17a43c75cf63d58d0ac5800c7365caf14))
* implement [#268](https://github.com/theburrowhub/heimdallm/issues/268) — step 1: fix Homebrew tap auto-update with org secret ([#277](https://github.com/theburrowhub/heimdallm/issues/277)) ([692daa0](https://github.com/theburrowhub/heimdallm/commit/692daa00645ef6e3c7e2685b112e2b9b2efa3bad))
* implement [#269](https://github.com/theburrowhub/heimdallm/issues/269) — step 2: move Docker image build to GoReleaser ([#278](https://github.com/theburrowhub/heimdallm/issues/278)) ([a4ba5c2](https://github.com/theburrowhub/heimdallm/commit/a4ba5c22c03d656051ee4d4e2210265e71e6169e))
* implement [#270](https://github.com/theburrowhub/heimdallm/issues/270) — step 3: move .deb/.rpm to GoReleaser nfpms ([#279](https://github.com/theburrowhub/heimdallm/issues/279)) ([d6ea6c5](https://github.com/theburrowhub/heimdallm/commit/d6ea6c547895948b7099cccb76e5d1a38a59607a))
* implement [#272](https://github.com/theburrowhub/heimdallm/issues/272) — step 7: add test gate before all build jobs ([#280](https://github.com/theburrowhub/heimdallm/issues/280)) ([1414a2a](https://github.com/theburrowhub/heimdallm/commit/1414a2afbf4f2fe5801cc19a26762e85974bd12f))

## [0.6.2](https://github.com/theburrowhub/heimdallm/compare/v0.6.1...v0.6.2) (2026-04-23)


### Features

* **daemon:** SQLite-backed circuit breaker caps review loops ([#246](https://github.com/theburrowhub/heimdallm/issues/246)) ([a49943e](https://github.com/theburrowhub/heimdallm/commit/a49943e4d8c9e8c446cacb382d7debc2f615d118))
* **heimdallm:** persist in-flight reviews + reload delay + multi-instance regression test + breaker banner ([#258](https://github.com/theburrowhub/heimdallm/issues/258)) ([65557eb](https://github.com/theburrowhub/heimdallm/commit/65557eb646710ed3826bd73dd520d89ed0c21b9c))
* implement [#248](https://github.com/theburrowhub/heimdallm/issues/248) — feat(cli): improve prs/issues output — more fields, filters, colors ([#254](https://github.com/theburrowhub/heimdallm/issues/254)) ([33767bb](https://github.com/theburrowhub/heimdallm/commit/33767bb9feb73ac8d73e0bc9d7bea9fc27204dd8))
* implement [#249](https://github.com/theburrowhub/heimdallm/issues/249) — feat(cli): add pr &lt;id&gt; and issue &lt;id&gt; detail commands ([#256](https://github.com/theburrowhub/heimdallm/issues/256)) ([95d7e66](https://github.com/theburrowhub/heimdallm/commit/95d7e66bdb4bbe230bf47136eb9358651f7e656e))
* implement [#250](https://github.com/theburrowhub/heimdallm/issues/250) — feat(cli): improve follow — filters by repo and event type, colors ([#257](https://github.com/theburrowhub/heimdallm/issues/257)) ([8d90e79](https://github.com/theburrowhub/heimdallm/commit/8d90e79c79fab30d00da6bed469761f2dce02f93))
* implement [#251](https://github.com/theburrowhub/heimdallm/issues/251) — feat(cli): human-readable config output instead of raw JSON ([#259](https://github.com/theburrowhub/heimdallm/issues/259)) ([b8e9262](https://github.com/theburrowhub/heimdallm/commit/b8e92623cddb7ced37aa432bee55b8ab3cb230a7))
* implement [#252](https://github.com/theburrowhub/heimdallm/issues/252) — feat(cli): dashboard UX — status bar, detail view, help, stats tab ([#260](https://github.com/theburrowhub/heimdallm/issues/260)) ([541b76e](https://github.com/theburrowhub/heimdallm/commit/541b76e08950ed35e99ef9ea03b660805a5b11ac))
* implement [#253](https://github.com/theburrowhub/heimdallm/issues/253) — feat(cli): add repos, review-pr, review-issue commands ([#261](https://github.com/theburrowhub/heimdallm/issues/261)) ([237c946](https://github.com/theburrowhub/heimdallm/commit/237c94689fb5e021bd4cf9e6c3af7d568c2602b9))


### Bug Fixes

* **daemon:** anchor PR dedup on PublishedAt with 2-minute grace ([#247](https://github.com/theburrowhub/heimdallm/issues/247)) ([fa5e7cb](https://github.com/theburrowhub/heimdallm/commit/fa5e7cbce04f39455aa1b62f2913752e117cff4c))
* **daemon:** fail-closed on HEAD SHA lookup for PR dedup ([#245](https://github.com/theburrowhub/heimdallm/issues/245)) ([39d58c1](https://github.com/theburrowhub/heimdallm/commit/39d58c1f1e900d110751fedbb55a8591c02352ab))
* **daemon:** ResetBackoff stores observed updated_at, not wall clock ([#255](https://github.com/theburrowhub/heimdallm/issues/255)) ([6929059](https://github.com/theburrowhub/heimdallm/commit/6929059264fff386f93109fb1fff5bc4d47fd630))


### Documentation

* implementation plan for [#243](https://github.com/theburrowhub/heimdallm/issues/243) cost-runaway fix ([dc84c1d](https://github.com/theburrowhub/heimdallm/commit/dc84c1dd94789e3185ab1a7bc49c818e7079cb08))

## [0.6.1](https://github.com/theburrowhub/heimdallm/compare/v0.6.0...v0.6.1) (2026-04-22)


### Features

* **flutter:** toast with Undo action for dismiss operations ([2c6e7a0](https://github.com/theburrowhub/heimdallm/commit/2c6e7a0cb6cc5f0412b2fb955a50c7671cec37d4))
* implement [#234](https://github.com/theburrowhub/heimdallm/issues/234) — bug: release pipeline state corrupted — tags without assets, release-please out of sync ([#235](https://github.com/theburrowhub/heimdallm/issues/235)) ([56541d1](https://github.com/theburrowhub/heimdallm/commit/56541d12db2e7e570c7001f6a567e413093b2069))
* implement [#238](https://github.com/theburrowhub/heimdallm/issues/238) — feat: comment-based control markers + pre-push state check to prevent duplicate processing ([#240](https://github.com/theburrowhub/heimdallm/issues/240)) ([f722a78](https://github.com/theburrowhub/heimdallm/commit/f722a782d9d8a4f9077affd9cbb9244565a9d774))
* implement [#239](https://github.com/theburrowhub/heimdallm/issues/239) — bug(cli): dashboard doesn't refresh — r key and auto-tick don't update display ([#241](https://github.com/theburrowhub/heimdallm/issues/241)) ([7510e7e](https://github.com/theburrowhub/heimdallm/commit/7510e7e14ccc2cfb01ba7877a44521cfe9a3c886))
* PR review guards (skip closed/merged/draft/self-authored) ([#237](https://github.com/theburrowhub/heimdallm/issues/237)) ([9513cc4](https://github.com/theburrowhub/heimdallm/commit/9513cc40cb7f69cd26c007de9094155c5ad96ac2))
* PR/issue state tracking, persistent filters, grid view ([#236](https://github.com/theburrowhub/heimdallm/issues/236)) ([123925e](https://github.com/theburrowhub/heimdallm/commit/123925eccb2663d021eff8de1536871c1b3a460a))


### Bug Fixes

* **daemon:** evaluate review guards in runReview before emitting review_started ([9513cc4](https://github.com/theburrowhub/heimdallm/commit/9513cc40cb7f69cd26c007de9094155c5ad96ac2))
* **flutter:** add Promote to Dev button to issue detail screen ([c9677af](https://github.com/theburrowhub/heimdallm/commit/c9677afa3b36d50cc57b50a13b960c76a3d4341b))
* **flutter:** remove showCloseIcon from SnackBars — auto-dismiss at 5s ([59fbb98](https://github.com/theburrowhub/heimdallm/commit/59fbb987d1aa25caac900c0a46933e87741ed63c))
* **flutter:** replace all SnackBars with overlay-based toast — fixes macOS persistence bug ([ca61de8](https://github.com/theburrowhub/heimdallm/commit/ca61de8aa96d0a1e2ff5cfc14140e69bc78f64f9))
* **issues:** develop labels win over review_only; add push-failure retry cap ([#223](https://github.com/theburrowhub/heimdallm/issues/223)) ([#230](https://github.com/theburrowhub/heimdallm/issues/230)) ([b57d67e](https://github.com/theburrowhub/heimdallm/commit/b57d67e2d7ac3ce0dfe8c4f6126dd4eec0219933))
* promote IT→DEV changes labels on GitHub instead of running pipeline directly ([65f5200](https://github.com/theburrowhub/heimdallm/commit/65f52006f3766b73978a903105c6fbed4ad06b28))

## [0.6.0](https://github.com/theburrowhub/heimdallm/compare/v0.5.0...v0.6.0) (2026-04-22)


### ⚠ BREAKING CHANGES

* the `./config:/config` bind mount is replaced by a `heimdallm-config:/config` named volume. Operators with a customised `docker/config/config.toml` must copy it into the new volume before upgrading or the daemon will regenerate the file from env vars:

### Features

* activity log foundation (store + issue_promoted event) ([#120](https://github.com/theburrowhub/heimdallm/issues/120)) ([1ce71e7](https://github.com/theburrowhub/heimdallm/commit/1ce71e7cced305558ef2fd82ff345ba9f7f901de))
* activity log recorder, config, HTTP endpoint + /stats counter ([#123](https://github.com/theburrowhub/heimdallm/issues/123)) ([bd81df5](https://github.com/theburrowhub/heimdallm/commit/bd81df500da75a36eede9620598f00313d984400))
* add Homebrew tap to GoReleaser config ([#166](https://github.com/theburrowhub/heimdallm/issues/166)) ([817054d](https://github.com/theburrowhub/heimdallm/commit/817054d79c3eaa03e671edb544ef90cfaa64eaee))
* add make run-linux target for Docker-based GUI testing ([#48](https://github.com/theburrowhub/heimdallm/issues/48)) ([6c3f66d](https://github.com/theburrowhub/heimdallm/commit/6c3f66dcb1ffec758c1033207f6836ff5f1bf3dd)), closes [#16](https://github.com/theburrowhub/heimdallm/issues/16)
* **cli:** add dismiss-issue and undismiss-issue commands ([#224](https://github.com/theburrowhub/heimdallm/issues/224)) ([#229](https://github.com/theburrowhub/heimdallm/issues/229)) ([658f38b](https://github.com/theburrowhub/heimdallm/commit/658f38b3cbbe19b362971a188dadd90c059ee40b))
* **config:** add local_dir_base as list for multi-group workspace support ([#132](https://github.com/theburrowhub/heimdallm/issues/132)) ([aaef09a](https://github.com/theburrowhub/heimdallm/commit/aaef09a36e9ddade82e1aaf43d8c79425cf22d39))
* **config:** add watch_interval for Tier 3 per-item polling ([b4f9755](https://github.com/theburrowhub/heimdallm/commit/b4f975598a675059ca896df8b9356cfa8075850a))
* **config:** make AI CLI execution timeout configurable ([#156](https://github.com/theburrowhub/heimdallm/issues/156)) ([ae1ed9f](https://github.com/theburrowhub/heimdallm/commit/ae1ed9fcbfa14dd8bdefd52290cfd4d60b7360e6)), closes [#155](https://github.com/theburrowhub/heimdallm/issues/155)
* **daemon:** GET /logs/stream SSE endpoint for log tailing ([ef1a118](https://github.com/theburrowhub/heimdallm/commit/ef1a118b23e37e88e6f2edd555b6abb6656714d5))
* **daemon:** replace monolithic poll cycle with multi-tier pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([01f32bf](https://github.com/theburrowhub/heimdallm/commit/01f32bfe8ea8019de76626316bdd18326ac3509f))
* **daemon:** size-based rotation for heimdallm.log ([#78](https://github.com/theburrowhub/heimdallm/issues/78)) ([e24a488](https://github.com/theburrowhub/heimdallm/commit/e24a4880ec2471abe213ade0a2b705d4cad8df0d))
* **discovery:** auto-discover repos by GitHub topic tag ([#41](https://github.com/theburrowhub/heimdallm/issues/41)) ([17f91fc](https://github.com/theburrowhub/heimdallm/commit/17f91fcf5690c7446b0e07514ca775400e4e8633))
* **docker:** web UI service in compose + make setup ([#68](https://github.com/theburrowhub/heimdallm/issues/68)) ([d81b7e8](https://github.com/theburrowhub/heimdallm/commit/d81b7e80c1ed26498c110ae7a07f7a0895d4c199))
* **executor:** add Comments to PRContext with placeholder and append fallback ([1f99180](https://github.com/theburrowhub/heimdallm/commit/1f9918063b9c25256668e2d8392901a6e67dae81))
* Flutter issue tracking views + daemon endpoints ([#28](https://github.com/theburrowhub/heimdallm/issues/28), [#29](https://github.com/theburrowhub/heimdallm/issues/29)) ([#46](https://github.com/theburrowhub/heimdallm/issues/46)) ([af0dcb3](https://github.com/theburrowhub/heimdallm/commit/af0dcb34e4a8ac29c8efcb5fb96bd874a0afec41))
* Flutter Web replaces SvelteKit web_ui ([#125](https://github.com/theburrowhub/heimdallm/issues/125)) ([#126](https://github.com/theburrowhub/heimdallm/issues/126)) ([c226e97](https://github.com/theburrowhub/heimdallm/commit/c226e97a980db50a1af1efbc1083ba2a5400a1ec))
* **flutter:** Activity log tab with timeline, filters, and date picker ([#124](https://github.com/theburrowhub/heimdallm/issues/124)) ([7f2f47c](https://github.com/theburrowhub/heimdallm/commit/7f2f47c4f2de3d8a7661bf9605953394d766bbc0))
* **flutter:** categorize prompts into PR Review, Issue Triage, Development ([#122](https://github.com/theburrowhub/heimdallm/issues/122)) ([ea96303](https://github.com/theburrowhub/heimdallm/commit/ea963034c064263667eea332e8b25663040c6b32))
* **flutter:** LogsScreen con SSE streaming y auto-scroll inteligente ([a56b5a4](https://github.com/theburrowhub/heimdallm/commit/a56b5a4198ce78b460038d1db39f8d09da7710ff))
* **flutter:** preset templates for Issue Triage & Development tabs ([#204](https://github.com/theburrowhub/heimdallm/issues/204)) ([aacdba8](https://github.com/theburrowhub/heimdallm/commit/aacdba8614c77255472aa68c324f1b9bd19f3dd9))
* **flutter:** unified Activity view with advanced filters ([#109](https://github.com/theburrowhub/heimdallm/issues/109)) ([93aa0a4](https://github.com/theburrowhub/heimdallm/commit/93aa0a4a419d5049d7f65429cffec5da78697291))
* **github:** add Comment type and FetchComments for PR discussion context ([93b0247](https://github.com/theburrowhub/heimdallm/commit/93b02479d06163e5263271210f31c40476cd92c2))
* **github:** add SetPRReviewers, AddLabels, SetAssignees methods ([#56](https://github.com/theburrowhub/heimdallm/issues/56)) ([e8c1937](https://github.com/theburrowhub/heimdallm/commit/e8c1937ce9c8514066d37547395e168bea915711))
* implement [#137](https://github.com/theburrowhub/heimdallm/issues/137) — feat: heimdallm-cli — CLI client to monitor and interact with the daemon ([#157](https://github.com/theburrowhub/heimdallm/issues/157)) ([8c5a2cf](https://github.com/theburrowhub/heimdallm/commit/8c5a2cf137e8226503eb182e2fe7f23bf27ca4a6))
* implement [#158](https://github.com/theburrowhub/heimdallm/issues/158) — feat: auto_implement PRs should have LLM-generated descriptions ([#171](https://github.com/theburrowhub/heimdallm/issues/171)) ([e8930e0](https://github.com/theburrowhub/heimdallm/commit/e8930e09f4cfacdc85887eca08cb087f725c16ab))
* implement [#159](https://github.com/theburrowhub/heimdallm/issues/159) — feat: default PR metadata + per-org group overrides ([#161](https://github.com/theburrowhub/heimdallm/issues/161)) ([b46607d](https://github.com/theburrowhub/heimdallm/commit/b46607d3462c5fafcbbb13383efadc3ec32953b4))
* implement [#162](https://github.com/theburrowhub/heimdallm/issues/162) — feat: integrate GoReleaser for CLI binaries in release workflow ([#164](https://github.com/theburrowhub/heimdallm/issues/164)) ([caf0a3e](https://github.com/theburrowhub/heimdallm/commit/caf0a3eabce457bada2eeefd7e1f69c2bd9a6411))
* implement [#169](https://github.com/theburrowhub/heimdallm/issues/169) — bug: GoReleaser fails to publish Homebrew formula to homebrew-tap ([#174](https://github.com/theburrowhub/heimdallm/issues/174)) ([e474a4b](https://github.com/theburrowhub/heimdallm/commit/e474a4bedeb9b53893e2f495c01f982d73a7634e))
* implement [#170](https://github.com/theburrowhub/heimdallm/issues/170) — feat: heimdallm-cli should auto-discover daemon token and support config file ([#186](https://github.com/theburrowhub/heimdallm/issues/186)) ([3918c9f](https://github.com/theburrowhub/heimdallm/commit/3918c9f4681d4299cdf639e6703fb18f292f47d5))
* implement [#188](https://github.com/theburrowhub/heimdallm/issues/188) — fix(cli): activity feed should clarify event type (PR/Issue) and hide [#0](https://github.com/theburrowhub/heimdallm/issues/0) ([#193](https://github.com/theburrowhub/heimdallm/issues/193)) ([c5d7047](https://github.com/theburrowhub/heimdallm/commit/c5d7047ccbaea7636293318d863efa0c929687c9))
* implement [#189](https://github.com/theburrowhub/heimdallm/issues/189) — fix(cli): PRs tab should only show Heimdallm-reviewed PRs ([#195](https://github.com/theburrowhub/heimdallm/issues/195)) ([a259ce3](https://github.com/theburrowhub/heimdallm/commit/a259ce3c67e83e17354ced85a91a7ea003dad0d5))
* implement [#190](https://github.com/theburrowhub/heimdallm/issues/190) — fix(cli): Issues tab should only show Heimdallm-processed issues ([#210](https://github.com/theburrowhub/heimdallm/issues/210)) ([d8fff3b](https://github.com/theburrowhub/heimdallm/commit/d8fff3b7cd3a5909a99472f3746875ac6d7ef14f))
* implement [#191](https://github.com/theburrowhub/heimdallm/issues/191) — feat(cli): add Logs tab to dashboard with structured process view ([#199](https://github.com/theburrowhub/heimdallm/issues/199)) ([b58b6e4](https://github.com/theburrowhub/heimdallm/commit/b58b6e45b6f2da57d8ccd31806275c4329d79398))
* implement [#192](https://github.com/theburrowhub/heimdallm/issues/192) — fix(cli): dashboard tabs need scrolling + config tab breaks on small terminals ([e558048](https://github.com/theburrowhub/heimdallm/commit/e558048ebc73dab2e75fea9d299c77c2edfe7cd6))
* implement [#213](https://github.com/theburrowhub/heimdallm/issues/213) — feat(cli): add --version flag ([#219](https://github.com/theburrowhub/heimdallm/issues/219)) ([b92fe6e](https://github.com/theburrowhub/heimdallm/commit/b92fe6ed4400e169d658ea7c36b8423043e523b3))
* implement [#220](https://github.com/theburrowhub/heimdallm/issues/220) — fix: issue re-triage ignores context from previous triage and new comments ([#221](https://github.com/theburrowhub/heimdallm/issues/221)) ([302b10a](https://github.com/theburrowhub/heimdallm/commit/302b10a3702b343cd319d19119fdef41c1e76550))
* implement [#222](https://github.com/theburrowhub/heimdallm/issues/222) — bug: triage loop — RecomputeGrace too short for slow triages ([#226](https://github.com/theburrowhub/heimdallm/issues/226)) ([de500cd](https://github.com/theburrowhub/heimdallm/commit/de500cd818ce840333687eaa720369755d30302f))
* **issues:** auto_implement pipeline — branch, commit, PR ([#45](https://github.com/theburrowhub/heimdallm/issues/45)) ([1186af4](https://github.com/theburrowhub/heimdallm/commit/1186af4e575bbe76c6b1d76feae5693e97fef4a7))
* **issues:** configurable prompts for auto_implement ([#55](https://github.com/theburrowhub/heimdallm/issues/55)) ([#63](https://github.com/theburrowhub/heimdallm/issues/63)) ([28b6a60](https://github.com/theburrowhub/heimdallm/commit/28b6a6005404e8ab106552443c59f76720b3e90b))
* **issues:** configurable prompts for issue triage ([#53](https://github.com/theburrowhub/heimdallm/issues/53)) ([#57](https://github.com/theburrowhub/heimdallm/issues/57)) ([ba2ea6d](https://github.com/theburrowhub/heimdallm/commit/ba2ea6d7e5bddc493810ccd72c1c8d1202a5f757))
* **issues:** GitHub client — FetchIssues with classification & priority sort ([#43](https://github.com/theburrowhub/heimdallm/issues/43)) ([4f9c574](https://github.com/theburrowhub/heimdallm/commit/4f9c574b76d8b20e910945d932220fe003f127d6))
* **issues:** integrate issue polling into daemon cycle ([#28](https://github.com/theburrowhub/heimdallm/issues/28)) ([#50](https://github.com/theburrowhub/heimdallm/issues/50)) ([4acfc25](https://github.com/theburrowhub/heimdallm/commit/4acfc25ff141896f01fb760e6db30d26edf1bdb0))
* **issues:** issue dependencies + auto-promote when blockers close ([#93](https://github.com/theburrowhub/heimdallm/issues/93)) ([6823967](https://github.com/theburrowhub/heimdallm/commit/68239676ab31fdbbd1bcde53119add5a355b82b2))
* **issues:** review_only triage pipeline + fetcher ([#44](https://github.com/theburrowhub/heimdallm/issues/44)) ([14c276f](https://github.com/theburrowhub/heimdallm/commit/14c276f7ba84e0dee55ba6502930248ebf78f4f2))
* **issues:** SQLite schema + config surface for issue tracking ([#42](https://github.com/theburrowhub/heimdallm/issues/42)) ([cad4445](https://github.com/theburrowhub/heimdallm/commit/cad4445823defae6de89dd99eb37c45fe52d41e1))
* **issues:** sub-issues support + promotion robustness (closes [#94](https://github.com/theburrowhub/heimdallm/issues/94), [#97](https://github.com/theburrowhub/heimdallm/issues/97)) ([#98](https://github.com/theburrowhub/heimdallm/issues/98)) ([6831393](https://github.com/theburrowhub/heimdallm/commit/6831393aa96063ba1757580e48bb3bdc8205c5c4))
* **logs:** UI estilo terminal — monospace, colores por nivel, wrap toggle ([631b717](https://github.com/theburrowhub/heimdallm/commit/631b717c7e5e13850dc11dc1e38686ceb3ebf997))
* **make:** add `make up-build` for local-source rebuild-and-start ([#89](https://github.com/theburrowhub/heimdallm/issues/89)) ([4b88603](https://github.com/theburrowhub/heimdallm/commit/4b886037145bc9c6ae8c535a29c929daa1cb6364))
* métricas de tiempo de revisión en Stats ([2c6c431](https://github.com/theburrowhub/heimdallm/commit/2c6c43111bcf64602a2126cda692430ff23788e4))
* per-category active prompt (PR Review / Issue Triage / Development) ([#214](https://github.com/theburrowhub/heimdallm/issues/214)) ([eea4061](https://github.com/theburrowhub/heimdallm/commit/eea406185e3005f053fea6b6cf8667ccda5c4bd8))
* **pipeline:** inject PR comments into AI prompt for full discussion context ([8a39fb7](https://github.com/theburrowhub/heimdallm/commit/8a39fb70b1eee35be536f655210d58c9cd769999))
* promote IT issue to DEV from UI ([#225](https://github.com/theburrowhub/heimdallm/issues/225)) ([#228](https://github.com/theburrowhub/heimdallm/issues/228)) ([59c3c91](https://github.com/theburrowhub/heimdallm/commit/59c3c91dad238b60d5783cf6ddf35cb70696282e))
* rename project from Heimdallr to Heimdallm (Heimdall + LLM) ([#35](https://github.com/theburrowhub/heimdallm/issues/35)) ([c3a6de5](https://github.com/theburrowhub/heimdallm/commit/c3a6de53c01ce5bf88b92e5ee9f19187ea9e825a)), closes [#22](https://github.com/theburrowhub/heimdallm/issues/22)
* RepoDetailScreen + per-repo issue tracking config ([#99](https://github.com/theburrowhub/heimdallm/issues/99)) ([ffe7890](https://github.com/theburrowhub/heimdallm/commit/ffe78905adca581411e3c4135deb2202617ad2eb))
* repos tab — filters, grid view, bulk bar, auto-discovery ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#139](https://github.com/theburrowhub/heimdallm/issues/139)) ([e17a6bf](https://github.com/theburrowhub/heimdallm/commit/e17a6bf32136e551e71d08425b9db6b3b079f432))
* Repositories view — filters, auto-discover, grid toggle ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#133](https://github.com/theburrowhub/heimdallm/issues/133)) ([5e6790a](https://github.com/theburrowhub/heimdallm/commit/5e6790a85a3707d3adf334218b86d13712ff4465))
* **scheduler:** add Pipeline orchestrator wiring 3 tiers ([c9692af](https://github.com/theburrowhub/heimdallm/commit/c9692af309907deea3233b4c2a999e42edabc24c))
* **scheduler:** add priority queue with exponential backoff ([b67a7b5](https://github.com/theburrowhub/heimdallm/commit/b67a7b52a37b2044c03313e23e718c3ad21896fc))
* **scheduler:** add shared rate limiter with tier priorities ([0641b8a](https://github.com/theburrowhub/heimdallm/commit/0641b8a5f3f445cfa71c85c0f7d5d349c3c950db))
* **scheduler:** add Tier 1 discovery goroutine ([5ca7342](https://github.com/theburrowhub/heimdallm/commit/5ca7342681a3d066d847c09a7cda58a346a9e9ac))
* **scheduler:** add Tier 2 per-repo processing goroutine ([6f608c4](https://github.com/theburrowhub/heimdallm/commit/6f608c4f098535e008be1fd0f2c3edaa9f681fbe))
* **scheduler:** add Tier 3 per-item watch with backoff ([6ac4203](https://github.com/theburrowhub/heimdallm/commit/6ac4203f798ae66d643c72134985879d458d79cd))
* selector de ordenación en Reviews — Priority / Newest ([e45a2db](https://github.com/theburrowhub/heimdallm/commit/e45a2dbc91dfdb189fcf9a94cdb31914517472b4))
* show GitHub review decision badge on PR list + detail ([#101](https://github.com/theburrowhub/heimdallm/issues/101)) ([0ad6eec](https://github.com/theburrowhub/heimdallm/commit/0ad6eecb84b44c77c1b79500c33d0a6e6f9a26bf))
* Stats filters — org and repo multi-select ([#110](https://github.com/theburrowhub/heimdallm/issues/110)) ([#127](https://github.com/theburrowhub/heimdallm/issues/127)) ([eb0fc78](https://github.com/theburrowhub/heimdallm/commit/eb0fc7849054dde9fd9d958208b01bfdce6f3a2d))
* unify heimdallr + heimdallr-docker, rename to heimdallm ([#21](https://github.com/theburrowhub/heimdallm/issues/21)) ([e4d3f9d](https://github.com/theburrowhub/heimdallm/commit/e4d3f9d356748373b35838d677459db55db83cd2))
* **web_ui:** dark mode with system / light / dark toggle ([#74](https://github.com/theburrowhub/heimdallm/issues/74)) ([45cc987](https://github.com/theburrowhub/heimdallm/commit/45cc987caedbdbd08ccd94010ad4542d0d4562da))
* **web_ui:** reuse Heimdallm app icon in header + favicon ([#85](https://github.com/theburrowhub/heimdallm/issues/85)) ([53b439e](https://github.com/theburrowhub/heimdallm/commit/53b439e43335199c81d8b9eb81bdfc226c6bd652))
* **web_ui:** scaffold SvelteKit + API/SSE clients ([#30](https://github.com/theburrowhub/heimdallm/issues/30)) ([#60](https://github.com/theburrowhub/heimdallm/issues/60)) ([2ae3049](https://github.com/theburrowhub/heimdallm/commit/2ae30499b67d36cd782419ed1e33e3a37453038e))
* **web-ui:** Config, Agents and Logs routes ([#66](https://github.com/theburrowhub/heimdallm/issues/66)) ([142f87f](https://github.com/theburrowhub/heimdallm/commit/142f87fd1a85154b7ebdd2af0646d99df249fe7d))
* **web:** native browser notifications for review events ([#129](https://github.com/theburrowhub/heimdallm/issues/129)) ([87e63f9](https://github.com/theburrowhub/heimdallm/commit/87e63f94b3162d420f99a631171ef2ef929ecc38))


### Bug Fixes

* add git to Docker runtime image for auto_implement ([#146](https://github.com/theburrowhub/heimdallm/issues/146)) ([fe78431](https://github.com/theburrowhub/heimdallm/commit/fe784316ebdf2bedb1ad024e2c66acc504b159d1)), closes [#143](https://github.com/theburrowhub/heimdallm/issues/143)
* add SSH client and agent forwarding for auto_implement ([#149](https://github.com/theburrowhub/heimdallm/issues/149)) ([00b12b1](https://github.com/theburrowhub/heimdallm/commit/00b12b111c9f5f4679e9e387d9e6949f12672113)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)
* address round-2 reviews — deduplicate SortMode, document TOCTOU + queue concurrency ([f930248](https://github.com/theburrowhub/heimdallm/commit/f93024836c455a184a52da38a2c3b6ea7732d3a4))
* añadir ValidateExtraFlags a executor (reemplaza PR [#15](https://github.com/theburrowhub/heimdallm/issues/15) con conflicto) ([6d216f0](https://github.com/theburrowhub/heimdallm/commit/6d216f09ec381afbae4968bf1c65af7a373e64e0))
* **ci:** consolidate build jobs into release.yml ([#65](https://github.com/theburrowhub/heimdallm/issues/65)) ([3c7d1ea](https://github.com/theburrowhub/heimdallm/commit/3c7d1ea653d56d254317021698828fd4afff4cc1))
* **cli:** logs.go assignment mismatch — formatSSEData returns 2 values ([10b2d22](https://github.com/theburrowhub/heimdallm/commit/10b2d22231c6dc956c96d13dd5279ff3350ecdd9))
* config save + reload resilience (three linked bugs) ([#100](https://github.com/theburrowhub/heimdallm/issues/100)) ([d018754](https://github.com/theburrowhub/heimdallm/commit/d018754fe15cccdbefde5aca45bcf1d43cae1cd1))
* config screen race condition + TOML tag mismatch + UI consistency ([#227](https://github.com/theburrowhub/heimdallm/issues/227)) ([90535da](https://github.com/theburrowhub/heimdallm/commit/90535dacb46fff3300966b001c308601f667933b))
* daemon en ProcessStartMode.detached — sobrevive al cierre de Flutter ([e9e3d82](https://github.com/theburrowhub/heimdallm/commit/e9e3d825e807e778fdf657c5f0d2fb340f8481ed))
* **daemon:** accept read-only fields in PUT /config so web UI saves don't 400 ([#87](https://github.com/theburrowhub/heimdallm/issues/87)) ([4a49c96](https://github.com/theburrowhub/heimdallm/commit/4a49c9647f4298c4badcdb66e424473d28329f45)), closes [#86](https://github.com/theburrowhub/heimdallm/issues/86)
* **daemon:** address all review feedback on multi-tier pipeline ([32c58f8](https://github.com/theburrowhub/heimdallm/commit/32c58f88f5faee14790f6fb3420c5d497b19a617))
* **daemon:** harden store-layer merge — atomic, strict reload, drop server_port ([#82](https://github.com/theburrowhub/heimdallm/issues/82)) ([4cec262](https://github.com/theburrowhub/heimdallm/commit/4cec2629f1c9a54b03d542752b5fce2b16ae8dc8))
* **daemon:** make /logs stream work under Docker ([#76](https://github.com/theburrowhub/heimdallm/issues/76)) ([6fbd26c](https://github.com/theburrowhub/heimdallm/commit/6fbd26c397f80adcfb297f20e7ae76edd8dc2af3))
* **daemon:** make PUT /config persist — third precedence layer (store &gt; env &gt; TOML) ([#80](https://github.com/theburrowhub/heimdallm/issues/80)) ([61f8fa4](https://github.com/theburrowhub/heimdallm/commit/61f8fa4c3851fa9d7b5ac43f8119fb3f13361c18)), closes [#79](https://github.com/theburrowhub/heimdallm/issues/79)
* **daemon:** serialise reloads, floor watch interval, log issue changes ([7606831](https://github.com/theburrowhub/heimdallm/commit/760683176743bfb2decc6814b8b58dade2367a5b))
* **daemon:** stop processDiscoveredRepos clobbering non_monitored ([#183](https://github.com/theburrowhub/heimdallm/issues/183)) ([#184](https://github.com/theburrowhub/heimdallm/issues/184)) ([072d2ee](https://github.com/theburrowhub/heimdallm/commit/072d2eedbc78870d9b94dc11407ec4f2354160f8))
* **daemon:** write api_token with world-readable perms (0644) ([#72](https://github.com/theburrowhub/heimdallm/issues/72)) ([6f8efbe](https://github.com/theburrowhub/heimdallm/commit/6f8efbea00d3c0e9ff5526c269b5c45dfaa027e7)), closes [#71](https://github.com/theburrowhub/heimdallm/issues/71)
* dedup PR reviews by HEAD commit SHA ([#151](https://github.com/theburrowhub/heimdallm/issues/151)) ([d16e51e](https://github.com/theburrowhub/heimdallm/commit/d16e51e5992c707124c0aa911414882a855dde03))
* **discovery:** add non_monitored blacklist, org inference, and count drop warning ([#47](https://github.com/theburrowhub/heimdallm/issues/47)) ([320634d](https://github.com/theburrowhub/heimdallm/commit/320634dfc5a23f403b7dff671c02ffd531c2f35c)), closes [#39](https://github.com/theburrowhub/heimdallm/issues/39)
* **docker:** correct web service build context ([5623c52](https://github.com/theburrowhub/heimdallm/commit/5623c52c99301ae6107ae1b6630e849e5d1d56f0))
* **docker:** forward HEIMDALLM_ISSUE_* + HEIMDALLM_DISCOVERY_* env vars ([#96](https://github.com/theburrowhub/heimdallm/issues/96)) ([310c048](https://github.com/theburrowhub/heimdallm/commit/310c048deea31d4505c97545fafbc87637dece00))
* **executor:** add opencode CLI support in buildArgs ([#62](https://github.com/theburrowhub/heimdallm/issues/62)) ([8ef0a7b](https://github.com/theburrowhub/heimdallm/commit/8ef0a7b90c72db15ffe544debea1bbd9b3081102))
* **flutter:** address review — dead params, dedup, cursor, ref.read ([0342ad7](https://github.com/theburrowhub/heimdallm/commit/0342ad720c018a31f0b8473c169e1884d14d7f7a))
* **flutter:** inline sort+filters bar, fix popup width, remove unused _SortButton ([b1142fb](https://github.com/theburrowhub/heimdallm/commit/b1142fb17d9b480bf39fbd50e405585acf57d7cb))
* **flutter:** persist Activity sort preference across sessions ([#108](https://github.com/theburrowhub/heimdallm/issues/108)) ([87162cf](https://github.com/theburrowhub/heimdallm/commit/87162cfecfc5c6fa89e20b2bd4b71453ba6abeb8))
* **flutter:** reconcile reviewing-PR spinner against PR list ([#198](https://github.com/theburrowhub/heimdallm/issues/198)) ([66ecea4](https://github.com/theburrowhub/heimdallm/commit/66ecea44236bee1ba89d39a33e42790ec14fc7af))
* **flutter:** replace popup menu with styled dialog for org/repo filters ([bd995a6](https://github.com/theburrowhub/heimdallm/commit/bd995a6d1ece93c07ac419df82cee3090da1c08e))
* **flutter:** replace StateProvider with Notifier for sort persistence ([66064b5](https://github.com/theburrowhub/heimdallm/commit/66064b546a1e0295345690da144e25091cd53d24))
* **flutter:** show auto-detected local_dir badge in grid and list tiles ([#182](https://github.com/theburrowhub/heimdallm/issues/182)) ([77063e2](https://github.com/theburrowhub/heimdallm/commit/77063e2f46e6c3efeeaf4f6cab0921860b8d6dbc))
* **flutter:** use Notifier for sort persistence (review feedback [#115](https://github.com/theburrowhub/heimdallm/issues/115)) ([c9fe717](https://github.com/theburrowhub/heimdallm/commit/c9fe717e53972a62846cedb980503830d1d3ff36))
* global settings parity — missing fields, broken develop switch ([#194](https://github.com/theburrowhub/heimdallm/issues/194)) ([2f4b00f](https://github.com/theburrowhub/heimdallm/commit/2f4b00fe209969ae664194d4eb9cde106390d4c3))
* Linux taskbar icon not showing on GNOME ([#10](https://github.com/theburrowhub/heimdallm/issues/10)) ([#11](https://github.com/theburrowhub/heimdallm/issues/11)) ([d2a1865](https://github.com/theburrowhub/heimdallm/commit/d2a1865324e5d8f6f8e8ee3f1498647a13a1fbf3))
* **logs:** leer stderr log + header auth correcto en SseClient ([8958f33](https://github.com/theburrowhub/heimdallm/commit/8958f339348659459a315b6f014b542f635723f9))
* make run-linux usable end-to-end (HOME, token, gh CLI) ([#118](https://github.com/theburrowhub/heimdallm/issues/118)) ([53f72ce](https://github.com/theburrowhub/heimdallm/commit/53f72cee799fcfe9957c2aee48c6b647fe281614))
* pass GitHubToken to issue pipeline RunOptions ([#142](https://github.com/theburrowhub/heimdallm/issues/142)) ([2a4126b](https://github.com/theburrowhub/heimdallm/commit/2a4126bdc0680b4e6b3a9320abd4c02df98ce8da)), closes [#141](https://github.com/theburrowhub/heimdallm/issues/141)
* patch-based config saves — eliminate silent data loss ([#144](https://github.com/theburrowhub/heimdallm/issues/144)) ([#178](https://github.com/theburrowhub/heimdallm/issues/178)) ([8836979](https://github.com/theburrowhub/heimdallm/commit/883697909a55fbdf2a87210275770f8b519d130a))
* per-repo IT implicit enable + LED consistency + PR metadata persistence ([#106](https://github.com/theburrowhub/heimdallm/issues/106)) ([5cb24ad](https://github.com/theburrowhub/heimdallm/commit/5cb24adf4c832890789bd0f89e2144e8fe936047))
* per-repo overrides lost on config save ([#138](https://github.com/theburrowhub/heimdallm/issues/138)) ([#140](https://github.com/theburrowhub/heimdallm/issues/140)) ([33a4668](https://github.com/theburrowhub/heimdallm/commit/33a4668a6c8e98a74423899e8caa290860dade01))
* platform-agnostic daemon log path in /logs/stream ([f58578b](https://github.com/theburrowhub/heimdallm/commit/f58578b98b47d7b21228dacd786fba88484c4dc3))
* re-reviews no longer repeat false positives — structured review cycle context ([#92](https://github.com/theburrowhub/heimdallm/issues/92)) ([1cc96b5](https://github.com/theburrowhub/heimdallm/commit/1cc96b5ac480fe6e0132db074a9b8534387dec78))
* remove broken test files referencing unimplemented multi-token API ([#207](https://github.com/theburrowhub/heimdallm/issues/207)) ([493e0ea](https://github.com/theburrowhub/heimdallm/commit/493e0ead1dab72f51c9a12c4e7c6d0ce0e65a312))
* renombrar rutas auto-pr → heimdallr en logs y LaunchAgent ([4c13332](https://github.com/theburrowhub/heimdallm/commit/4c13332377552bfbe8e48e6c84fb833306db7ef2))
* reviews en goroutine — poll loop no bloquea durante análisis largos ([81b937d](https://github.com/theburrowhub/heimdallm/commit/81b937d2cbefcb1b53a0555d1e3a002733eebd55))
* **security:** abort startup if API token cannot be created ([f1cd314](https://github.com/theburrowhub/heimdallm/commit/f1cd314e63ac597b50fb409c0c9605c7162a8054))
* **security:** allowlist CLI names + positional arg in resolveCLIPath (issue [#2](https://github.com/theburrowhub/heimdallm/issues/2)) ([#8](https://github.com/theburrowhub/heimdallm/issues/8)) ([ac1d5d4](https://github.com/theburrowhub/heimdallm/commit/ac1d5d40871b665835a4dcc21c71505730b07235))
* **security:** authenticate mutating API endpoints with per-daemon token (issue [#3](https://github.com/theburrowhub/heimdallm/issues/3)) ([#9](https://github.com/theburrowhub/heimdallm/issues/9)) ([7a73e03](https://github.com/theburrowhub/heimdallm/commit/7a73e031eca1ce6b6b4894cf17aaa23fb20f1a0e))
* **security:** block additional credential directories from AI workdir ([c9b54a5](https://github.com/theburrowhub/heimdallm/commit/c9b54a5ef17827b0feed8e52936bf11225578293))
* **security:** catch --flag=value bypass in ValidateExtraFlags, block --permission-mode ([#18](https://github.com/theburrowhub/heimdallm/issues/18)) ([fbc59f5](https://github.com/theburrowhub/heimdallm/commit/fbc59f5cf5bcbabfd12e9b9b86a218eb722c46ea))
* **security:** corregir 3 vulnerabilidades detectadas en auditoría ([#20](https://github.com/theburrowhub/heimdallm/issues/20)) ([94ce891](https://github.com/theburrowhub/heimdallm/commit/94ce891d936a4ca9d5e7ad749a15cdf5f97a75ca))
* **security:** corregir vulnerabilidades backend daemon (C-1, C-2, A-1, A-2, A-3, M-1, M-2, M-4, M-5, B-1) ([c8a15ab](https://github.com/theburrowhub/heimdallm/commit/c8a15ab8478e45e61f66283fa66bcc1935c5ccb5))
* **security:** corregir vulnerabilidades Flutter frontend (C-3, C-4, A-7, M-9, B-3) ([6d6d619](https://github.com/theburrowhub/heimdallm/commit/6d6d6191f8b6b90be46139bfec835c4748b4f63f))
* **security:** corregir vulnerabilidades infra (A-4, A-5, A-6, M-3, M-6, M-7, M-8) ([e079e53](https://github.com/theburrowhub/heimdallm/commit/e079e534a8ad57ceadb5103ec409c899ce1d8e0f))
* **security:** escape user strings in TOML config generation (issue [#6](https://github.com/theburrowhub/heimdallm/issues/6)) ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([7acb643](https://github.com/theburrowhub/heimdallm/commit/7acb64377522ad81d48ba3079a87424437074d5b))
* **security:** limit concurrent review triggers with counting semaphore ([3befdfe](https://github.com/theburrowhub/heimdallm/commit/3befdfe9d5f755640ccbbc5d12ea34c36daedefb))
* **security:** protect cachedLogin with mutex to eliminate data race ([d47adbc](https://github.com/theburrowhub/heimdallm/commit/d47adbc6154b69f2e72d100db01f489d3e2f353f))
* **security:** remove CORS wildcard from SSE endpoint (issue [#4](https://github.com/theburrowhub/heimdallm/issues/4)) ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([65ce4b1](https://github.com/theburrowhub/heimdallm/commit/65ce4b1b4fb05815dfa352481733ae9e5ecc8040))
* **security:** require auth on GET /config and GET /agents; allowlist PUT /config keys ([#19](https://github.com/theburrowhub/heimdallm/issues/19)) ([7d72a86](https://github.com/theburrowhub/heimdallm/commit/7d72a8613b1a61acdcca5b43f3352527992bb738))
* **security:** require auth token on /me, /prs, /stats endpoints ([2eb611a](https://github.com/theburrowhub/heimdallm/commit/2eb611a40aed083337f58d0f60a394debb63c253))
* **security:** resolve symlinks in ValidateWorkDir before applying denylist ([#17](https://github.com/theburrowhub/heimdallm/issues/17)) ([a33e400](https://github.com/theburrowhub/heimdallm/commit/a33e4006deea72aa0a3afca4803ba02e82c4fb04))
* **security:** use json.Marshal instead of fmt.Sprintf for SSE event JSON ([3657923](https://github.com/theburrowhub/heimdallm/commit/3657923109c6b2c0146649eeb41fb7043ec54d36))
* **security:** validate config values in PUT /config ([406a4b0](https://github.com/theburrowhub/heimdallm/commit/406a4b04e7203441ce6c71676df4f7ca16e89775))
* **security:** validate WorkDir before setting as AI CLI working directory ([#13](https://github.com/theburrowhub/heimdallm/issues/13)) ([750abd8](https://github.com/theburrowhub/heimdallm/commit/750abd8bd9a266db7a122cea2c562e31175e9e97))
* skip re-processing issues that already have an auto_implement PR ([#177](https://github.com/theburrowhub/heimdallm/issues/177)) ([a320640](https://github.com/theburrowhub/heimdallm/commit/a32064076e62568ee87a2701071aa79536876071))
* SSE reconnect + sort persistente en Reviews ([40e13a5](https://github.com/theburrowhub/heimdallm/commit/40e13a599ac45d90749db449b1a6810b5b2860b7))
* **sse:** enviar token de auth en SseClient — corrige 401 en /events y /logs/stream ([d6227be](https://github.com/theburrowhub/heimdallm/commit/d6227be73b61fbc885fd49b33719d2fc311ee11e))
* store auto-created PRs in SQLite with correct title ([#119](https://github.com/theburrowhub/heimdallm/issues/119)) ([de36e4d](https://github.com/theburrowhub/heimdallm/commit/de36e4defe0595def38819fb99504b61b034c1bd)), closes [#117](https://github.com/theburrowhub/heimdallm/issues/117)
* use HTTPS with token for git fetch in CheckoutNewBranch ([#152](https://github.com/theburrowhub/heimdallm/issues/152)) ([ac9a39a](https://github.com/theburrowhub/heimdallm/commit/ac9a39ad8979ef1cfe84bd14bc443633f07a2e23)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)
* validar cli_flags de perfiles de prompt contra denylist antes de ejecutar ([faa8862](https://github.com/theburrowhub/heimdallm/commit/faa8862fa6774e3b8ff5804bb433fd11094a05a1))


### Documentation

* add design spec for Flutter Web replacing SvelteKit web_ui ([af7a6f4](https://github.com/theburrowhub/heimdallm/commit/af7a6f44422fffce26572301ddd4b23ade28d309))
* comprehensive configuration guide ([#167](https://github.com/theburrowhub/heimdallm/issues/167)) ([25b3003](https://github.com/theburrowhub/heimdallm/commit/25b3003308a2d68f8e4676e9b07079ad803f5c62)), closes [#136](https://github.com/theburrowhub/heimdallm/issues/136)
* design spec for multi-tier polling pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([d28550a](https://github.com/theburrowhub/heimdallm/commit/d28550a2e630e9f67f8a4f947499c6179063b9e8))
* Heimdallm v2 design spec — issue tracking, rename, web UI ([43b4cb6](https://github.com/theburrowhub/heimdallm/commit/43b4cb6905b01f3cb778812e0f065c30a520714f))
* implementation plan for multi-tier polling pipeline ([60147a9](https://github.com/theburrowhub/heimdallm/commit/60147a97f825d2a2e4129b0419572a49dcb8e60c))
* plan PR comments context injection ([ef214d1](https://github.com/theburrowhub/heimdallm/commit/ef214d1d0ac57449103f84308887273ae73b77c4))
* **readme:** cover three install gotchas that tripped a real user ([d8b16e9](https://github.com/theburrowhub/heimdallm/commit/d8b16e9eeb72d5d20348abf915f96f215118db75))
* **readme:** document issue pipeline, web UI, and topic discovery ([e03f3cb](https://github.com/theburrowhub/heimdallm/commit/e03f3cb05c7747acb3a1f0fffba1d1d148d26fd4))
* **readme:** document reusing host AI auth inside Docker ([f0bfe49](https://github.com/theburrowhub/heimdallm/commit/f0bfe49580990b2dfa4cf14cb0cbbc9230f151b6))
* **readme:** promote Claude OAuth path to first-class instructions ([35ec2e5](https://github.com/theburrowhub/heimdallm/commit/35ec2e522dd722daa8e4635312edf174c23b9eff))
* spec PR comments context injection ([86a61b0](https://github.com/theburrowhub/heimdallm/commit/86a61b06c39eb6bf95a63fecc566dbf054604f4e))
* update documentation post-consolidation and rename to Heimdallm ([#37](https://github.com/theburrowhub/heimdallm/issues/37)) ([032398d](https://github.com/theburrowhub/heimdallm/commit/032398dfdd38583ef776eed2fbdee7a558fcfe0b))

## [0.5.0](https://github.com/theburrowhub/heimdallm/compare/v0.4.19...v0.5.0) (2026-04-22)


### ⚠ BREAKING CHANGES

* the `./config:/config` bind mount is replaced by a `heimdallm-config:/config` named volume. Operators with a customised `docker/config/config.toml` must copy it into the new volume before upgrading or the daemon will regenerate the file from env vars:

### Features

* activity log foundation (store + issue_promoted event) ([#120](https://github.com/theburrowhub/heimdallm/issues/120)) ([1ce71e7](https://github.com/theburrowhub/heimdallm/commit/1ce71e7cced305558ef2fd82ff345ba9f7f901de))
* activity log recorder, config, HTTP endpoint + /stats counter ([#123](https://github.com/theburrowhub/heimdallm/issues/123)) ([bd81df5](https://github.com/theburrowhub/heimdallm/commit/bd81df500da75a36eede9620598f00313d984400))
* add Homebrew tap to GoReleaser config ([#166](https://github.com/theburrowhub/heimdallm/issues/166)) ([817054d](https://github.com/theburrowhub/heimdallm/commit/817054d79c3eaa03e671edb544ef90cfaa64eaee))
* add make run-linux target for Docker-based GUI testing ([#48](https://github.com/theburrowhub/heimdallm/issues/48)) ([6c3f66d](https://github.com/theburrowhub/heimdallm/commit/6c3f66dcb1ffec758c1033207f6836ff5f1bf3dd)), closes [#16](https://github.com/theburrowhub/heimdallm/issues/16)
* **api:** HTTP client for daemon REST API ([e1b1122](https://github.com/theburrowhub/heimdallm/commit/e1b1122d641a34b6301bf6494984db92f8597579))
* app icons from iconset, all UI strings in English, auto-boot flow ([1324981](https://github.com/theburrowhub/heimdallm/commit/1324981751daa5087ff5dc8a53c52776d9575da2))
* arranque automático sin config screen, repos desde PRs activas ([140c20a](https://github.com/theburrowhub/heimdallm/commit/140c20a0fdc0e02c91235c2e238146c7d58f1148))
* auto-save con debounce en Repos y Agents ([4c4ee0d](https://github.com/theburrowhub/heimdallm/commit/4c4ee0ddc69d910fab91d687c9e6176c82ce1e90))
* **config:** add local_dir_base as list for multi-group workspace support ([#132](https://github.com/theburrowhub/heimdallm/issues/132)) ([aaef09a](https://github.com/theburrowhub/heimdallm/commit/aaef09a36e9ddade82e1aaf43d8c79425cf22d39))
* **config:** add watch_interval for Tier 3 per-item polling ([b4f9755](https://github.com/theburrowhub/heimdallm/commit/b4f975598a675059ca896df8b9356cfa8075850a))
* **config:** make AI CLI execution timeout configurable ([#156](https://github.com/theburrowhub/heimdallm/issues/156)) ([ae1ed9f](https://github.com/theburrowhub/heimdallm/commit/ae1ed9fcbfa14dd8bdefd52290cfd4d60b7360e6)), closes [#155](https://github.com/theburrowhub/heimdallm/issues/155)
* **config:** settings screen with poll interval, AI selection, retention ([751f323](https://github.com/theburrowhub/heimdallm/commit/751f3234ed32afdd7c987b9f43d533a06835c8fc))
* **config:** token desde gh CLI, descubrimiento de repos, config por-repo ([b3a1c55](https://github.com/theburrowhub/heimdallm/commit/b3a1c55e9f04aeb40a67048be03598473c5dfbb0))
* **config:** TOML config with defaults and per-repo AI overrides ([b3657fc](https://github.com/theburrowhub/heimdallm/commit/b3657fc4e5f1bcc1677845e6d2bd83e55a82fdeb))
* **daemon:** GET /logs/stream SSE endpoint for log tailing ([ef1a118](https://github.com/theburrowhub/heimdallm/commit/ef1a118b23e37e88e6f2edd555b6abb6656714d5))
* **daemon:** main.go wiring + LaunchAgent install/uninstall ([ab0f735](https://github.com/theburrowhub/heimdallm/commit/ab0f735f4ab14fe5adb7a1a58b022956aec037c8))
* **daemon:** replace monolithic poll cycle with multi-tier pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([01f32bf](https://github.com/theburrowhub/heimdallm/commit/01f32bfe8ea8019de76626316bdd18326ac3509f))
* **daemon:** size-based rotation for heimdallm.log ([#78](https://github.com/theburrowhub/heimdallm/issues/78)) ([e24a488](https://github.com/theburrowhub/heimdallm/commit/e24a4880ec2471abe213ade0a2b705d4cad8df0d))
* dashboard con 3 tabs (Reviews/Repos/Stats), /me y /stats en daemon ([1cd22a3](https://github.com/theburrowhub/heimdallm/commit/1cd22a3575c1e693d507795c18441de0aaf6575e))
* **dashboard:** PR list with severity badges and review trigger ([62ec38a](https://github.com/theburrowhub/heimdallm/commit/62ec38a3ec01d69eef61f870ed4423a07a6666ca))
* descartar PRs — dismiss/undo en dashboard y detalle ([b08f5c0](https://github.com/theburrowhub/heimdallm/commit/b08f5c0712153cbc72c271548918babf3600239c))
* **discovery:** auto-discover repos by GitHub topic tag ([#41](https://github.com/theburrowhub/heimdallm/issues/41)) ([17f91fc](https://github.com/theburrowhub/heimdallm/commit/17f91fcf5690c7446b0e07514ca775400e4e8633))
* DMG bonito con create-dmg, background personalizable en assets/dmg-background.png ([7fec3b4](https://github.com/theburrowhub/heimdallm/commit/7fec3b4efa1dd47b37ed33a926bae4bc8470ca6d))
* **docker:** web UI service in compose + make setup ([#68](https://github.com/theburrowhub/heimdallm/issues/68)) ([d81b7e8](https://github.com/theburrowhub/heimdallm/commit/d81b7e80c1ed26498c110ae7a07f7a0895d4c199))
* **executor:** add Comments to PRContext with placeholder and append fallback ([1f99180](https://github.com/theburrowhub/heimdallm/commit/1f9918063b9c25256668e2d8392901a6e67dae81))
* **executor:** AI CLI detection, execution, and JSON parsing ([98164a6](https://github.com/theburrowhub/heimdallm/commit/98164a694ba391d094354bb2d9b9e17a155b4316))
* flags Claude avanzados en pestaña Agents — effort, permission-mode, bare, etc. ([6125d3b](https://github.com/theburrowhub/heimdallm/commit/6125d3b0f0625579fbaa556ab206cf517faebd63))
* flags como chips editables + Save con feedback visual en Agents ([59d8541](https://github.com/theburrowhub/heimdallm/commit/59d8541a3bedc650097e5129ef051853f1994bfd))
* Flutter issue tracking views + daemon endpoints ([#28](https://github.com/theburrowhub/heimdallm/issues/28), [#29](https://github.com/theburrowhub/heimdallm/issues/29)) ([#46](https://github.com/theburrowhub/heimdallm/issues/46)) ([af0dcb3](https://github.com/theburrowhub/heimdallm/commit/af0dcb34e4a8ac29c8efcb5fb96bd874a0afec41))
* Flutter Web replaces SvelteKit web_ui ([#125](https://github.com/theburrowhub/heimdallm/issues/125)) ([#126](https://github.com/theburrowhub/heimdallm/issues/126)) ([c226e97](https://github.com/theburrowhub/heimdallm/commit/c226e97a980db50a1af1efbc1083ba2a5400a1ec))
* **flutter:** Activity log tab with timeline, filters, and date picker ([#124](https://github.com/theburrowhub/heimdallm/issues/124)) ([7f2f47c](https://github.com/theburrowhub/heimdallm/commit/7f2f47c4f2de3d8a7661bf9605953394d766bbc0))
* **flutter:** categorize prompts into PR Review, Issue Triage, Development ([#122](https://github.com/theburrowhub/heimdallm/issues/122)) ([ea96303](https://github.com/theburrowhub/heimdallm/commit/ea963034c064263667eea332e8b25663040c6b32))
* **flutter:** LogsScreen con SSE streaming y auto-scroll inteligente ([a56b5a4](https://github.com/theburrowhub/heimdallm/commit/a56b5a4198ce78b460038d1db39f8d09da7710ff))
* **flutter:** preset templates for Issue Triage & Development tabs ([#204](https://github.com/theburrowhub/heimdallm/issues/204)) ([aacdba8](https://github.com/theburrowhub/heimdallm/commit/aacdba8614c77255472aa68c324f1b9bd19f3dd9))
* **flutter:** unified Activity view with advanced filters ([#109](https://github.com/theburrowhub/heimdallm/issues/109)) ([93aa0a4](https://github.com/theburrowhub/heimdallm/commit/93aa0a4a419d5049d7f65429cffec5da78697291))
* generación automática de iconos desde source 1024x1024 ([be00756](https://github.com/theburrowhub/heimdallm/commit/be00756739512d7e4bd6525fbd49d02dc80aa3cd))
* **github:** add Comment type and FetchComments for PR discussion context ([93b0247](https://github.com/theburrowhub/heimdallm/commit/93b02479d06163e5263271210f31c40476cd92c2))
* **github:** add SetPRReviewers, AddLabels, SetAssignees methods ([#56](https://github.com/theburrowhub/heimdallm/issues/56)) ([e8c1937](https://github.com/theburrowhub/heimdallm/commit/e8c1937ce9c8514066d37547395e168bea915711))
* **github:** API client for fetching PRs and diffs ([6aca63d](https://github.com/theburrowhub/heimdallm/commit/6aca63d8a5dd67aac7bbc0641cca7db86b2782c8))
* **heimdallr:** first-run setup UI — token Keychain, config desde la app, nombre Heimdallr ([1404c78](https://github.com/theburrowhub/heimdallm/commit/1404c78bf307d539829565f58d8b4b102c2236d5))
* implement [#137](https://github.com/theburrowhub/heimdallm/issues/137) — feat: heimdallm-cli — CLI client to monitor and interact with the daemon ([#157](https://github.com/theburrowhub/heimdallm/issues/157)) ([8c5a2cf](https://github.com/theburrowhub/heimdallm/commit/8c5a2cf137e8226503eb182e2fe7f23bf27ca4a6))
* implement [#158](https://github.com/theburrowhub/heimdallm/issues/158) — feat: auto_implement PRs should have LLM-generated descriptions ([#171](https://github.com/theburrowhub/heimdallm/issues/171)) ([e8930e0](https://github.com/theburrowhub/heimdallm/commit/e8930e09f4cfacdc85887eca08cb087f725c16ab))
* implement [#159](https://github.com/theburrowhub/heimdallm/issues/159) — feat: default PR metadata + per-org group overrides ([#161](https://github.com/theburrowhub/heimdallm/issues/161)) ([b46607d](https://github.com/theburrowhub/heimdallm/commit/b46607d3462c5fafcbbb13383efadc3ec32953b4))
* implement [#162](https://github.com/theburrowhub/heimdallm/issues/162) — feat: integrate GoReleaser for CLI binaries in release workflow ([#164](https://github.com/theburrowhub/heimdallm/issues/164)) ([caf0a3e](https://github.com/theburrowhub/heimdallm/commit/caf0a3eabce457bada2eeefd7e1f69c2bd9a6411))
* implement [#169](https://github.com/theburrowhub/heimdallm/issues/169) — bug: GoReleaser fails to publish Homebrew formula to homebrew-tap ([#174](https://github.com/theburrowhub/heimdallm/issues/174)) ([e474a4b](https://github.com/theburrowhub/heimdallm/commit/e474a4bedeb9b53893e2f495c01f982d73a7634e))
* implement [#170](https://github.com/theburrowhub/heimdallm/issues/170) — feat: heimdallm-cli should auto-discover daemon token and support config file ([#186](https://github.com/theburrowhub/heimdallm/issues/186)) ([3918c9f](https://github.com/theburrowhub/heimdallm/commit/3918c9f4681d4299cdf639e6703fb18f292f47d5))
* implement [#188](https://github.com/theburrowhub/heimdallm/issues/188) — fix(cli): activity feed should clarify event type (PR/Issue) and hide [#0](https://github.com/theburrowhub/heimdallm/issues/0) ([#193](https://github.com/theburrowhub/heimdallm/issues/193)) ([c5d7047](https://github.com/theburrowhub/heimdallm/commit/c5d7047ccbaea7636293318d863efa0c929687c9))
* implement [#189](https://github.com/theburrowhub/heimdallm/issues/189) — fix(cli): PRs tab should only show Heimdallm-reviewed PRs ([#195](https://github.com/theburrowhub/heimdallm/issues/195)) ([a259ce3](https://github.com/theburrowhub/heimdallm/commit/a259ce3c67e83e17354ced85a91a7ea003dad0d5))
* implement [#190](https://github.com/theburrowhub/heimdallm/issues/190) — fix(cli): Issues tab should only show Heimdallm-processed issues ([#210](https://github.com/theburrowhub/heimdallm/issues/210)) ([d8fff3b](https://github.com/theburrowhub/heimdallm/commit/d8fff3b7cd3a5909a99472f3746875ac6d7ef14f))
* implement [#191](https://github.com/theburrowhub/heimdallm/issues/191) — feat(cli): add Logs tab to dashboard with structured process view ([#199](https://github.com/theburrowhub/heimdallm/issues/199)) ([b58b6e4](https://github.com/theburrowhub/heimdallm/commit/b58b6e45b6f2da57d8ccd31806275c4329d79398))
* implement [#192](https://github.com/theburrowhub/heimdallm/issues/192) — fix(cli): dashboard tabs need scrolling + config tab breaks on small terminals ([e558048](https://github.com/theburrowhub/heimdallm/commit/e558048ebc73dab2e75fea9d299c77c2edfe7cd6))
* instancia única, hide-to-tray y directorio visible en repo list ([01d6af0](https://github.com/theburrowhub/heimdallm/commit/01d6af0dee72bab0dc5049524554991c878b3858))
* **issues:** auto_implement pipeline — branch, commit, PR ([#45](https://github.com/theburrowhub/heimdallm/issues/45)) ([1186af4](https://github.com/theburrowhub/heimdallm/commit/1186af4e575bbe76c6b1d76feae5693e97fef4a7))
* **issues:** configurable prompts for auto_implement ([#55](https://github.com/theburrowhub/heimdallm/issues/55)) ([#63](https://github.com/theburrowhub/heimdallm/issues/63)) ([28b6a60](https://github.com/theburrowhub/heimdallm/commit/28b6a6005404e8ab106552443c59f76720b3e90b))
* **issues:** configurable prompts for issue triage ([#53](https://github.com/theburrowhub/heimdallm/issues/53)) ([#57](https://github.com/theburrowhub/heimdallm/issues/57)) ([ba2ea6d](https://github.com/theburrowhub/heimdallm/commit/ba2ea6d7e5bddc493810ccd72c1c8d1202a5f757))
* **issues:** GitHub client — FetchIssues with classification & priority sort ([#43](https://github.com/theburrowhub/heimdallm/issues/43)) ([4f9c574](https://github.com/theburrowhub/heimdallm/commit/4f9c574b76d8b20e910945d932220fe003f127d6))
* **issues:** integrate issue polling into daemon cycle ([#28](https://github.com/theburrowhub/heimdallm/issues/28)) ([#50](https://github.com/theburrowhub/heimdallm/issues/50)) ([4acfc25](https://github.com/theburrowhub/heimdallm/commit/4acfc25ff141896f01fb760e6db30d26edf1bdb0))
* **issues:** issue dependencies + auto-promote when blockers close ([#93](https://github.com/theburrowhub/heimdallm/issues/93)) ([6823967](https://github.com/theburrowhub/heimdallm/commit/68239676ab31fdbbd1bcde53119add5a355b82b2))
* **issues:** review_only triage pipeline + fetcher ([#44](https://github.com/theburrowhub/heimdallm/issues/44)) ([14c276f](https://github.com/theburrowhub/heimdallm/commit/14c276f7ba84e0dee55ba6502930248ebf78f4f2))
* **issues:** SQLite schema + config surface for issue tracking ([#42](https://github.com/theburrowhub/heimdallm/issues/42)) ([cad4445](https://github.com/theburrowhub/heimdallm/commit/cad4445823defae6de89dd99eb37c45fe52d41e1))
* **issues:** sub-issues support + promotion robustness (closes [#94](https://github.com/theburrowhub/heimdallm/issues/94), [#97](https://github.com/theburrowhub/heimdallm/issues/97)) ([#98](https://github.com/theburrowhub/heimdallm/issues/98)) ([6831393](https://github.com/theburrowhub/heimdallm/commit/6831393aa96063ba1757580e48bb3bdc8205c5c4))
* **logs:** UI estilo terminal — monospace, colores por nivel, wrap toggle ([631b717](https://github.com/theburrowhub/heimdallm/commit/631b717c7e5e13850dc11dc1e38686ceb3ebf997))
* **main:** app entry point with daemon lifecycle and router ([6a3f539](https://github.com/theburrowhub/heimdallm/commit/6a3f539266c64a0c6be51e75845fb9ef94754ae9))
* make release-local — firma local con Developer ID, notarización y GitHub release ([551e8ae](https://github.com/theburrowhub/heimdallm/commit/551e8aec9ddb34bf0ed3c88b15892f1e02842d12))
* **make:** add `make up-build` for local-source rebuild-and-start ([#89](https://github.com/theburrowhub/heimdallm/issues/89)) ([4b88603](https://github.com/theburrowhub/heimdallm/commit/4b886037145bc9c6ae8c535a29c929daa1cb6364))
* métricas de tiempo de revisión en Stats ([2c6c431](https://github.com/theburrowhub/heimdallm/commit/2c6c43111bcf64602a2126cda692430ff23788e4))
* **models:** PR, Review, Issue, AppConfig with json_serializable ([5e8a2f7](https://github.com/theburrowhub/heimdallm/commit/5e8a2f7141130cea7ae322466b44dc8988be3888))
* modos de revisión configurable — single (un comentario) y multi (un comentario por issue) ([a2564bb](https://github.com/theburrowhub/heimdallm/commit/a2564bb2aee4b472a3866a1a1368c6546f80680c))
* pantalla de error con mensaje claro, hint y botón Retry cuando el daemon no arranca ([84edfe3](https://github.com/theburrowhub/heimdallm/commit/84edfe3677632782f0c2e7c4a8fed2655ef3a330))
* per-category active prompt (PR Review / Issue Triage / Development) ([#214](https://github.com/theburrowhub/heimdallm/issues/214)) ([eea4061](https://github.com/theburrowhub/heimdallm/commit/eea406185e3005f053fea6b6cf8667ccda5c4bd8))
* **pipeline:** inject PR comments into AI prompt for full discussion context ([8a39fb7](https://github.com/theburrowhub/heimdallm/commit/8a39fb70b1eee35be536f655210d58c9cd769999))
* **pipeline:** review orchestration with interfaces for testability ([42fba3e](https://github.com/theburrowhub/heimdallm/commit/42fba3e8199613a186fd6ca7213a0e40bc9f023e))
* **pr-detail:** split-panel PR review screen ([32ce5cb](https://github.com/theburrowhub/heimdallm/commit/32ce5cb39d19c866c2f45cdf783d7dae37b9badf))
* prompt por repo en Repositories, PRs ordenadas pendiente→issues→resueltas, secciones colapsables ([6d5e511](https://github.com/theburrowhub/heimdallm/commit/6d5e5110e1639bd0fdf0b48eb05d4b9b873d2bfd))
* **providers:** Riverpod providers for PRs, detail, and config ([c2244b4](https://github.com/theburrowhub/heimdallm/commit/c2244b4274c378e9b6fc3b18e86edf685deacf2a))
* rediseño menú systray — limpio, orientado a acción ([938af0f](https://github.com/theburrowhub/heimdallm/commit/938af0f1dbd6949b5374223b6e5405ae580452b8))
* rename project from Heimdallr to Heimdallm (Heimdall + LLM) ([#35](https://github.com/theburrowhub/heimdallm/issues/35)) ([c3a6de5](https://github.com/theburrowhub/heimdallm/commit/c3a6de53c01ce5bf88b92e5ee9f19187ea9e825a)), closes [#22](https://github.com/theburrowhub/heimdallm/issues/22)
* RepoDetailScreen + per-repo issue tracking config ([#99](https://github.com/theburrowhub/heimdallm/issues/99)) ([ffe7890](https://github.com/theburrowhub/heimdallm/commit/ffe78905adca581411e3c4135deb2202617ad2eb))
* repos agrupados por org + persistencia de repos no monitored ([1e411ff](https://github.com/theburrowhub/heimdallm/commit/1e411ff7e5d88e23d00ad0ac338a2cf55e5599b1))
* repos tab — filters, grid view, bulk bar, auto-discovery ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#139](https://github.com/theburrowhub/heimdallm/issues/139)) ([e17a6bf](https://github.com/theburrowhub/heimdallm/commit/e17a6bf32136e551e71d08425b9db6b3b079f432))
* Repositories view — filters, auto-discover, grid toggle ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#133](https://github.com/theburrowhub/heimdallm/issues/133)) ([5e6790a](https://github.com/theburrowhub/heimdallm/commit/5e6790a85a3707d3adf334218b86d13712ff4465))
* reviews publicadas en GitHub, no re-review si PR no cambió, retry si falla publicación ([6f874ce](https://github.com/theburrowhub/heimdallm/commit/6f874cef0e396c57792fa363bc8e6d7bb7cce379))
* scheduler, macOS notifications, and Keychain token storage ([6e5d50c](https://github.com/theburrowhub/heimdallm/commit/6e5d50cb24d8d9c73e358d6a3d5690adf358ba80))
* **scheduler:** add Pipeline orchestrator wiring 3 tiers ([c9692af](https://github.com/theburrowhub/heimdallm/commit/c9692af309907deea3233b4c2a999e42edabc24c))
* **scheduler:** add priority queue with exponential backoff ([b67a7b5](https://github.com/theburrowhub/heimdallm/commit/b67a7b52a37b2044c03313e23e718c3ad21896fc))
* **scheduler:** add shared rate limiter with tier priorities ([0641b8a](https://github.com/theburrowhub/heimdallm/commit/0641b8a5f3f445cfa71c85c0f7d5d349c3c950db))
* **scheduler:** add Tier 1 discovery goroutine ([5ca7342](https://github.com/theburrowhub/heimdallm/commit/5ca7342681a3d066d847c09a7cda58a346a9e9ac))
* **scheduler:** add Tier 2 per-repo processing goroutine ([6f608c4](https://github.com/theburrowhub/heimdallm/commit/6f608c4f098535e008be1fd0f2c3edaa9f681fbe))
* **scheduler:** add Tier 3 per-item watch with backoff ([6ac4203](https://github.com/theburrowhub/heimdallm/commit/6ac4203f798ae66d643c72134985879d458d79cd))
* selector de ordenación en Reviews — Priority / Newest ([e45a2db](https://github.com/theburrowhub/heimdallm/commit/e45a2dbc91dfdb189fcf9a94cdb31914517472b4))
* **server:** REST handlers and SSE endpoint ([d20bbf2](https://github.com/theburrowhub/heimdallm/commit/d20bbf2434c86716dfb7b30b2c13f8afdf34af38))
* show GitHub review decision badge on PR list + detail ([#101](https://github.com/theburrowhub/heimdallm/issues/101)) ([0ad6eec](https://github.com/theburrowhub/heimdallm/commit/0ad6eecb84b44c77c1b79500c33d0a6e6f9a26bf))
* soporte Linux completo — credenciales, plataforma Flutter, .deb/.rpm/.AppImage ([11e63e9](https://github.com/theburrowhub/heimdallm/commit/11e63e9b477ac2b585839493c5f73b4f72e759f2))
* **sse+daemon:** SSE stream client and daemon lifecycle manager ([9227f8b](https://github.com/theburrowhub/heimdallm/commit/9227f8b45ca00c8f4c923fba81d1cf6303f13cd2))
* **sse:** fan-out SSE broker for real-time events ([ceb5996](https://github.com/theburrowhub/heimdallm/commit/ceb59969eaea9e846d744451e4e5b0facff9276a))
* Stats filters — org and repo multi-select ([#110](https://github.com/theburrowhub/heimdallm/issues/110)) ([#127](https://github.com/theburrowhub/heimdallm/issues/127)) ([eb0fc78](https://github.com/theburrowhub/heimdallm/commit/eb0fc7849054dde9fd9d958208b01bfdce6f3a2d))
* **store:** SQLite store with PR, review, and config CRUD ([56cedd4](https://github.com/theburrowhub/heimdallm/commit/56cedd415d955866eea4ce321cfee2fd68a94738))
* systray menu rico con My PRs, My Reviews, Repositories, View on GH, Review Now ([1a6f1cc](https://github.com/theburrowhub/heimdallm/commit/1a6f1cc2659f4883b5e4cd7b8e2f470590f5afbf))
* tab Agents con prompts personalizados, fix Repositories (GET /config real), placeholders {title}{diff}etc ([e5a2530](https://github.com/theburrowhub/heimdallm/commit/e5a253015174edf5fc73208431c577700ec513f8))
* tab Agents, directorio local por repo y config por agente CLI ([1fe0c67](https://github.com/theburrowhub/heimdallm/commit/1fe0c67cd20de22a21e2a47e64e77a32cb579f14))
* tab Prompts con presets (Security/Performance/Architecture/etc), instrucciones vs template completo ([e13733d](https://github.com/theburrowhub/heimdallm/commit/e13733d766feda03e0c285783af83a02b2c11bb3))
* unify heimdallr + heimdallr-docker, rename to heimdallm ([#21](https://github.com/theburrowhub/heimdallm/issues/21)) ([e4d3f9d](https://github.com/theburrowhub/heimdallm/commit/e4d3f9d356748373b35838d677459db55db83cd2))
* **web_ui:** dark mode with system / light / dark toggle ([#74](https://github.com/theburrowhub/heimdallm/issues/74)) ([45cc987](https://github.com/theburrowhub/heimdallm/commit/45cc987caedbdbd08ccd94010ad4542d0d4562da))
* **web_ui:** reuse Heimdallm app icon in header + favicon ([#85](https://github.com/theburrowhub/heimdallm/issues/85)) ([53b439e](https://github.com/theburrowhub/heimdallm/commit/53b439e43335199c81d8b9eb81bdfc226c6bd652))
* **web_ui:** scaffold SvelteKit + API/SSE clients ([#30](https://github.com/theburrowhub/heimdallm/issues/30)) ([#60](https://github.com/theburrowhub/heimdallm/issues/60)) ([2ae3049](https://github.com/theburrowhub/heimdallm/commit/2ae30499b67d36cd782419ed1e33e3a37453038e))
* **web-ui:** Config, Agents and Logs routes ([#66](https://github.com/theburrowhub/heimdallm/issues/66)) ([142f87f](https://github.com/theburrowhub/heimdallm/commit/142f87fd1a85154b7ebdd2af0646d99df249fe7d))
* **web:** native browser notifications for review events ([#129](https://github.com/theburrowhub/heimdallm/issues/129)) ([87e63f9](https://github.com/theburrowhub/heimdallm/commit/87e63f94b3162d420f99a631171ef2ef929ecc38))
* **widgets:** SeverityBadge, Toast, GoRouter, and screen stubs ([de95d43](https://github.com/theburrowhub/heimdallm/commit/de95d43cfd4d7cead531aa44c9a8bd5a382af767))


### Bug Fixes

* abrir en /config cuando daemon no corre, navegar a dashboard tras setup ([bd741f0](https://github.com/theburrowhub/heimdallm/commit/bd741f065d723628efe9e67fc68de2d6bcab56be))
* add git to Docker runtime image for auto_implement ([#146](https://github.com/theburrowhub/heimdallm/issues/146)) ([fe78431](https://github.com/theburrowhub/heimdallm/commit/fe784316ebdf2bedb1ad024e2c66acc504b159d1)), closes [#143](https://github.com/theburrowhub/heimdallm/issues/143)
* add SSH client and agent forwarding for auto_implement ([#149](https://github.com/theburrowhub/heimdallm/issues/149)) ([00b12b1](https://github.com/theburrowhub/heimdallm/commit/00b12b111c9f5f4679e9e387d9e6949f12672113)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)
* address round-2 reviews — deduplicate SortMode, document TOCTOU + queue concurrency ([f930248](https://github.com/theburrowhub/heimdallm/commit/f93024836c455a184a52da38a2c3b6ea7732d3a4))
* añadir ValidateExtraFlags a executor (reemplaza PR [#15](https://github.com/theburrowhub/heimdallm/issues/15) con conflicto) ([6d216f0](https://github.com/theburrowhub/heimdallm/commit/6d216f09ec381afbae4968bf1c65af7a373e64e0))
* applicationShouldTerminateAfterLastWindowClosed = false — tray app no sale al cerrar ventana ([7cf48cd](https://github.com/theburrowhub/heimdallm/commit/7cf48cd8cd48e43fd408b9b1af0bdd521275de4e))
* auto-review no disparaba con muchos repos — query GitHub demasiado larga ([5ef747b](https://github.com/theburrowhub/heimdallm/commit/5ef747bfdf8da874273bfdab19806fda9a2e5fd8))
* botón atrás en todas las vistas, notificaciones navegan a PR detail con pr_id ([2fa9e7f](https://github.com/theburrowhub/heimdallm/commit/2fa9e7f687e15035ef334aa6bc15a0b84370b0cd))
* botón atrás siempre visible, fallback a dashboard si no hay stack ([6054783](https://github.com/theburrowhub/heimdallm/commit/6054783eab1b2696d891bece240fa28b0341ecf5))
* botón Review/Re-review, feedback de errores y retención persistente ([8791918](https://github.com/theburrowhub/heimdallm/commit/8791918b3e15bbcab6d938e18e7a2298623e8bd8))
* capturar stdout en errores del executor — claude --bare escribe a stdout ([db8de35](https://github.com/theburrowhub/heimdallm/commit/db8de351efc1ec045f5026dea85ff0616b9c036e))
* **ci:** consolidate build jobs into release.yml ([#65](https://github.com/theburrowhub/heimdallm/issues/65)) ([3c7d1ea](https://github.com/theburrowhub/heimdallm/commit/3c7d1ea653d56d254317021698828fd4afff4cc1))
* claude falla con exit 1 — ejecutar via login shell para heredar ANTHROPIC_API_KEY ([6c8d34e](https://github.com/theburrowhub/heimdallm/commit/6c8d34ed596efab910d192b2521b7f47cb493a93))
* **cli:** logs.go assignment mismatch — formatSSEData returns 2 values ([10b2d22](https://github.com/theburrowhub/heimdallm/commit/10b2d22231c6dc956c96d13dd5279ff3350ecdd9))
* codesign CI preserva entitlements, main() captura errores de init, daemon path con debugPrint ([26595ea](https://github.com/theburrowhub/heimdallm/commit/26595eac37e55dfa8c2db4fa673a8bd200f3a2fa))
* config perdida entre compilaciones — dev-stop mata UI + skip single-instance en debug ([5ce0dee](https://github.com/theburrowhub/heimdallm/commit/5ce0dee25a3119c10f59feaa8b3dd094edec2c4c))
* config save + reload resilience (three linked bugs) ([#100](https://github.com/theburrowhub/heimdallm/issues/100)) ([d018754](https://github.com/theburrowhub/heimdallm/commit/d018754fe15cccdbefde5aca45bcf1d43cae1cd1))
* curly braces en _setError (flutter analyze) ([455b984](https://github.com/theburrowhub/heimdallm/commit/455b9848ebefad244b17c3547e771c64545bec28))
* daemon arranca sin repos, recarga config via POST /reload, dashboard sin panic ([b591612](https://github.com/theburrowhub/heimdallm/commit/b59161209b5f5a5d77d4916386eed99bf0aa9f0a))
* daemon en ProcessStartMode.detached — sobrevive al cierre de Flutter ([e9e3d82](https://github.com/theburrowhub/heimdallm/commit/e9e3d825e807e778fdf657c5f0d2fb340f8481ed))
* **daemon:** accept read-only fields in PUT /config so web UI saves don't 400 ([#87](https://github.com/theburrowhub/heimdallm/issues/87)) ([4a49c96](https://github.com/theburrowhub/heimdallm/commit/4a49c9647f4298c4badcdb66e424473d28329f45)), closes [#86](https://github.com/theburrowhub/heimdallm/issues/86)
* **daemon:** address all review feedback on multi-tier pipeline ([32c58f8](https://github.com/theburrowhub/heimdallm/commit/32c58f88f5faee14790f6fb3420c5d497b19a617))
* **daemon:** harden store-layer merge — atomic, strict reload, drop server_port ([#82](https://github.com/theburrowhub/heimdallm/issues/82)) ([4cec262](https://github.com/theburrowhub/heimdallm/commit/4cec2629f1c9a54b03d542752b5fce2b16ae8dc8))
* **daemon:** make /logs stream work under Docker ([#76](https://github.com/theburrowhub/heimdallm/issues/76)) ([6fbd26c](https://github.com/theburrowhub/heimdallm/commit/6fbd26c397f80adcfb297f20e7ae76edd8dc2af3))
* **daemon:** make PUT /config persist — third precedence layer (store &gt; env &gt; TOML) ([#80](https://github.com/theburrowhub/heimdallm/issues/80)) ([61f8fa4](https://github.com/theburrowhub/heimdallm/commit/61f8fa4c3851fa9d7b5ac43f8119fb3f13361c18)), closes [#79](https://github.com/theburrowhub/heimdallm/issues/79)
* **daemon:** serialise reloads, floor watch interval, log issue changes ([7606831](https://github.com/theburrowhub/heimdallm/commit/760683176743bfb2decc6814b8b58dade2367a5b))
* **daemon:** stop processDiscoveredRepos clobbering non_monitored ([#183](https://github.com/theburrowhub/heimdallm/issues/183)) ([#184](https://github.com/theburrowhub/heimdallm/issues/184)) ([072d2ee](https://github.com/theburrowhub/heimdallm/commit/072d2eedbc78870d9b94dc11407ec4f2354160f8))
* **daemon:** write api_token with world-readable perms (0644) ([#72](https://github.com/theburrowhub/heimdallm/issues/72)) ([6f8efbe](https://github.com/theburrowhub/heimdallm/commit/6f8efbea00d3c0e9ff5526c269b5c45dfaa027e7)), closes [#71](https://github.com/theburrowhub/heimdallm/issues/71)
* dedup PR reviews by HEAD commit SHA ([#151](https://github.com/theburrowhub/heimdallm/issues/151)) ([d16e51e](https://github.com/theburrowhub/heimdallm/commit/d16e51e5992c707124c0aa911414882a855dde03))
* desactivar app sandbox (bloquea Process.start), simplificar make dev ([408596f](https://github.com/theburrowhub/heimdallm/commit/408596fd11931283c85198320c5f906daa59c912))
* dialog prompts usa SizedBox en lugar de ConstrainedBox para evitar unbounded height ([862dde4](https://github.com/theburrowhub/heimdallm/commit/862dde411ce129f3d7d8e67c24cf5b1767a5905a))
* **discovery:** add non_monitored blacklist, org inference, and count drop warning ([#47](https://github.com/theburrowhub/heimdallm/issues/47)) ([320634d](https://github.com/theburrowhub/heimdallm/commit/320634dfc5a23f403b7dff671c02ffd531c2f35c)), closes [#39](https://github.com/theburrowhub/heimdallm/issues/39)
* **docker:** correct web service build context ([5623c52](https://github.com/theburrowhub/heimdallm/commit/5623c52c99301ae6107ae1b6630e849e5d1d56f0))
* **docker:** forward HEIMDALLM_ISSUE_* + HEIMDALLM_DISCOVERY_* env vars ([#96](https://github.com/theburrowhub/heimdallm/issues/96)) ([310c048](https://github.com/theburrowhub/heimdallm/commit/310c048deea31d4505c97545fafbc87637dece00))
* excluir PRs sin repo del dashboard ([dfcc280](https://github.com/theburrowhub/heimdallm/commit/dfcc280ad775f3059bef41a94bc5ce1df9f775a7))
* executor busca CLI en login shell — /opt/homebrew/bin invisible desde GUI ([a811fe3](https://github.com/theburrowhub/heimdallm/commit/a811fe31da00fcdbe078bc811224a14dfc0a3ff7))
* **executor,github:** restore PATH correctly, per-CLI args, proper URL encoding ([72bedc7](https://github.com/theburrowhub/heimdallm/commit/72bedc7cc77ff225b865e0220f6dae5e6695c972))
* **executor:** add opencode CLI support in buildArgs ([#62](https://github.com/theburrowhub/heimdallm/issues/62)) ([8ef0a7b](https://github.com/theburrowhub/heimdallm/commit/8ef0a7b90c72db15ffe544debea1bbd9b3081102))
* FetchPRs sin repos busca todas las PRs del usuario, sin guard vacío ([37a0d9d](https://github.com/theburrowhub/heimdallm/commit/37a0d9d2d359d9c139113661c60ec14d36be0222))
* **flutter:** address review — dead params, dedup, cursor, ref.read ([0342ad7](https://github.com/theburrowhub/heimdallm/commit/0342ad720c018a31f0b8473c169e1884d14d7f7a))
* **flutter:** inline sort+filters bar, fix popup width, remove unused _SortButton ([b1142fb](https://github.com/theburrowhub/heimdallm/commit/b1142fb17d9b480bf39fbd50e405585acf57d7cb))
* **flutter:** persist Activity sort preference across sessions ([#108](https://github.com/theburrowhub/heimdallm/issues/108)) ([87162cf](https://github.com/theburrowhub/heimdallm/commit/87162cfecfc5c6fa89e20b2bd4b71453ba6abeb8))
* **flutter:** reconcile reviewing-PR spinner against PR list ([#198](https://github.com/theburrowhub/heimdallm/issues/198)) ([66ecea4](https://github.com/theburrowhub/heimdallm/commit/66ecea44236bee1ba89d39a33e42790ec14fc7af))
* **flutter:** replace popup menu with styled dialog for org/repo filters ([bd995a6](https://github.com/theburrowhub/heimdallm/commit/bd995a6d1ece93c07ac419df82cee3090da1c08e))
* **flutter:** replace StateProvider with Notifier for sort persistence ([66064b5](https://github.com/theburrowhub/heimdallm/commit/66064b546a1e0295345690da144e25091cd53d24))
* **flutter:** show auto-detected local_dir badge in grid and list tiles ([#182](https://github.com/theburrowhub/heimdallm/issues/182)) ([77063e2](https://github.com/theburrowhub/heimdallm/commit/77063e2f46e6c3efeeaf4f6cab0921860b8d6dbc))
* **flutter:** SSE disconnect closes subscription, triggerReview as Notifier ([0389569](https://github.com/theburrowhub/heimdallm/commit/0389569b5a2eb50a481a72fc040a370a23032ab6))
* **flutter:** use Notifier for sort persistence (review feedback [#115](https://github.com/theburrowhub/heimdallm/issues/115)) ([c9fe717](https://github.com/theburrowhub/heimdallm/commit/c9fe717e53972a62846cedb980503830d1d3ff36))
* gh CLI lookup via login shell y paths hardcodeados, sin validación de repos ([7e4f228](https://github.com/theburrowhub/heimdallm/commit/7e4f22889e768c684b7dff5a8e5eb152ddfefb9c))
* import DaemonLifecycle en main.dart, _daemonBinaryPath delega sin duplicar lógica ([2d8791c](https://github.com/theburrowhub/heimdallm/commit/2d8791ce0e2501681ba0315edeed59059e3c54c9))
* layout tile PR, orden severidades y spinner de revisión en curso ([fc43e9e](https://github.com/theburrowhub/heimdallm/commit/fc43e9ec8b48ba7e49be909eab1ef44461bae7b8))
* Linux taskbar icon not showing on GNOME ([#10](https://github.com/theburrowhub/heimdallm/issues/10)) ([#11](https://github.com/theburrowhub/heimdallm/issues/11)) ([d2a1865](https://github.com/theburrowhub/heimdallm/commit/d2a1865324e5d8f6f8e8ee3f1498647a13a1fbf3))
* **logs:** leer stderr log + header auth correcto en SseClient ([8958f33](https://github.com/theburrowhub/heimdallm/commit/8958f339348659459a315b6f014b542f635723f9))
* **main:** remove dead broker field, stop broker on shutdown, modern launchctl, ParseDuration ([1c8acfe](https://github.com/theburrowhub/heimdallm/commit/1c8acfe96029ea497fabc8aeb5571d52e0102cb6))
* make run-linux usable end-to-end (HOME, token, gh CLI) ([#118](https://github.com/theburrowhub/heimdallm/issues/118)) ([53f72ce](https://github.com/theburrowhub/heimdallm/commit/53f72cee799fcfe9957c2aee48c6b647fe281614))
* no pasar stdin por el login shell — consumía el prompt enviado a claude ([d0347c7](https://github.com/theburrowhub/heimdallm/commit/d0347c73d54e9c1419d68d61060106e0133b368c))
* nombre Heimdallr en ventana, icono en menubar macOS, splash sin timeout ([d0e3caf](https://github.com/theburrowhub/heimdallm/commit/d0e3caf83a53302f3eb6e562d9a797b21a948d1e))
* normalizar strings vacíos a null en repo_overrides del config ([4cd53de](https://github.com/theburrowhub/heimdallm/commit/4cd53de2aeb02c3a0b3c618060dfb93561ab109d))
* notificaciones solo desde Flutter, no parpadeo, layout responsive, Review funciona, Open on GitHub ([8b939a3](https://github.com/theburrowhub/heimdallm/commit/8b939a3d4827a4f9cf093340593efc7072dad08b))
* overflow en preset cards y stats bar chart ([0a75128](https://github.com/theburrowhub/heimdallm/commit/0a7512876692a69f08072bbb70a14e1b57cb219e))
* pass GitHubToken to issue pipeline RunOptions ([#142](https://github.com/theburrowhub/heimdallm/issues/142)) ([2a4126b](https://github.com/theburrowhub/heimdallm/commit/2a4126bdc0680b4e6b3a9320abd4c02df98ce8da)), closes [#141](https://github.com/theburrowhub/heimdallm/issues/141)
* patch-based config saves — eliminate silent data loss ([#144](https://github.com/theburrowhub/heimdallm/issues/144)) ([#178](https://github.com/theburrowhub/heimdallm/issues/178)) ([8836979](https://github.com/theburrowhub/heimdallm/commit/883697909a55fbdf2a87210275770f8b519d130a))
* per-repo IT implicit enable + LED consistency + PR metadata persistence ([#106](https://github.com/theburrowhub/heimdallm/issues/106)) ([5cb24ad](https://github.com/theburrowhub/heimdallm/commit/5cb24adf4c832890789bd0f89e2144e8fe936047))
* per-repo overrides lost on config save ([#138](https://github.com/theburrowhub/heimdallm/issues/138)) ([#140](https://github.com/theburrowhub/heimdallm/issues/140)) ([33a4668](https://github.com/theburrowhub/heimdallm/commit/33a4668a6c8e98a74423899e8caa290860dade01))
* platform-agnostic daemon log path in /logs/stream ([f58578b](https://github.com/theburrowhub/heimdallm/commit/f58578b98b47d7b21228dacd786fba88484c4dc3))
* PRs con repo vacío — botón deshabilitado, aviso y SSE error propagado ([3987f2e](https://github.com/theburrowhub/heimdallm/commit/3987f2ee0feed5972014bd5521c45564161d14b5))
* PRs ordenadas por fecha desc dentro de cada nivel de severidad ([9738112](https://github.com/theburrowhub/heimdallm/commit/9738112a266397c91361e120d027e43dcac24ec2))
* queries GitHub separadas por qualifier (no OR), resolve repo desde repository_url ([204eb5b](https://github.com/theburrowhub/heimdallm/commit/204eb5baa66155b81dc9547b1ba46d5ccbb9fbbd))
* re-review loop — gracia de 30s para el updated_at que GitHub cambia al postear review ([9e8006c](https://github.com/theburrowhub/heimdallm/commit/9e8006ce2883ae192457a742ef8f53424a394742))
* re-reviews no longer repeat false positives — structured review cycle context ([#92](https://github.com/theburrowhub/heimdallm/issues/92)) ([1cc96b5](https://github.com/theburrowhub/heimdallm/commit/1cc96b5ac480fe6e0132db074a9b8534387dec78))
* remove broken test files referencing unimplemented multi-token API ([#207](https://github.com/theburrowhub/heimdallm/issues/207)) ([493e0ea](https://github.com/theburrowhub/heimdallm/commit/493e0ead1dab72f51c9a12c4e7c6d0ce0e65a312))
* renombrar rutas auto-pr → heimdallr en logs y LaunchAgent ([4c13332](https://github.com/theburrowhub/heimdallm/commit/4c13332377552bfbe8e48e6c84fb833306db7ef2))
* renombrar todo a Heimdallr, make dev completo para pruebas locales ([925d267](https://github.com/theburrowhub/heimdallm/commit/925d2679fb915785084b763f75e8b6c57e2ff143))
* retention no se guardaba + SnackBar permanente en dismiss ([2f009ad](https://github.com/theburrowhub/heimdallm/commit/2f009ad4d36eeb568a52b9a50dd5eeead50540bb))
* reviews en goroutine — poll loop no bloquea durante análisis largos ([81b937d](https://github.com/theburrowhub/heimdallm/commit/81b937d2cbefcb1b53a0555d1e3a002733eebd55))
* scheduler safe double-stop, SSE unsubscribe non-blocking after shutdown ([8e7c02f](https://github.com/theburrowhub/heimdallm/commit/8e7c02f9d00e23ca6d353d816cd880d1a24327a0))
* **security:** abort startup if API token cannot be created ([f1cd314](https://github.com/theburrowhub/heimdallm/commit/f1cd314e63ac597b50fb409c0c9605c7162a8054))
* **security:** allowlist CLI names + positional arg in resolveCLIPath (issue [#2](https://github.com/theburrowhub/heimdallm/issues/2)) ([#8](https://github.com/theburrowhub/heimdallm/issues/8)) ([ac1d5d4](https://github.com/theburrowhub/heimdallm/commit/ac1d5d40871b665835a4dcc21c71505730b07235))
* **security:** authenticate mutating API endpoints with per-daemon token (issue [#3](https://github.com/theburrowhub/heimdallm/issues/3)) ([#9](https://github.com/theburrowhub/heimdallm/issues/9)) ([7a73e03](https://github.com/theburrowhub/heimdallm/commit/7a73e031eca1ce6b6b4894cf17aaa23fb20f1a0e))
* **security:** block additional credential directories from AI workdir ([c9b54a5](https://github.com/theburrowhub/heimdallm/commit/c9b54a5ef17827b0feed8e52936bf11225578293))
* **security:** catch --flag=value bypass in ValidateExtraFlags, block --permission-mode ([#18](https://github.com/theburrowhub/heimdallm/issues/18)) ([fbc59f5](https://github.com/theburrowhub/heimdallm/commit/fbc59f5cf5bcbabfd12e9b9b86a218eb722c46ea))
* **security:** corregir 3 vulnerabilidades detectadas en auditoría ([#20](https://github.com/theburrowhub/heimdallm/issues/20)) ([94ce891](https://github.com/theburrowhub/heimdallm/commit/94ce891d936a4ca9d5e7ad749a15cdf5f97a75ca))
* **security:** corregir vulnerabilidades backend daemon (C-1, C-2, A-1, A-2, A-3, M-1, M-2, M-4, M-5, B-1) ([c8a15ab](https://github.com/theburrowhub/heimdallm/commit/c8a15ab8478e45e61f66283fa66bcc1935c5ccb5))
* **security:** corregir vulnerabilidades Flutter frontend (C-3, C-4, A-7, M-9, B-3) ([6d6d619](https://github.com/theburrowhub/heimdallm/commit/6d6d6191f8b6b90be46139bfec835c4748b4f63f))
* **security:** corregir vulnerabilidades infra (A-4, A-5, A-6, M-3, M-6, M-7, M-8) ([e079e53](https://github.com/theburrowhub/heimdallm/commit/e079e534a8ad57ceadb5103ec409c899ce1d8e0f))
* **security:** escape user strings in TOML config generation (issue [#6](https://github.com/theburrowhub/heimdallm/issues/6)) ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([7acb643](https://github.com/theburrowhub/heimdallm/commit/7acb64377522ad81d48ba3079a87424437074d5b))
* **security:** limit concurrent review triggers with counting semaphore ([3befdfe](https://github.com/theburrowhub/heimdallm/commit/3befdfe9d5f755640ccbbc5d12ea34c36daedefb))
* **security:** protect cachedLogin with mutex to eliminate data race ([d47adbc](https://github.com/theburrowhub/heimdallm/commit/d47adbc6154b69f2e72d100db01f489d3e2f353f))
* **security:** remove CORS wildcard from SSE endpoint (issue [#4](https://github.com/theburrowhub/heimdallm/issues/4)) ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([65ce4b1](https://github.com/theburrowhub/heimdallm/commit/65ce4b1b4fb05815dfa352481733ae9e5ecc8040))
* **security:** require auth on GET /config and GET /agents; allowlist PUT /config keys ([#19](https://github.com/theburrowhub/heimdallm/issues/19)) ([7d72a86](https://github.com/theburrowhub/heimdallm/commit/7d72a8613b1a61acdcca5b43f3352527992bb738))
* **security:** require auth token on /me, /prs, /stats endpoints ([2eb611a](https://github.com/theburrowhub/heimdallm/commit/2eb611a40aed083337f58d0f60a394debb63c253))
* **security:** resolve symlinks in ValidateWorkDir before applying denylist ([#17](https://github.com/theburrowhub/heimdallm/issues/17)) ([a33e400](https://github.com/theburrowhub/heimdallm/commit/a33e4006deea72aa0a3afca4803ba02e82c4fb04))
* **security:** use json.Marshal instead of fmt.Sprintf for SSE event JSON ([3657923](https://github.com/theburrowhub/heimdallm/commit/3657923109c6b2c0146649eeb41fb7043ec54d36))
* **security:** validate config values in PUT /config ([406a4b0](https://github.com/theburrowhub/heimdallm/commit/406a4b04e7203441ce6c71676df4f7ca16e89775))
* **security:** validate WorkDir before setting as AI CLI working directory ([#13](https://github.com/theburrowhub/heimdallm/issues/13)) ([750abd8](https://github.com/theburrowhub/heimdallm/commit/750abd8bd9a266db7a122cea2c562e31175e9e97))
* setPreventClose desde postFrameCallback — garantiza que el window está listo ([b383daf](https://github.com/theburrowhub/heimdallm/commit/b383dafacf03011cf076057026346efdfccafb9d))
* show() directo en setupWindow — waitUntilReadyToShow no dispara en bundles de producción ([51b0142](https://github.com/theburrowhub/heimdallm/commit/51b01423812181de3128fa1909a543b9098327e3))
* simplificar detección de token gh CLI, eliminar doble llamada ([cef3738](https://github.com/theburrowhub/heimdallm/commit/cef3738d869e30d66621d7df3a653ea87d674ce8))
* single instance en todos los modos — check activo en debug + dev-stop más agresivo ([676ab7a](https://github.com/theburrowhub/heimdallm/commit/676ab7a0223889c54089ed0720d1b4865b4380dc))
* single instance via PID file — funciona en debug y producción ([c22eb21](https://github.com/theburrowhub/heimdallm/commit/c22eb21d7213cb4ec64799b5b573813efea7b708))
* single instance vía SIGUSR1 — la app lo gestiona sin depender del OS ni del Makefile ([4f72082](https://github.com/theburrowhub/heimdallm/commit/4f720822420c22c0268bf91886809e9a78c8ef3d))
* skip re-processing issues that already have an auto_implement PR ([#177](https://github.com/theburrowhub/heimdallm/issues/177)) ([a320640](https://github.com/theburrowhub/heimdallm/commit/a32064076e62568ee87a2701071aa79536876071))
* SnackBar dismiss — showCloseIcon + duration explícito en todos los snackbars ([29d9501](https://github.com/theburrowhub/heimdallm/commit/29d9501bd7be01b69d36627bd5d0060636d3b408))
* solo high severity bloquea (REQUEST_CHANGES), todo lo demás aprueba (APPROVE) ([32db204](https://github.com/theburrowhub/heimdallm/commit/32db204ba97b8a5ce8fba92eef8d7a3bf01c1a72))
* splash infinita hasta que daemon responde, sin fallback a Settings si hay token ([24e8ced](https://github.com/theburrowhub/heimdallm/commit/24e8ced64c6656643090d74a23f41cf372c8b2ea))
* SSE reconnect + sort persistente en Reviews ([40e13a5](https://github.com/theburrowhub/heimdallm/commit/40e13a599ac45d90749db449b1a6810b5b2860b7))
* **sse:** close subscriber channels on broker Stop() ([199c478](https://github.com/theburrowhub/heimdallm/commit/199c4780fa8c816b62b964af7744ceeb2883b63c))
* **sse:** enviar token de auth en SseClient — corrige 401 en /events y /logs/stream ([d6227be](https://github.com/theburrowhub/heimdallm/commit/d6227be73b61fbc885fd49b33719d2fc311ee11e))
* store auto-created PRs in SQLite with correct title ([#119](https://github.com/theburrowhub/heimdallm/issues/119)) ([de36e4d](https://github.com/theburrowhub/heimdallm/commit/de36e4defe0595def38819fb99504b61b034c1bd)), closes [#117](https://github.com/theburrowhub/heimdallm/issues/117)
* **store:** add json tags to PR and Review structs for snake_case wire format ([76a60ed](https://github.com/theburrowhub/heimdallm/commit/76a60eda55a2bed1380987a7ae09309a7b211f58))
* **store:** use SQLite datetime format, propagate time parse errors ([d121755](https://github.com/theburrowhub/heimdallm/commit/d1217553793de000625f24fefc0c295cdc7fd879))
* sudo gem install fpm — permisos en Ubuntu CI ([8c2e757](https://github.com/theburrowhub/heimdallm/commit/8c2e757c3059f3cc5471decd0d36166822cdcd3a))
* tamaño ventana, notificaciones Flutter (icono correcto + click abre PR), botón atrás ([b032ac5](https://github.com/theburrowhub/heimdallm/commit/b032ac51a671cfaf060880af2c311d2969df1d10))
* test config_test actualizado (claude movido a Agents tab) + rpm en lugar de rpm-build en CI ([9e616f6](https://github.com/theburrowhub/heimdallm/commit/9e616f6b7187c409c6d2b7ed080b2d195f218ce5))
* tray mostraba mis PRs cuando me aún no cargó — prsProvider depende de meProvider ([496d3e3](https://github.com/theburrowhub/heimdallm/commit/496d3e3fdef9f710c31f19a31dcd9b611e11a04d))
* use HTTPS with token for git fetch in CheckoutNewBranch ([#152](https://github.com/theburrowhub/heimdallm/issues/152)) ([ac9a39a](https://github.com/theburrowhub/heimdallm/commit/ac9a39ad8979ef1cfe84bd14bc443633f07a2e23)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)
* validar cli_flags de perfiles de prompt contra denylist antes de ejecutar ([faa8862](https://github.com/theburrowhub/heimdallm/commit/faa8862fa6774e3b8ff5804bb433fd11094a05a1))


### Documentation

* actualizar README, LLM guide y GitHub Pages para Linux y modos de revisión ([feab4b5](https://github.com/theburrowhub/heimdallm/commit/feab4b587cfa6bcd476c8b2247b2a225373bb1f2))
* add auto-pr design spec ([42cc246](https://github.com/theburrowhub/heimdallm/commit/42cc2466765a4e785838803ab1c13c64029c5820))
* add daemon and Flutter implementation plans ([75ba4bd](https://github.com/theburrowhub/heimdallm/commit/75ba4bd61a598a6693cb6c3b155fc4e3dbc4657d))
* add design spec for Flutter Web replacing SvelteKit web_ui ([af7a6f4](https://github.com/theburrowhub/heimdallm/commit/af7a6f44422fffce26572301ddd4b23ade28d309))
* comprehensive configuration guide ([#167](https://github.com/theburrowhub/heimdallm/issues/167)) ([25b3003](https://github.com/theburrowhub/heimdallm/commit/25b3003308a2d68f8e4676e9b07079ad803f5c62)), closes [#136](https://github.com/theburrowhub/heimdallm/issues/136)
* design spec for multi-tier polling pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([d28550a](https://github.com/theburrowhub/heimdallm/commit/d28550a2e630e9f67f8a4f947499c6179063b9e8))
* entitlements embebidos en LLM guide (sin depender del repo), hdiutil detach robusto ([508b8df](https://github.com/theburrowhub/heimdallm/commit/508b8df14839069328cdac69d062ca0a575558e0))
* Heimdallm v2 design spec — issue tracking, rename, web UI ([43b4cb6](https://github.com/theburrowhub/heimdallm/commit/43b4cb6905b01f3cb778812e0f065c30a520714f))
* implementation plan for multi-tier polling pipeline ([60147a9](https://github.com/theburrowhub/heimdallm/commit/60147a97f825d2a2e4129b0419572a49dcb8e60c))
* plan PR comments context injection ([ef214d1](https://github.com/theburrowhub/heimdallm/commit/ef214d1d0ac57449103f84308887273ae73b77c4))
* README, LLM-HOW-TO-INSTALL y GitHub Pages ([3e15bdc](https://github.com/theburrowhub/heimdallm/commit/3e15bdcc83955b6ddcbc311d1c85a7ad923389af))
* **readme:** cover three install gotchas that tripped a real user ([d8b16e9](https://github.com/theburrowhub/heimdallm/commit/d8b16e9eeb72d5d20348abf915f96f215118db75))
* **readme:** document issue pipeline, web UI, and topic discovery ([e03f3cb](https://github.com/theburrowhub/heimdallm/commit/e03f3cb05c7747acb3a1f0fffba1d1d148d26fd4))
* **readme:** document reusing host AI auth inside Docker ([f0bfe49](https://github.com/theburrowhub/heimdallm/commit/f0bfe49580990b2dfa4cf14cb0cbbc9230f151b6))
* **readme:** promote Claude OAuth path to first-class instructions ([35ec2e5](https://github.com/theburrowhub/heimdallm/commit/35ec2e522dd722daa8e4635312edf174c23b9eff))
* simplificar LLM guide — solo descargar, instalar, permitir uso ([9f5cea0](https://github.com/theburrowhub/heimdallm/commit/9f5cea00903378a0f68afb14316bb75f8d578ad5))
* spec PR comments context injection ([86a61b0](https://github.com/theburrowhub/heimdallm/commit/86a61b06c39eb6bf95a63fecc566dbf054604f4e))
* update documentation post-consolidation and rename to Heimdallm ([#37](https://github.com/theburrowhub/heimdallm/issues/37)) ([032398d](https://github.com/theburrowhub/heimdallm/commit/032398dfdd38583ef776eed2fbdee7a558fcfe0b))

## [0.4.19](https://github.com/theburrowhub/heimdallm/compare/v0.4.18...v0.4.19) (2026-04-22)


### Features

* per-category active prompt (PR Review / Issue Triage / Development) ([#214](https://github.com/theburrowhub/heimdallm/issues/214)) ([eea4061](https://github.com/theburrowhub/heimdallm/commit/eea406185e3005f053fea6b6cf8667ccda5c4bd8))

## [0.4.18](https://github.com/theburrowhub/heimdallm/compare/v0.4.17...v0.4.18) (2026-04-22)


### Features

* implement [#192](https://github.com/theburrowhub/heimdallm/issues/192) — fix(cli): dashboard tabs need scrolling + config tab breaks on small terminals ([e558048](https://github.com/theburrowhub/heimdallm/commit/e558048ebc73dab2e75fea9d299c77c2edfe7cd6))

## [0.4.17](https://github.com/theburrowhub/heimdallm/compare/v0.4.16...v0.4.17) (2026-04-22)


### Features

* **flutter:** preset templates for Issue Triage & Development tabs ([#204](https://github.com/theburrowhub/heimdallm/issues/204)) ([aacdba8](https://github.com/theburrowhub/heimdallm/commit/aacdba8614c77255472aa68c324f1b9bd19f3dd9))

## [0.4.16](https://github.com/theburrowhub/heimdallm/compare/v0.4.15...v0.4.16) (2026-04-22)


### Bug Fixes

* remove broken test files referencing unimplemented multi-token API ([#207](https://github.com/theburrowhub/heimdallm/issues/207)) ([493e0ea](https://github.com/theburrowhub/heimdallm/commit/493e0ead1dab72f51c9a12c4e7c6d0ce0e65a312))

## [0.4.15](https://github.com/theburrowhub/heimdallm/compare/v0.4.14...v0.4.15) (2026-04-22)


### Features

* implement [#188](https://github.com/theburrowhub/heimdallm/issues/188) — fix(cli): activity feed should clarify event type (PR/Issue) and hide [#0](https://github.com/theburrowhub/heimdallm/issues/0) ([#193](https://github.com/theburrowhub/heimdallm/issues/193)) ([c5d7047](https://github.com/theburrowhub/heimdallm/commit/c5d7047ccbaea7636293318d863efa0c929687c9))
* implement [#189](https://github.com/theburrowhub/heimdallm/issues/189) — fix(cli): PRs tab should only show Heimdallm-reviewed PRs ([#195](https://github.com/theburrowhub/heimdallm/issues/195)) ([a259ce3](https://github.com/theburrowhub/heimdallm/commit/a259ce3c67e83e17354ced85a91a7ea003dad0d5))
* implement [#191](https://github.com/theburrowhub/heimdallm/issues/191) — feat(cli): add Logs tab to dashboard with structured process view ([#199](https://github.com/theburrowhub/heimdallm/issues/199)) ([b58b6e4](https://github.com/theburrowhub/heimdallm/commit/b58b6e45b6f2da57d8ccd31806275c4329d79398))


### Bug Fixes

* **flutter:** reconcile reviewing-PR spinner against PR list ([#198](https://github.com/theburrowhub/heimdallm/issues/198)) ([66ecea4](https://github.com/theburrowhub/heimdallm/commit/66ecea44236bee1ba89d39a33e42790ec14fc7af))

## [0.4.14](https://github.com/theburrowhub/heimdallm/compare/v0.4.13...v0.4.14) (2026-04-22)


### Features

* implement [#169](https://github.com/theburrowhub/heimdallm/issues/169) — bug: GoReleaser fails to publish Homebrew formula to homebrew-tap ([#174](https://github.com/theburrowhub/heimdallm/issues/174)) ([e474a4b](https://github.com/theburrowhub/heimdallm/commit/e474a4bedeb9b53893e2f495c01f982d73a7634e))
* implement [#170](https://github.com/theburrowhub/heimdallm/issues/170) — feat: heimdallm-cli should auto-discover daemon token and support config file ([#186](https://github.com/theburrowhub/heimdallm/issues/186)) ([3918c9f](https://github.com/theburrowhub/heimdallm/commit/3918c9f4681d4299cdf639e6703fb18f292f47d5))


### Bug Fixes

* **daemon:** stop processDiscoveredRepos clobbering non_monitored ([#183](https://github.com/theburrowhub/heimdallm/issues/183)) ([#184](https://github.com/theburrowhub/heimdallm/issues/184)) ([072d2ee](https://github.com/theburrowhub/heimdallm/commit/072d2eedbc78870d9b94dc11407ec4f2354160f8))
* **flutter:** show auto-detected local_dir badge in grid and list tiles ([#182](https://github.com/theburrowhub/heimdallm/issues/182)) ([77063e2](https://github.com/theburrowhub/heimdallm/commit/77063e2f46e6c3efeeaf4f6cab0921860b8d6dbc))
* patch-based config saves — eliminate silent data loss ([#144](https://github.com/theburrowhub/heimdallm/issues/144)) ([#178](https://github.com/theburrowhub/heimdallm/issues/178)) ([8836979](https://github.com/theburrowhub/heimdallm/commit/883697909a55fbdf2a87210275770f8b519d130a))

## [0.4.13](https://github.com/theburrowhub/heimdallm/compare/v0.4.12...v0.4.13) (2026-04-21)


### Features

* implement [#158](https://github.com/theburrowhub/heimdallm/issues/158) — feat: auto_implement PRs should have LLM-generated descriptions ([#171](https://github.com/theburrowhub/heimdallm/issues/171)) ([e8930e0](https://github.com/theburrowhub/heimdallm/commit/e8930e09f4cfacdc85887eca08cb087f725c16ab))


### Bug Fixes

* skip re-processing issues that already have an auto_implement PR ([#177](https://github.com/theburrowhub/heimdallm/issues/177)) ([a320640](https://github.com/theburrowhub/heimdallm/commit/a32064076e62568ee87a2701071aa79536876071))

## [0.4.12](https://github.com/theburrowhub/heimdallm/compare/v0.4.11...v0.4.12) (2026-04-21)


### Features

* add Homebrew tap to GoReleaser config ([#166](https://github.com/theburrowhub/heimdallm/issues/166)) ([817054d](https://github.com/theburrowhub/heimdallm/commit/817054d79c3eaa03e671edb544ef90cfaa64eaee))


### Documentation

* comprehensive configuration guide ([#167](https://github.com/theburrowhub/heimdallm/issues/167)) ([25b3003](https://github.com/theburrowhub/heimdallm/commit/25b3003308a2d68f8e4676e9b07079ad803f5c62)), closes [#136](https://github.com/theburrowhub/heimdallm/issues/136)

## [0.4.11](https://github.com/theburrowhub/heimdallm/compare/v0.4.10...v0.4.11) (2026-04-21)


### Features

* implement [#162](https://github.com/theburrowhub/heimdallm/issues/162) — feat: integrate GoReleaser for CLI binaries in release workflow ([#164](https://github.com/theburrowhub/heimdallm/issues/164)) ([caf0a3e](https://github.com/theburrowhub/heimdallm/commit/caf0a3eabce457bada2eeefd7e1f69c2bd9a6411))

## [0.4.10](https://github.com/theburrowhub/heimdallm/compare/v0.4.9...v0.4.10) (2026-04-21)


### Features

* implement [#159](https://github.com/theburrowhub/heimdallm/issues/159) — feat: default PR metadata + per-org group overrides ([#161](https://github.com/theburrowhub/heimdallm/issues/161)) ([b46607d](https://github.com/theburrowhub/heimdallm/commit/b46607d3462c5fafcbbb13383efadc3ec32953b4))

## [0.4.9](https://github.com/theburrowhub/heimdallm/compare/v0.4.8...v0.4.9) (2026-04-21)


### Features

* implement [#137](https://github.com/theburrowhub/heimdallm/issues/137) — feat: heimdallm-cli — CLI client to monitor and interact with the daemon ([#157](https://github.com/theburrowhub/heimdallm/issues/157)) ([8c5a2cf](https://github.com/theburrowhub/heimdallm/commit/8c5a2cf137e8226503eb182e2fe7f23bf27ca4a6))

## [0.4.8](https://github.com/theburrowhub/heimdallm/compare/v0.4.7...v0.4.8) (2026-04-21)


### Features

* **config:** make AI CLI execution timeout configurable ([#156](https://github.com/theburrowhub/heimdallm/issues/156)) ([ae1ed9f](https://github.com/theburrowhub/heimdallm/commit/ae1ed9fcbfa14dd8bdefd52290cfd4d60b7360e6)), closes [#155](https://github.com/theburrowhub/heimdallm/issues/155)
* repos tab — filters, grid view, bulk bar, auto-discovery ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#139](https://github.com/theburrowhub/heimdallm/issues/139)) ([e17a6bf](https://github.com/theburrowhub/heimdallm/commit/e17a6bf32136e551e71d08425b9db6b3b079f432))


### Bug Fixes

* dedup PR reviews by HEAD commit SHA ([#151](https://github.com/theburrowhub/heimdallm/issues/151)) ([d16e51e](https://github.com/theburrowhub/heimdallm/commit/d16e51e5992c707124c0aa911414882a855dde03))

## [0.4.7](https://github.com/theburrowhub/heimdallm/compare/v0.4.6...v0.4.7) (2026-04-21)


### Bug Fixes

* use HTTPS with token for git fetch in CheckoutNewBranch ([#152](https://github.com/theburrowhub/heimdallm/issues/152)) ([ac9a39a](https://github.com/theburrowhub/heimdallm/commit/ac9a39ad8979ef1cfe84bd14bc443633f07a2e23)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)

## [0.4.6](https://github.com/theburrowhub/heimdallm/compare/v0.4.5...v0.4.6) (2026-04-21)


### Bug Fixes

* add SSH client and agent forwarding for auto_implement ([#149](https://github.com/theburrowhub/heimdallm/issues/149)) ([00b12b1](https://github.com/theburrowhub/heimdallm/commit/00b12b111c9f5f4679e9e387d9e6949f12672113)), closes [#148](https://github.com/theburrowhub/heimdallm/issues/148)

## [0.4.5](https://github.com/theburrowhub/heimdallm/compare/v0.4.4...v0.4.5) (2026-04-21)


### Bug Fixes

* per-repo overrides lost on config save ([#138](https://github.com/theburrowhub/heimdallm/issues/138)) ([#140](https://github.com/theburrowhub/heimdallm/issues/140)) ([33a4668](https://github.com/theburrowhub/heimdallm/commit/33a4668a6c8e98a74423899e8caa290860dade01))

## [0.4.4](https://github.com/theburrowhub/heimdallm/compare/v0.4.3...v0.4.4) (2026-04-21)


### Features

* Repositories view — filters, auto-discover, grid toggle ([#112](https://github.com/theburrowhub/heimdallm/issues/112)) ([#133](https://github.com/theburrowhub/heimdallm/issues/133)) ([5e6790a](https://github.com/theburrowhub/heimdallm/commit/5e6790a85a3707d3adf334218b86d13712ff4465))


### Bug Fixes

* pass GitHubToken to issue pipeline RunOptions ([#142](https://github.com/theburrowhub/heimdallm/issues/142)) ([2a4126b](https://github.com/theburrowhub/heimdallm/commit/2a4126bdc0680b4e6b3a9320abd4c02df98ce8da)), closes [#141](https://github.com/theburrowhub/heimdallm/issues/141)

## [0.4.3](https://github.com/theburrowhub/heimdallm/compare/v0.4.2...v0.4.3) (2026-04-21)


### Features

* **config:** add local_dir_base as list for multi-group workspace support ([#132](https://github.com/theburrowhub/heimdallm/issues/132)) ([aaef09a](https://github.com/theburrowhub/heimdallm/commit/aaef09a36e9ddade82e1aaf43d8c79425cf22d39))

## [0.4.2](https://github.com/theburrowhub/heimdallm/compare/v0.4.1...v0.4.2) (2026-04-21)


### Features

* activity log foundation (store + issue_promoted event) ([#120](https://github.com/theburrowhub/heimdallm/issues/120)) ([1ce71e7](https://github.com/theburrowhub/heimdallm/commit/1ce71e7cced305558ef2fd82ff345ba9f7f901de))
* activity log recorder, config, HTTP endpoint + /stats counter ([#123](https://github.com/theburrowhub/heimdallm/issues/123)) ([bd81df5](https://github.com/theburrowhub/heimdallm/commit/bd81df500da75a36eede9620598f00313d984400))
* **config:** add watch_interval for Tier 3 per-item polling ([b4f9755](https://github.com/theburrowhub/heimdallm/commit/b4f975598a675059ca896df8b9356cfa8075850a))
* **daemon:** replace monolithic poll cycle with multi-tier pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([01f32bf](https://github.com/theburrowhub/heimdallm/commit/01f32bfe8ea8019de76626316bdd18326ac3509f))
* Flutter Web replaces SvelteKit web_ui ([#125](https://github.com/theburrowhub/heimdallm/issues/125)) ([#126](https://github.com/theburrowhub/heimdallm/issues/126)) ([c226e97](https://github.com/theburrowhub/heimdallm/commit/c226e97a980db50a1af1efbc1083ba2a5400a1ec))
* **flutter:** Activity log tab with timeline, filters, and date picker ([#124](https://github.com/theburrowhub/heimdallm/issues/124)) ([7f2f47c](https://github.com/theburrowhub/heimdallm/commit/7f2f47c4f2de3d8a7661bf9605953394d766bbc0))
* **flutter:** categorize prompts into PR Review, Issue Triage, Development ([#122](https://github.com/theburrowhub/heimdallm/issues/122)) ([ea96303](https://github.com/theburrowhub/heimdallm/commit/ea963034c064263667eea332e8b25663040c6b32))
* **flutter:** unified Activity view with advanced filters ([#109](https://github.com/theburrowhub/heimdallm/issues/109)) ([93aa0a4](https://github.com/theburrowhub/heimdallm/commit/93aa0a4a419d5049d7f65429cffec5da78697291))
* **scheduler:** add Pipeline orchestrator wiring 3 tiers ([c9692af](https://github.com/theburrowhub/heimdallm/commit/c9692af309907deea3233b4c2a999e42edabc24c))
* **scheduler:** add priority queue with exponential backoff ([b67a7b5](https://github.com/theburrowhub/heimdallm/commit/b67a7b52a37b2044c03313e23e718c3ad21896fc))
* **scheduler:** add shared rate limiter with tier priorities ([0641b8a](https://github.com/theburrowhub/heimdallm/commit/0641b8a5f3f445cfa71c85c0f7d5d349c3c950db))
* **scheduler:** add Tier 1 discovery goroutine ([5ca7342](https://github.com/theburrowhub/heimdallm/commit/5ca7342681a3d066d847c09a7cda58a346a9e9ac))
* **scheduler:** add Tier 2 per-repo processing goroutine ([6f608c4](https://github.com/theburrowhub/heimdallm/commit/6f608c4f098535e008be1fd0f2c3edaa9f681fbe))
* **scheduler:** add Tier 3 per-item watch with backoff ([6ac4203](https://github.com/theburrowhub/heimdallm/commit/6ac4203f798ae66d643c72134985879d458d79cd))
* Stats filters — org and repo multi-select ([#110](https://github.com/theburrowhub/heimdallm/issues/110)) ([#127](https://github.com/theburrowhub/heimdallm/issues/127)) ([eb0fc78](https://github.com/theburrowhub/heimdallm/commit/eb0fc7849054dde9fd9d958208b01bfdce6f3a2d))
* **web:** native browser notifications for review events ([#129](https://github.com/theburrowhub/heimdallm/issues/129)) ([87e63f9](https://github.com/theburrowhub/heimdallm/commit/87e63f94b3162d420f99a631171ef2ef929ecc38))


### Bug Fixes

* address round-2 reviews — deduplicate SortMode, document TOCTOU + queue concurrency ([f930248](https://github.com/theburrowhub/heimdallm/commit/f93024836c455a184a52da38a2c3b6ea7732d3a4))
* **daemon:** address all review feedback on multi-tier pipeline ([32c58f8](https://github.com/theburrowhub/heimdallm/commit/32c58f88f5faee14790f6fb3420c5d497b19a617))
* **daemon:** serialise reloads, floor watch interval, log issue changes ([7606831](https://github.com/theburrowhub/heimdallm/commit/760683176743bfb2decc6814b8b58dade2367a5b))
* **flutter:** address review — dead params, dedup, cursor, ref.read ([0342ad7](https://github.com/theburrowhub/heimdallm/commit/0342ad720c018a31f0b8473c169e1884d14d7f7a))
* **flutter:** inline sort+filters bar, fix popup width, remove unused _SortButton ([b1142fb](https://github.com/theburrowhub/heimdallm/commit/b1142fb17d9b480bf39fbd50e405585acf57d7cb))
* **flutter:** persist Activity sort preference across sessions ([#108](https://github.com/theburrowhub/heimdallm/issues/108)) ([87162cf](https://github.com/theburrowhub/heimdallm/commit/87162cfecfc5c6fa89e20b2bd4b71453ba6abeb8))
* **flutter:** replace popup menu with styled dialog for org/repo filters ([bd995a6](https://github.com/theburrowhub/heimdallm/commit/bd995a6d1ece93c07ac419df82cee3090da1c08e))
* **flutter:** replace StateProvider with Notifier for sort persistence ([66064b5](https://github.com/theburrowhub/heimdallm/commit/66064b546a1e0295345690da144e25091cd53d24))
* **flutter:** use Notifier for sort persistence (review feedback [#115](https://github.com/theburrowhub/heimdallm/issues/115)) ([c9fe717](https://github.com/theburrowhub/heimdallm/commit/c9fe717e53972a62846cedb980503830d1d3ff36))


### Documentation

* add design spec for Flutter Web replacing SvelteKit web_ui ([af7a6f4](https://github.com/theburrowhub/heimdallm/commit/af7a6f44422fffce26572301ddd4b23ade28d309))
* design spec for multi-tier polling pipeline ([#107](https://github.com/theburrowhub/heimdallm/issues/107)) ([d28550a](https://github.com/theburrowhub/heimdallm/commit/d28550a2e630e9f67f8a4f947499c6179063b9e8))
* implementation plan for multi-tier polling pipeline ([60147a9](https://github.com/theburrowhub/heimdallm/commit/60147a97f825d2a2e4129b0419572a49dcb8e60c))

## [0.4.1](https://github.com/theburrowhub/heimdallm/compare/v0.4.0...v0.4.1) (2026-04-20)


### Features

* RepoDetailScreen + per-repo issue tracking config ([#99](https://github.com/theburrowhub/heimdallm/issues/99)) ([ffe7890](https://github.com/theburrowhub/heimdallm/commit/ffe78905adca581411e3c4135deb2202617ad2eb))


### Bug Fixes

* make run-linux usable end-to-end (HOME, token, gh CLI) ([#118](https://github.com/theburrowhub/heimdallm/issues/118)) ([53f72ce](https://github.com/theburrowhub/heimdallm/commit/53f72cee799fcfe9957c2aee48c6b647fe281614))
* per-repo IT implicit enable + LED consistency + PR metadata persistence ([#106](https://github.com/theburrowhub/heimdallm/issues/106)) ([5cb24ad](https://github.com/theburrowhub/heimdallm/commit/5cb24adf4c832890789bd0f89e2144e8fe936047))

## [0.4.0](https://github.com/theburrowhub/heimdallm/compare/v0.3.0...v0.4.0) (2026-04-20)


### ⚠ BREAKING CHANGES

* the `./config:/config` bind mount is replaced by a `heimdallm-config:/config` named volume. Operators with a customised `docker/config/config.toml` must copy it into the new volume before upgrading or the daemon will regenerate the file from env vars:

### Features

* add make run-linux target for Docker-based GUI testing ([#48](https://github.com/theburrowhub/heimdallm/issues/48)) ([6c3f66d](https://github.com/theburrowhub/heimdallm/commit/6c3f66dcb1ffec758c1033207f6836ff5f1bf3dd)), closes [#16](https://github.com/theburrowhub/heimdallm/issues/16)
* **api:** HTTP client for daemon REST API ([e1b1122](https://github.com/theburrowhub/heimdallm/commit/e1b1122d641a34b6301bf6494984db92f8597579))
* app icons from iconset, all UI strings in English, auto-boot flow ([1324981](https://github.com/theburrowhub/heimdallm/commit/1324981751daa5087ff5dc8a53c52776d9575da2))
* arranque automático sin config screen, repos desde PRs activas ([140c20a](https://github.com/theburrowhub/heimdallm/commit/140c20a0fdc0e02c91235c2e238146c7d58f1148))
* auto-save con debounce en Repos y Agents ([4c4ee0d](https://github.com/theburrowhub/heimdallm/commit/4c4ee0ddc69d910fab91d687c9e6176c82ce1e90))
* **config:** settings screen with poll interval, AI selection, retention ([751f323](https://github.com/theburrowhub/heimdallm/commit/751f3234ed32afdd7c987b9f43d533a06835c8fc))
* **config:** token desde gh CLI, descubrimiento de repos, config por-repo ([b3a1c55](https://github.com/theburrowhub/heimdallm/commit/b3a1c55e9f04aeb40a67048be03598473c5dfbb0))
* **config:** TOML config with defaults and per-repo AI overrides ([b3657fc](https://github.com/theburrowhub/heimdallm/commit/b3657fc4e5f1bcc1677845e6d2bd83e55a82fdeb))
* **daemon:** GET /logs/stream SSE endpoint for log tailing ([ef1a118](https://github.com/theburrowhub/heimdallm/commit/ef1a118b23e37e88e6f2edd555b6abb6656714d5))
* **daemon:** main.go wiring + LaunchAgent install/uninstall ([ab0f735](https://github.com/theburrowhub/heimdallm/commit/ab0f735f4ab14fe5adb7a1a58b022956aec037c8))
* **daemon:** size-based rotation for heimdallm.log ([#78](https://github.com/theburrowhub/heimdallm/issues/78)) ([e24a488](https://github.com/theburrowhub/heimdallm/commit/e24a4880ec2471abe213ade0a2b705d4cad8df0d))
* dashboard con 3 tabs (Reviews/Repos/Stats), /me y /stats en daemon ([1cd22a3](https://github.com/theburrowhub/heimdallm/commit/1cd22a3575c1e693d507795c18441de0aaf6575e))
* **dashboard:** PR list with severity badges and review trigger ([62ec38a](https://github.com/theburrowhub/heimdallm/commit/62ec38a3ec01d69eef61f870ed4423a07a6666ca))
* descartar PRs — dismiss/undo en dashboard y detalle ([b08f5c0](https://github.com/theburrowhub/heimdallm/commit/b08f5c0712153cbc72c271548918babf3600239c))
* **discovery:** auto-discover repos by GitHub topic tag ([#41](https://github.com/theburrowhub/heimdallm/issues/41)) ([17f91fc](https://github.com/theburrowhub/heimdallm/commit/17f91fcf5690c7446b0e07514ca775400e4e8633))
* DMG bonito con create-dmg, background personalizable en assets/dmg-background.png ([7fec3b4](https://github.com/theburrowhub/heimdallm/commit/7fec3b4efa1dd47b37ed33a926bae4bc8470ca6d))
* **docker:** web UI service in compose + make setup ([#68](https://github.com/theburrowhub/heimdallm/issues/68)) ([d81b7e8](https://github.com/theburrowhub/heimdallm/commit/d81b7e80c1ed26498c110ae7a07f7a0895d4c199))
* **executor:** add Comments to PRContext with placeholder and append fallback ([1f99180](https://github.com/theburrowhub/heimdallm/commit/1f9918063b9c25256668e2d8392901a6e67dae81))
* **executor:** AI CLI detection, execution, and JSON parsing ([98164a6](https://github.com/theburrowhub/heimdallm/commit/98164a694ba391d094354bb2d9b9e17a155b4316))
* flags Claude avanzados en pestaña Agents — effort, permission-mode, bare, etc. ([6125d3b](https://github.com/theburrowhub/heimdallm/commit/6125d3b0f0625579fbaa556ab206cf517faebd63))
* flags como chips editables + Save con feedback visual en Agents ([59d8541](https://github.com/theburrowhub/heimdallm/commit/59d8541a3bedc650097e5129ef051853f1994bfd))
* Flutter issue tracking views + daemon endpoints ([#28](https://github.com/theburrowhub/heimdallm/issues/28), [#29](https://github.com/theburrowhub/heimdallm/issues/29)) ([#46](https://github.com/theburrowhub/heimdallm/issues/46)) ([af0dcb3](https://github.com/theburrowhub/heimdallm/commit/af0dcb34e4a8ac29c8efcb5fb96bd874a0afec41))
* **flutter:** LogsScreen con SSE streaming y auto-scroll inteligente ([a56b5a4](https://github.com/theburrowhub/heimdallm/commit/a56b5a4198ce78b460038d1db39f8d09da7710ff))
* generación automática de iconos desde source 1024x1024 ([be00756](https://github.com/theburrowhub/heimdallm/commit/be00756739512d7e4bd6525fbd49d02dc80aa3cd))
* **github:** add Comment type and FetchComments for PR discussion context ([93b0247](https://github.com/theburrowhub/heimdallm/commit/93b02479d06163e5263271210f31c40476cd92c2))
* **github:** add SetPRReviewers, AddLabels, SetAssignees methods ([#56](https://github.com/theburrowhub/heimdallm/issues/56)) ([e8c1937](https://github.com/theburrowhub/heimdallm/commit/e8c1937ce9c8514066d37547395e168bea915711))
* **github:** API client for fetching PRs and diffs ([6aca63d](https://github.com/theburrowhub/heimdallm/commit/6aca63d8a5dd67aac7bbc0641cca7db86b2782c8))
* **heimdallr:** first-run setup UI — token Keychain, config desde la app, nombre Heimdallr ([1404c78](https://github.com/theburrowhub/heimdallm/commit/1404c78bf307d539829565f58d8b4b102c2236d5))
* instancia única, hide-to-tray y directorio visible en repo list ([01d6af0](https://github.com/theburrowhub/heimdallm/commit/01d6af0dee72bab0dc5049524554991c878b3858))
* **issues:** auto_implement pipeline — branch, commit, PR ([#45](https://github.com/theburrowhub/heimdallm/issues/45)) ([1186af4](https://github.com/theburrowhub/heimdallm/commit/1186af4e575bbe76c6b1d76feae5693e97fef4a7))
* **issues:** configurable prompts for auto_implement ([#55](https://github.com/theburrowhub/heimdallm/issues/55)) ([#63](https://github.com/theburrowhub/heimdallm/issues/63)) ([28b6a60](https://github.com/theburrowhub/heimdallm/commit/28b6a6005404e8ab106552443c59f76720b3e90b))
* **issues:** configurable prompts for issue triage ([#53](https://github.com/theburrowhub/heimdallm/issues/53)) ([#57](https://github.com/theburrowhub/heimdallm/issues/57)) ([ba2ea6d](https://github.com/theburrowhub/heimdallm/commit/ba2ea6d7e5bddc493810ccd72c1c8d1202a5f757))
* **issues:** GitHub client — FetchIssues with classification & priority sort ([#43](https://github.com/theburrowhub/heimdallm/issues/43)) ([4f9c574](https://github.com/theburrowhub/heimdallm/commit/4f9c574b76d8b20e910945d932220fe003f127d6))
* **issues:** integrate issue polling into daemon cycle ([#28](https://github.com/theburrowhub/heimdallm/issues/28)) ([#50](https://github.com/theburrowhub/heimdallm/issues/50)) ([4acfc25](https://github.com/theburrowhub/heimdallm/commit/4acfc25ff141896f01fb760e6db30d26edf1bdb0))
* **issues:** issue dependencies + auto-promote when blockers close ([#93](https://github.com/theburrowhub/heimdallm/issues/93)) ([6823967](https://github.com/theburrowhub/heimdallm/commit/68239676ab31fdbbd1bcde53119add5a355b82b2))
* **issues:** review_only triage pipeline + fetcher ([#44](https://github.com/theburrowhub/heimdallm/issues/44)) ([14c276f](https://github.com/theburrowhub/heimdallm/commit/14c276f7ba84e0dee55ba6502930248ebf78f4f2))
* **issues:** SQLite schema + config surface for issue tracking ([#42](https://github.com/theburrowhub/heimdallm/issues/42)) ([cad4445](https://github.com/theburrowhub/heimdallm/commit/cad4445823defae6de89dd99eb37c45fe52d41e1))
* **issues:** sub-issues support + promotion robustness (closes [#94](https://github.com/theburrowhub/heimdallm/issues/94), [#97](https://github.com/theburrowhub/heimdallm/issues/97)) ([#98](https://github.com/theburrowhub/heimdallm/issues/98)) ([6831393](https://github.com/theburrowhub/heimdallm/commit/6831393aa96063ba1757580e48bb3bdc8205c5c4))
* **logs:** UI estilo terminal — monospace, colores por nivel, wrap toggle ([631b717](https://github.com/theburrowhub/heimdallm/commit/631b717c7e5e13850dc11dc1e38686ceb3ebf997))
* **main:** app entry point with daemon lifecycle and router ([6a3f539](https://github.com/theburrowhub/heimdallm/commit/6a3f539266c64a0c6be51e75845fb9ef94754ae9))
* make release-local — firma local con Developer ID, notarización y GitHub release ([551e8ae](https://github.com/theburrowhub/heimdallm/commit/551e8aec9ddb34bf0ed3c88b15892f1e02842d12))
* **make:** add `make up-build` for local-source rebuild-and-start ([#89](https://github.com/theburrowhub/heimdallm/issues/89)) ([4b88603](https://github.com/theburrowhub/heimdallm/commit/4b886037145bc9c6ae8c535a29c929daa1cb6364))
* métricas de tiempo de revisión en Stats ([2c6c431](https://github.com/theburrowhub/heimdallm/commit/2c6c43111bcf64602a2126cda692430ff23788e4))
* **models:** PR, Review, Issue, AppConfig with json_serializable ([5e8a2f7](https://github.com/theburrowhub/heimdallm/commit/5e8a2f7141130cea7ae322466b44dc8988be3888))
* modos de revisión configurable — single (un comentario) y multi (un comentario por issue) ([a2564bb](https://github.com/theburrowhub/heimdallm/commit/a2564bb2aee4b472a3866a1a1368c6546f80680c))
* pantalla de error con mensaje claro, hint y botón Retry cuando el daemon no arranca ([84edfe3](https://github.com/theburrowhub/heimdallm/commit/84edfe3677632782f0c2e7c4a8fed2655ef3a330))
* **pipeline:** inject PR comments into AI prompt for full discussion context ([8a39fb7](https://github.com/theburrowhub/heimdallm/commit/8a39fb70b1eee35be536f655210d58c9cd769999))
* **pipeline:** review orchestration with interfaces for testability ([42fba3e](https://github.com/theburrowhub/heimdallm/commit/42fba3e8199613a186fd6ca7213a0e40bc9f023e))
* **pr-detail:** split-panel PR review screen ([32ce5cb](https://github.com/theburrowhub/heimdallm/commit/32ce5cb39d19c866c2f45cdf783d7dae37b9badf))
* prompt por repo en Repositories, PRs ordenadas pendiente→issues→resueltas, secciones colapsables ([6d5e511](https://github.com/theburrowhub/heimdallm/commit/6d5e5110e1639bd0fdf0b48eb05d4b9b873d2bfd))
* **providers:** Riverpod providers for PRs, detail, and config ([c2244b4](https://github.com/theburrowhub/heimdallm/commit/c2244b4274c378e9b6fc3b18e86edf685deacf2a))
* rediseño menú systray — limpio, orientado a acción ([938af0f](https://github.com/theburrowhub/heimdallm/commit/938af0f1dbd6949b5374223b6e5405ae580452b8))
* rename project from Heimdallr to Heimdallm (Heimdall + LLM) ([#35](https://github.com/theburrowhub/heimdallm/issues/35)) ([c3a6de5](https://github.com/theburrowhub/heimdallm/commit/c3a6de53c01ce5bf88b92e5ee9f19187ea9e825a)), closes [#22](https://github.com/theburrowhub/heimdallm/issues/22)
* repos agrupados por org + persistencia de repos no monitored ([1e411ff](https://github.com/theburrowhub/heimdallm/commit/1e411ff7e5d88e23d00ad0ac338a2cf55e5599b1))
* reviews publicadas en GitHub, no re-review si PR no cambió, retry si falla publicación ([6f874ce](https://github.com/theburrowhub/heimdallm/commit/6f874cef0e396c57792fa363bc8e6d7bb7cce379))
* scheduler, macOS notifications, and Keychain token storage ([6e5d50c](https://github.com/theburrowhub/heimdallm/commit/6e5d50cb24d8d9c73e358d6a3d5690adf358ba80))
* selector de ordenación en Reviews — Priority / Newest ([e45a2db](https://github.com/theburrowhub/heimdallm/commit/e45a2dbc91dfdb189fcf9a94cdb31914517472b4))
* **server:** REST handlers and SSE endpoint ([d20bbf2](https://github.com/theburrowhub/heimdallm/commit/d20bbf2434c86716dfb7b30b2c13f8afdf34af38))
* show GitHub review decision badge on PR list + detail ([#101](https://github.com/theburrowhub/heimdallm/issues/101)) ([0ad6eec](https://github.com/theburrowhub/heimdallm/commit/0ad6eecb84b44c77c1b79500c33d0a6e6f9a26bf))
* soporte Linux completo — credenciales, plataforma Flutter, .deb/.rpm/.AppImage ([11e63e9](https://github.com/theburrowhub/heimdallm/commit/11e63e9b477ac2b585839493c5f73b4f72e759f2))
* **sse+daemon:** SSE stream client and daemon lifecycle manager ([9227f8b](https://github.com/theburrowhub/heimdallm/commit/9227f8b45ca00c8f4c923fba81d1cf6303f13cd2))
* **sse:** fan-out SSE broker for real-time events ([ceb5996](https://github.com/theburrowhub/heimdallm/commit/ceb59969eaea9e846d744451e4e5b0facff9276a))
* **store:** SQLite store with PR, review, and config CRUD ([56cedd4](https://github.com/theburrowhub/heimdallm/commit/56cedd415d955866eea4ce321cfee2fd68a94738))
* systray menu rico con My PRs, My Reviews, Repositories, View on GH, Review Now ([1a6f1cc](https://github.com/theburrowhub/heimdallm/commit/1a6f1cc2659f4883b5e4cd7b8e2f470590f5afbf))
* tab Agents con prompts personalizados, fix Repositories (GET /config real), placeholders {title}{diff}etc ([e5a2530](https://github.com/theburrowhub/heimdallm/commit/e5a253015174edf5fc73208431c577700ec513f8))
* tab Agents, directorio local por repo y config por agente CLI ([1fe0c67](https://github.com/theburrowhub/heimdallm/commit/1fe0c67cd20de22a21e2a47e64e77a32cb579f14))
* tab Prompts con presets (Security/Performance/Architecture/etc), instrucciones vs template completo ([e13733d](https://github.com/theburrowhub/heimdallm/commit/e13733d766feda03e0c285783af83a02b2c11bb3))
* unify heimdallr + heimdallr-docker, rename to heimdallm ([#21](https://github.com/theburrowhub/heimdallm/issues/21)) ([e4d3f9d](https://github.com/theburrowhub/heimdallm/commit/e4d3f9d356748373b35838d677459db55db83cd2))
* **web_ui:** dark mode with system / light / dark toggle ([#74](https://github.com/theburrowhub/heimdallm/issues/74)) ([45cc987](https://github.com/theburrowhub/heimdallm/commit/45cc987caedbdbd08ccd94010ad4542d0d4562da))
* **web_ui:** reuse Heimdallm app icon in header + favicon ([#85](https://github.com/theburrowhub/heimdallm/issues/85)) ([53b439e](https://github.com/theburrowhub/heimdallm/commit/53b439e43335199c81d8b9eb81bdfc226c6bd652))
* **web_ui:** scaffold SvelteKit + API/SSE clients ([#30](https://github.com/theburrowhub/heimdallm/issues/30)) ([#60](https://github.com/theburrowhub/heimdallm/issues/60)) ([2ae3049](https://github.com/theburrowhub/heimdallm/commit/2ae30499b67d36cd782419ed1e33e3a37453038e))
* **web-ui:** Config, Agents and Logs routes ([#66](https://github.com/theburrowhub/heimdallm/issues/66)) ([142f87f](https://github.com/theburrowhub/heimdallm/commit/142f87fd1a85154b7ebdd2af0646d99df249fe7d))
* **widgets:** SeverityBadge, Toast, GoRouter, and screen stubs ([de95d43](https://github.com/theburrowhub/heimdallm/commit/de95d43cfd4d7cead531aa44c9a8bd5a382af767))


### Bug Fixes

* abrir en /config cuando daemon no corre, navegar a dashboard tras setup ([bd741f0](https://github.com/theburrowhub/heimdallm/commit/bd741f065d723628efe9e67fc68de2d6bcab56be))
* añadir ValidateExtraFlags a executor (reemplaza PR [#15](https://github.com/theburrowhub/heimdallm/issues/15) con conflicto) ([6d216f0](https://github.com/theburrowhub/heimdallm/commit/6d216f09ec381afbae4968bf1c65af7a373e64e0))
* applicationShouldTerminateAfterLastWindowClosed = false — tray app no sale al cerrar ventana ([7cf48cd](https://github.com/theburrowhub/heimdallm/commit/7cf48cd8cd48e43fd408b9b1af0bdd521275de4e))
* auto-review no disparaba con muchos repos — query GitHub demasiado larga ([5ef747b](https://github.com/theburrowhub/heimdallm/commit/5ef747bfdf8da874273bfdab19806fda9a2e5fd8))
* botón atrás en todas las vistas, notificaciones navegan a PR detail con pr_id ([2fa9e7f](https://github.com/theburrowhub/heimdallm/commit/2fa9e7f687e15035ef334aa6bc15a0b84370b0cd))
* botón atrás siempre visible, fallback a dashboard si no hay stack ([6054783](https://github.com/theburrowhub/heimdallm/commit/6054783eab1b2696d891bece240fa28b0341ecf5))
* botón Review/Re-review, feedback de errores y retención persistente ([8791918](https://github.com/theburrowhub/heimdallm/commit/8791918b3e15bbcab6d938e18e7a2298623e8bd8))
* capturar stdout en errores del executor — claude --bare escribe a stdout ([db8de35](https://github.com/theburrowhub/heimdallm/commit/db8de351efc1ec045f5026dea85ff0616b9c036e))
* **ci:** consolidate build jobs into release.yml ([#65](https://github.com/theburrowhub/heimdallm/issues/65)) ([3c7d1ea](https://github.com/theburrowhub/heimdallm/commit/3c7d1ea653d56d254317021698828fd4afff4cc1))
* claude falla con exit 1 — ejecutar via login shell para heredar ANTHROPIC_API_KEY ([6c8d34e](https://github.com/theburrowhub/heimdallm/commit/6c8d34ed596efab910d192b2521b7f47cb493a93))
* codesign CI preserva entitlements, main() captura errores de init, daemon path con debugPrint ([26595ea](https://github.com/theburrowhub/heimdallm/commit/26595eac37e55dfa8c2db4fa673a8bd200f3a2fa))
* config perdida entre compilaciones — dev-stop mata UI + skip single-instance en debug ([5ce0dee](https://github.com/theburrowhub/heimdallm/commit/5ce0dee25a3119c10f59feaa8b3dd094edec2c4c))
* config save + reload resilience (three linked bugs) ([#100](https://github.com/theburrowhub/heimdallm/issues/100)) ([d018754](https://github.com/theburrowhub/heimdallm/commit/d018754fe15cccdbefde5aca45bcf1d43cae1cd1))
* curly braces en _setError (flutter analyze) ([455b984](https://github.com/theburrowhub/heimdallm/commit/455b9848ebefad244b17c3547e771c64545bec28))
* daemon arranca sin repos, recarga config via POST /reload, dashboard sin panic ([b591612](https://github.com/theburrowhub/heimdallm/commit/b59161209b5f5a5d77d4916386eed99bf0aa9f0a))
* daemon en ProcessStartMode.detached — sobrevive al cierre de Flutter ([e9e3d82](https://github.com/theburrowhub/heimdallm/commit/e9e3d825e807e778fdf657c5f0d2fb340f8481ed))
* **daemon:** accept read-only fields in PUT /config so web UI saves don't 400 ([#87](https://github.com/theburrowhub/heimdallm/issues/87)) ([4a49c96](https://github.com/theburrowhub/heimdallm/commit/4a49c9647f4298c4badcdb66e424473d28329f45)), closes [#86](https://github.com/theburrowhub/heimdallm/issues/86)
* **daemon:** harden store-layer merge — atomic, strict reload, drop server_port ([#82](https://github.com/theburrowhub/heimdallm/issues/82)) ([4cec262](https://github.com/theburrowhub/heimdallm/commit/4cec2629f1c9a54b03d542752b5fce2b16ae8dc8))
* **daemon:** make /logs stream work under Docker ([#76](https://github.com/theburrowhub/heimdallm/issues/76)) ([6fbd26c](https://github.com/theburrowhub/heimdallm/commit/6fbd26c397f80adcfb297f20e7ae76edd8dc2af3))
* **daemon:** make PUT /config persist — third precedence layer (store &gt; env &gt; TOML) ([#80](https://github.com/theburrowhub/heimdallm/issues/80)) ([61f8fa4](https://github.com/theburrowhub/heimdallm/commit/61f8fa4c3851fa9d7b5ac43f8119fb3f13361c18)), closes [#79](https://github.com/theburrowhub/heimdallm/issues/79)
* **daemon:** write api_token with world-readable perms (0644) ([#72](https://github.com/theburrowhub/heimdallm/issues/72)) ([6f8efbe](https://github.com/theburrowhub/heimdallm/commit/6f8efbea00d3c0e9ff5526c269b5c45dfaa027e7)), closes [#71](https://github.com/theburrowhub/heimdallm/issues/71)
* desactivar app sandbox (bloquea Process.start), simplificar make dev ([408596f](https://github.com/theburrowhub/heimdallm/commit/408596fd11931283c85198320c5f906daa59c912))
* dialog prompts usa SizedBox en lugar de ConstrainedBox para evitar unbounded height ([862dde4](https://github.com/theburrowhub/heimdallm/commit/862dde411ce129f3d7d8e67c24cf5b1767a5905a))
* **discovery:** add non_monitored blacklist, org inference, and count drop warning ([#47](https://github.com/theburrowhub/heimdallm/issues/47)) ([320634d](https://github.com/theburrowhub/heimdallm/commit/320634dfc5a23f403b7dff671c02ffd531c2f35c)), closes [#39](https://github.com/theburrowhub/heimdallm/issues/39)
* **docker:** correct web service build context ([5623c52](https://github.com/theburrowhub/heimdallm/commit/5623c52c99301ae6107ae1b6630e849e5d1d56f0))
* **docker:** forward HEIMDALLM_ISSUE_* + HEIMDALLM_DISCOVERY_* env vars ([#96](https://github.com/theburrowhub/heimdallm/issues/96)) ([310c048](https://github.com/theburrowhub/heimdallm/commit/310c048deea31d4505c97545fafbc87637dece00))
* excluir PRs sin repo del dashboard ([dfcc280](https://github.com/theburrowhub/heimdallm/commit/dfcc280ad775f3059bef41a94bc5ce1df9f775a7))
* executor busca CLI en login shell — /opt/homebrew/bin invisible desde GUI ([a811fe3](https://github.com/theburrowhub/heimdallm/commit/a811fe31da00fcdbe078bc811224a14dfc0a3ff7))
* **executor,github:** restore PATH correctly, per-CLI args, proper URL encoding ([72bedc7](https://github.com/theburrowhub/heimdallm/commit/72bedc7cc77ff225b865e0220f6dae5e6695c972))
* **executor:** add opencode CLI support in buildArgs ([#62](https://github.com/theburrowhub/heimdallm/issues/62)) ([8ef0a7b](https://github.com/theburrowhub/heimdallm/commit/8ef0a7b90c72db15ffe544debea1bbd9b3081102))
* FetchPRs sin repos busca todas las PRs del usuario, sin guard vacío ([37a0d9d](https://github.com/theburrowhub/heimdallm/commit/37a0d9d2d359d9c139113661c60ec14d36be0222))
* **flutter:** SSE disconnect closes subscription, triggerReview as Notifier ([0389569](https://github.com/theburrowhub/heimdallm/commit/0389569b5a2eb50a481a72fc040a370a23032ab6))
* gh CLI lookup via login shell y paths hardcodeados, sin validación de repos ([7e4f228](https://github.com/theburrowhub/heimdallm/commit/7e4f22889e768c684b7dff5a8e5eb152ddfefb9c))
* import DaemonLifecycle en main.dart, _daemonBinaryPath delega sin duplicar lógica ([2d8791c](https://github.com/theburrowhub/heimdallm/commit/2d8791ce0e2501681ba0315edeed59059e3c54c9))
* layout tile PR, orden severidades y spinner de revisión en curso ([fc43e9e](https://github.com/theburrowhub/heimdallm/commit/fc43e9ec8b48ba7e49be909eab1ef44461bae7b8))
* Linux taskbar icon not showing on GNOME ([#10](https://github.com/theburrowhub/heimdallm/issues/10)) ([#11](https://github.com/theburrowhub/heimdallm/issues/11)) ([d2a1865](https://github.com/theburrowhub/heimdallm/commit/d2a1865324e5d8f6f8e8ee3f1498647a13a1fbf3))
* **logs:** leer stderr log + header auth correcto en SseClient ([8958f33](https://github.com/theburrowhub/heimdallm/commit/8958f339348659459a315b6f014b542f635723f9))
* **main:** remove dead broker field, stop broker on shutdown, modern launchctl, ParseDuration ([1c8acfe](https://github.com/theburrowhub/heimdallm/commit/1c8acfe96029ea497fabc8aeb5571d52e0102cb6))
* no pasar stdin por el login shell — consumía el prompt enviado a claude ([d0347c7](https://github.com/theburrowhub/heimdallm/commit/d0347c73d54e9c1419d68d61060106e0133b368c))
* nombre Heimdallr en ventana, icono en menubar macOS, splash sin timeout ([d0e3caf](https://github.com/theburrowhub/heimdallm/commit/d0e3caf83a53302f3eb6e562d9a797b21a948d1e))
* normalizar strings vacíos a null en repo_overrides del config ([4cd53de](https://github.com/theburrowhub/heimdallm/commit/4cd53de2aeb02c3a0b3c618060dfb93561ab109d))
* notificaciones solo desde Flutter, no parpadeo, layout responsive, Review funciona, Open on GitHub ([8b939a3](https://github.com/theburrowhub/heimdallm/commit/8b939a3d4827a4f9cf093340593efc7072dad08b))
* overflow en preset cards y stats bar chart ([0a75128](https://github.com/theburrowhub/heimdallm/commit/0a7512876692a69f08072bbb70a14e1b57cb219e))
* platform-agnostic daemon log path in /logs/stream ([f58578b](https://github.com/theburrowhub/heimdallm/commit/f58578b98b47d7b21228dacd786fba88484c4dc3))
* PRs con repo vacío — botón deshabilitado, aviso y SSE error propagado ([3987f2e](https://github.com/theburrowhub/heimdallm/commit/3987f2ee0feed5972014bd5521c45564161d14b5))
* PRs ordenadas por fecha desc dentro de cada nivel de severidad ([9738112](https://github.com/theburrowhub/heimdallm/commit/9738112a266397c91361e120d027e43dcac24ec2))
* queries GitHub separadas por qualifier (no OR), resolve repo desde repository_url ([204eb5b](https://github.com/theburrowhub/heimdallm/commit/204eb5baa66155b81dc9547b1ba46d5ccbb9fbbd))
* re-review loop — gracia de 30s para el updated_at que GitHub cambia al postear review ([9e8006c](https://github.com/theburrowhub/heimdallm/commit/9e8006ce2883ae192457a742ef8f53424a394742))
* re-reviews no longer repeat false positives — structured review cycle context ([#92](https://github.com/theburrowhub/heimdallm/issues/92)) ([1cc96b5](https://github.com/theburrowhub/heimdallm/commit/1cc96b5ac480fe6e0132db074a9b8534387dec78))
* renombrar rutas auto-pr → heimdallr en logs y LaunchAgent ([4c13332](https://github.com/theburrowhub/heimdallm/commit/4c13332377552bfbe8e48e6c84fb833306db7ef2))
* renombrar todo a Heimdallr, make dev completo para pruebas locales ([925d267](https://github.com/theburrowhub/heimdallm/commit/925d2679fb915785084b763f75e8b6c57e2ff143))
* retention no se guardaba + SnackBar permanente en dismiss ([2f009ad](https://github.com/theburrowhub/heimdallm/commit/2f009ad4d36eeb568a52b9a50dd5eeead50540bb))
* reviews en goroutine — poll loop no bloquea durante análisis largos ([81b937d](https://github.com/theburrowhub/heimdallm/commit/81b937d2cbefcb1b53a0555d1e3a002733eebd55))
* scheduler safe double-stop, SSE unsubscribe non-blocking after shutdown ([8e7c02f](https://github.com/theburrowhub/heimdallm/commit/8e7c02f9d00e23ca6d353d816cd880d1a24327a0))
* **security:** abort startup if API token cannot be created ([f1cd314](https://github.com/theburrowhub/heimdallm/commit/f1cd314e63ac597b50fb409c0c9605c7162a8054))
* **security:** allowlist CLI names + positional arg in resolveCLIPath (issue [#2](https://github.com/theburrowhub/heimdallm/issues/2)) ([#8](https://github.com/theburrowhub/heimdallm/issues/8)) ([ac1d5d4](https://github.com/theburrowhub/heimdallm/commit/ac1d5d40871b665835a4dcc21c71505730b07235))
* **security:** authenticate mutating API endpoints with per-daemon token (issue [#3](https://github.com/theburrowhub/heimdallm/issues/3)) ([#9](https://github.com/theburrowhub/heimdallm/issues/9)) ([7a73e03](https://github.com/theburrowhub/heimdallm/commit/7a73e031eca1ce6b6b4894cf17aaa23fb20f1a0e))
* **security:** block additional credential directories from AI workdir ([c9b54a5](https://github.com/theburrowhub/heimdallm/commit/c9b54a5ef17827b0feed8e52936bf11225578293))
* **security:** catch --flag=value bypass in ValidateExtraFlags, block --permission-mode ([#18](https://github.com/theburrowhub/heimdallm/issues/18)) ([fbc59f5](https://github.com/theburrowhub/heimdallm/commit/fbc59f5cf5bcbabfd12e9b9b86a218eb722c46ea))
* **security:** corregir 3 vulnerabilidades detectadas en auditoría ([#20](https://github.com/theburrowhub/heimdallm/issues/20)) ([94ce891](https://github.com/theburrowhub/heimdallm/commit/94ce891d936a4ca9d5e7ad749a15cdf5f97a75ca))
* **security:** corregir vulnerabilidades backend daemon (C-1, C-2, A-1, A-2, A-3, M-1, M-2, M-4, M-5, B-1) ([c8a15ab](https://github.com/theburrowhub/heimdallm/commit/c8a15ab8478e45e61f66283fa66bcc1935c5ccb5))
* **security:** corregir vulnerabilidades Flutter frontend (C-3, C-4, A-7, M-9, B-3) ([6d6d619](https://github.com/theburrowhub/heimdallm/commit/6d6d6191f8b6b90be46139bfec835c4748b4f63f))
* **security:** corregir vulnerabilidades infra (A-4, A-5, A-6, M-3, M-6, M-7, M-8) ([e079e53](https://github.com/theburrowhub/heimdallm/commit/e079e534a8ad57ceadb5103ec409c899ce1d8e0f))
* **security:** escape user strings in TOML config generation (issue [#6](https://github.com/theburrowhub/heimdallm/issues/6)) ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([7acb643](https://github.com/theburrowhub/heimdallm/commit/7acb64377522ad81d48ba3079a87424437074d5b))
* **security:** limit concurrent review triggers with counting semaphore ([3befdfe](https://github.com/theburrowhub/heimdallm/commit/3befdfe9d5f755640ccbbc5d12ea34c36daedefb))
* **security:** protect cachedLogin with mutex to eliminate data race ([d47adbc](https://github.com/theburrowhub/heimdallm/commit/d47adbc6154b69f2e72d100db01f489d3e2f353f))
* **security:** remove CORS wildcard from SSE endpoint (issue [#4](https://github.com/theburrowhub/heimdallm/issues/4)) ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([65ce4b1](https://github.com/theburrowhub/heimdallm/commit/65ce4b1b4fb05815dfa352481733ae9e5ecc8040))
* **security:** require auth on GET /config and GET /agents; allowlist PUT /config keys ([#19](https://github.com/theburrowhub/heimdallm/issues/19)) ([7d72a86](https://github.com/theburrowhub/heimdallm/commit/7d72a8613b1a61acdcca5b43f3352527992bb738))
* **security:** require auth token on /me, /prs, /stats endpoints ([2eb611a](https://github.com/theburrowhub/heimdallm/commit/2eb611a40aed083337f58d0f60a394debb63c253))
* **security:** resolve symlinks in ValidateWorkDir before applying denylist ([#17](https://github.com/theburrowhub/heimdallm/issues/17)) ([a33e400](https://github.com/theburrowhub/heimdallm/commit/a33e4006deea72aa0a3afca4803ba02e82c4fb04))
* **security:** use json.Marshal instead of fmt.Sprintf for SSE event JSON ([3657923](https://github.com/theburrowhub/heimdallm/commit/3657923109c6b2c0146649eeb41fb7043ec54d36))
* **security:** validate config values in PUT /config ([406a4b0](https://github.com/theburrowhub/heimdallm/commit/406a4b04e7203441ce6c71676df4f7ca16e89775))
* **security:** validate WorkDir before setting as AI CLI working directory ([#13](https://github.com/theburrowhub/heimdallm/issues/13)) ([750abd8](https://github.com/theburrowhub/heimdallm/commit/750abd8bd9a266db7a122cea2c562e31175e9e97))
* setPreventClose desde postFrameCallback — garantiza que el window está listo ([b383daf](https://github.com/theburrowhub/heimdallm/commit/b383dafacf03011cf076057026346efdfccafb9d))
* show() directo en setupWindow — waitUntilReadyToShow no dispara en bundles de producción ([51b0142](https://github.com/theburrowhub/heimdallm/commit/51b01423812181de3128fa1909a543b9098327e3))
* simplificar detección de token gh CLI, eliminar doble llamada ([cef3738](https://github.com/theburrowhub/heimdallm/commit/cef3738d869e30d66621d7df3a653ea87d674ce8))
* single instance en todos los modos — check activo en debug + dev-stop más agresivo ([676ab7a](https://github.com/theburrowhub/heimdallm/commit/676ab7a0223889c54089ed0720d1b4865b4380dc))
* single instance via PID file — funciona en debug y producción ([c22eb21](https://github.com/theburrowhub/heimdallm/commit/c22eb21d7213cb4ec64799b5b573813efea7b708))
* single instance vía SIGUSR1 — la app lo gestiona sin depender del OS ni del Makefile ([4f72082](https://github.com/theburrowhub/heimdallm/commit/4f720822420c22c0268bf91886809e9a78c8ef3d))
* SnackBar dismiss — showCloseIcon + duration explícito en todos los snackbars ([29d9501](https://github.com/theburrowhub/heimdallm/commit/29d9501bd7be01b69d36627bd5d0060636d3b408))
* solo high severity bloquea (REQUEST_CHANGES), todo lo demás aprueba (APPROVE) ([32db204](https://github.com/theburrowhub/heimdallm/commit/32db204ba97b8a5ce8fba92eef8d7a3bf01c1a72))
* splash infinita hasta que daemon responde, sin fallback a Settings si hay token ([24e8ced](https://github.com/theburrowhub/heimdallm/commit/24e8ced64c6656643090d74a23f41cf372c8b2ea))
* SSE reconnect + sort persistente en Reviews ([40e13a5](https://github.com/theburrowhub/heimdallm/commit/40e13a599ac45d90749db449b1a6810b5b2860b7))
* **sse:** close subscriber channels on broker Stop() ([199c478](https://github.com/theburrowhub/heimdallm/commit/199c4780fa8c816b62b964af7744ceeb2883b63c))
* **sse:** enviar token de auth en SseClient — corrige 401 en /events y /logs/stream ([d6227be](https://github.com/theburrowhub/heimdallm/commit/d6227be73b61fbc885fd49b33719d2fc311ee11e))
* **store:** add json tags to PR and Review structs for snake_case wire format ([76a60ed](https://github.com/theburrowhub/heimdallm/commit/76a60eda55a2bed1380987a7ae09309a7b211f58))
* **store:** use SQLite datetime format, propagate time parse errors ([d121755](https://github.com/theburrowhub/heimdallm/commit/d1217553793de000625f24fefc0c295cdc7fd879))
* sudo gem install fpm — permisos en Ubuntu CI ([8c2e757](https://github.com/theburrowhub/heimdallm/commit/8c2e757c3059f3cc5471decd0d36166822cdcd3a))
* tamaño ventana, notificaciones Flutter (icono correcto + click abre PR), botón atrás ([b032ac5](https://github.com/theburrowhub/heimdallm/commit/b032ac51a671cfaf060880af2c311d2969df1d10))
* test config_test actualizado (claude movido a Agents tab) + rpm en lugar de rpm-build en CI ([9e616f6](https://github.com/theburrowhub/heimdallm/commit/9e616f6b7187c409c6d2b7ed080b2d195f218ce5))
* tray mostraba mis PRs cuando me aún no cargó — prsProvider depende de meProvider ([496d3e3](https://github.com/theburrowhub/heimdallm/commit/496d3e3fdef9f710c31f19a31dcd9b611e11a04d))
* validar cli_flags de perfiles de prompt contra denylist antes de ejecutar ([faa8862](https://github.com/theburrowhub/heimdallm/commit/faa8862fa6774e3b8ff5804bb433fd11094a05a1))


### Documentation

* actualizar README, LLM guide y GitHub Pages para Linux y modos de revisión ([feab4b5](https://github.com/theburrowhub/heimdallm/commit/feab4b587cfa6bcd476c8b2247b2a225373bb1f2))
* add auto-pr design spec ([42cc246](https://github.com/theburrowhub/heimdallm/commit/42cc2466765a4e785838803ab1c13c64029c5820))
* add daemon and Flutter implementation plans ([75ba4bd](https://github.com/theburrowhub/heimdallm/commit/75ba4bd61a598a6693cb6c3b155fc4e3dbc4657d))
* entitlements embebidos en LLM guide (sin depender del repo), hdiutil detach robusto ([508b8df](https://github.com/theburrowhub/heimdallm/commit/508b8df14839069328cdac69d062ca0a575558e0))
* Heimdallm v2 design spec — issue tracking, rename, web UI ([43b4cb6](https://github.com/theburrowhub/heimdallm/commit/43b4cb6905b01f3cb778812e0f065c30a520714f))
* plan PR comments context injection ([ef214d1](https://github.com/theburrowhub/heimdallm/commit/ef214d1d0ac57449103f84308887273ae73b77c4))
* README, LLM-HOW-TO-INSTALL y GitHub Pages ([3e15bdc](https://github.com/theburrowhub/heimdallm/commit/3e15bdcc83955b6ddcbc311d1c85a7ad923389af))
* **readme:** cover three install gotchas that tripped a real user ([d8b16e9](https://github.com/theburrowhub/heimdallm/commit/d8b16e9eeb72d5d20348abf915f96f215118db75))
* **readme:** document issue pipeline, web UI, and topic discovery ([e03f3cb](https://github.com/theburrowhub/heimdallm/commit/e03f3cb05c7747acb3a1f0fffba1d1d148d26fd4))
* **readme:** document reusing host AI auth inside Docker ([f0bfe49](https://github.com/theburrowhub/heimdallm/commit/f0bfe49580990b2dfa4cf14cb0cbbc9230f151b6))
* **readme:** promote Claude OAuth path to first-class instructions ([35ec2e5](https://github.com/theburrowhub/heimdallm/commit/35ec2e522dd722daa8e4635312edf174c23b9eff))
* simplificar LLM guide — solo descargar, instalar, permitir uso ([9f5cea0](https://github.com/theburrowhub/heimdallm/commit/9f5cea00903378a0f68afb14316bb75f8d578ad5))
* spec PR comments context injection ([86a61b0](https://github.com/theburrowhub/heimdallm/commit/86a61b06c39eb6bf95a63fecc566dbf054604f4e))
* update documentation post-consolidation and rename to Heimdallm ([#37](https://github.com/theburrowhub/heimdallm/issues/37)) ([032398d](https://github.com/theburrowhub/heimdallm/commit/032398dfdd38583ef776eed2fbdee7a558fcfe0b))

## [0.3.0](https://github.com/theburrowhub/heimdallm/compare/v0.2.0...v0.3.0) (2026-04-20)


### ⚠ BREAKING CHANGES

* the `./config:/config` bind mount is replaced by a `heimdallm-config:/config` named volume. Operators with a customised `docker/config/config.toml` must copy it into the new volume before upgrading or the daemon will regenerate the file from env vars:

### Features

* add make run-linux target for Docker-based GUI testing ([#48](https://github.com/theburrowhub/heimdallm/issues/48)) ([6c3f66d](https://github.com/theburrowhub/heimdallm/commit/6c3f66dcb1ffec758c1033207f6836ff5f1bf3dd)), closes [#16](https://github.com/theburrowhub/heimdallm/issues/16)
* **api:** HTTP client for daemon REST API ([e1b1122](https://github.com/theburrowhub/heimdallm/commit/e1b1122d641a34b6301bf6494984db92f8597579))
* app icons from iconset, all UI strings in English, auto-boot flow ([1324981](https://github.com/theburrowhub/heimdallm/commit/1324981751daa5087ff5dc8a53c52776d9575da2))
* arranque automático sin config screen, repos desde PRs activas ([140c20a](https://github.com/theburrowhub/heimdallm/commit/140c20a0fdc0e02c91235c2e238146c7d58f1148))
* auto-save con debounce en Repos y Agents ([4c4ee0d](https://github.com/theburrowhub/heimdallm/commit/4c4ee0ddc69d910fab91d687c9e6176c82ce1e90))
* **config:** settings screen with poll interval, AI selection, retention ([751f323](https://github.com/theburrowhub/heimdallm/commit/751f3234ed32afdd7c987b9f43d533a06835c8fc))
* **config:** token desde gh CLI, descubrimiento de repos, config por-repo ([b3a1c55](https://github.com/theburrowhub/heimdallm/commit/b3a1c55e9f04aeb40a67048be03598473c5dfbb0))
* **config:** TOML config with defaults and per-repo AI overrides ([b3657fc](https://github.com/theburrowhub/heimdallm/commit/b3657fc4e5f1bcc1677845e6d2bd83e55a82fdeb))
* **daemon:** GET /logs/stream SSE endpoint for log tailing ([ef1a118](https://github.com/theburrowhub/heimdallm/commit/ef1a118b23e37e88e6f2edd555b6abb6656714d5))
* **daemon:** main.go wiring + LaunchAgent install/uninstall ([ab0f735](https://github.com/theburrowhub/heimdallm/commit/ab0f735f4ab14fe5adb7a1a58b022956aec037c8))
* **daemon:** size-based rotation for heimdallm.log ([#78](https://github.com/theburrowhub/heimdallm/issues/78)) ([e24a488](https://github.com/theburrowhub/heimdallm/commit/e24a4880ec2471abe213ade0a2b705d4cad8df0d))
* dashboard con 3 tabs (Reviews/Repos/Stats), /me y /stats en daemon ([1cd22a3](https://github.com/theburrowhub/heimdallm/commit/1cd22a3575c1e693d507795c18441de0aaf6575e))
* **dashboard:** PR list with severity badges and review trigger ([62ec38a](https://github.com/theburrowhub/heimdallm/commit/62ec38a3ec01d69eef61f870ed4423a07a6666ca))
* descartar PRs — dismiss/undo en dashboard y detalle ([b08f5c0](https://github.com/theburrowhub/heimdallm/commit/b08f5c0712153cbc72c271548918babf3600239c))
* **discovery:** auto-discover repos by GitHub topic tag ([#41](https://github.com/theburrowhub/heimdallm/issues/41)) ([17f91fc](https://github.com/theburrowhub/heimdallm/commit/17f91fcf5690c7446b0e07514ca775400e4e8633))
* DMG bonito con create-dmg, background personalizable en assets/dmg-background.png ([7fec3b4](https://github.com/theburrowhub/heimdallm/commit/7fec3b4efa1dd47b37ed33a926bae4bc8470ca6d))
* **docker:** web UI service in compose + make setup ([#68](https://github.com/theburrowhub/heimdallm/issues/68)) ([d81b7e8](https://github.com/theburrowhub/heimdallm/commit/d81b7e80c1ed26498c110ae7a07f7a0895d4c199))
* **executor:** add Comments to PRContext with placeholder and append fallback ([1f99180](https://github.com/theburrowhub/heimdallm/commit/1f9918063b9c25256668e2d8392901a6e67dae81))
* **executor:** AI CLI detection, execution, and JSON parsing ([98164a6](https://github.com/theburrowhub/heimdallm/commit/98164a694ba391d094354bb2d9b9e17a155b4316))
* flags Claude avanzados en pestaña Agents — effort, permission-mode, bare, etc. ([6125d3b](https://github.com/theburrowhub/heimdallm/commit/6125d3b0f0625579fbaa556ab206cf517faebd63))
* flags como chips editables + Save con feedback visual en Agents ([59d8541](https://github.com/theburrowhub/heimdallm/commit/59d8541a3bedc650097e5129ef051853f1994bfd))
* Flutter issue tracking views + daemon endpoints ([#28](https://github.com/theburrowhub/heimdallm/issues/28), [#29](https://github.com/theburrowhub/heimdallm/issues/29)) ([#46](https://github.com/theburrowhub/heimdallm/issues/46)) ([af0dcb3](https://github.com/theburrowhub/heimdallm/commit/af0dcb34e4a8ac29c8efcb5fb96bd874a0afec41))
* **flutter:** LogsScreen con SSE streaming y auto-scroll inteligente ([a56b5a4](https://github.com/theburrowhub/heimdallm/commit/a56b5a4198ce78b460038d1db39f8d09da7710ff))
* generación automática de iconos desde source 1024x1024 ([be00756](https://github.com/theburrowhub/heimdallm/commit/be00756739512d7e4bd6525fbd49d02dc80aa3cd))
* **github:** add Comment type and FetchComments for PR discussion context ([93b0247](https://github.com/theburrowhub/heimdallm/commit/93b02479d06163e5263271210f31c40476cd92c2))
* **github:** add SetPRReviewers, AddLabels, SetAssignees methods ([#56](https://github.com/theburrowhub/heimdallm/issues/56)) ([e8c1937](https://github.com/theburrowhub/heimdallm/commit/e8c1937ce9c8514066d37547395e168bea915711))
* **github:** API client for fetching PRs and diffs ([6aca63d](https://github.com/theburrowhub/heimdallm/commit/6aca63d8a5dd67aac7bbc0641cca7db86b2782c8))
* **heimdallr:** first-run setup UI — token Keychain, config desde la app, nombre Heimdallr ([1404c78](https://github.com/theburrowhub/heimdallm/commit/1404c78bf307d539829565f58d8b4b102c2236d5))
* instancia única, hide-to-tray y directorio visible en repo list ([01d6af0](https://github.com/theburrowhub/heimdallm/commit/01d6af0dee72bab0dc5049524554991c878b3858))
* **issues:** auto_implement pipeline — branch, commit, PR ([#45](https://github.com/theburrowhub/heimdallm/issues/45)) ([1186af4](https://github.com/theburrowhub/heimdallm/commit/1186af4e575bbe76c6b1d76feae5693e97fef4a7))
* **issues:** configurable prompts for auto_implement ([#55](https://github.com/theburrowhub/heimdallm/issues/55)) ([#63](https://github.com/theburrowhub/heimdallm/issues/63)) ([28b6a60](https://github.com/theburrowhub/heimdallm/commit/28b6a6005404e8ab106552443c59f76720b3e90b))
* **issues:** configurable prompts for issue triage ([#53](https://github.com/theburrowhub/heimdallm/issues/53)) ([#57](https://github.com/theburrowhub/heimdallm/issues/57)) ([ba2ea6d](https://github.com/theburrowhub/heimdallm/commit/ba2ea6d7e5bddc493810ccd72c1c8d1202a5f757))
* **issues:** GitHub client — FetchIssues with classification & priority sort ([#43](https://github.com/theburrowhub/heimdallm/issues/43)) ([4f9c574](https://github.com/theburrowhub/heimdallm/commit/4f9c574b76d8b20e910945d932220fe003f127d6))
* **issues:** integrate issue polling into daemon cycle ([#28](https://github.com/theburrowhub/heimdallm/issues/28)) ([#50](https://github.com/theburrowhub/heimdallm/issues/50)) ([4acfc25](https://github.com/theburrowhub/heimdallm/commit/4acfc25ff141896f01fb760e6db30d26edf1bdb0))
* **issues:** issue dependencies + auto-promote when blockers close ([#93](https://github.com/theburrowhub/heimdallm/issues/93)) ([6823967](https://github.com/theburrowhub/heimdallm/commit/68239676ab31fdbbd1bcde53119add5a355b82b2))
* **issues:** review_only triage pipeline + fetcher ([#44](https://github.com/theburrowhub/heimdallm/issues/44)) ([14c276f](https://github.com/theburrowhub/heimdallm/commit/14c276f7ba84e0dee55ba6502930248ebf78f4f2))
* **issues:** SQLite schema + config surface for issue tracking ([#42](https://github.com/theburrowhub/heimdallm/issues/42)) ([cad4445](https://github.com/theburrowhub/heimdallm/commit/cad4445823defae6de89dd99eb37c45fe52d41e1))
* **issues:** sub-issues support + promotion robustness (closes [#94](https://github.com/theburrowhub/heimdallm/issues/94), [#97](https://github.com/theburrowhub/heimdallm/issues/97)) ([#98](https://github.com/theburrowhub/heimdallm/issues/98)) ([6831393](https://github.com/theburrowhub/heimdallm/commit/6831393aa96063ba1757580e48bb3bdc8205c5c4))
* **logs:** UI estilo terminal — monospace, colores por nivel, wrap toggle ([631b717](https://github.com/theburrowhub/heimdallm/commit/631b717c7e5e13850dc11dc1e38686ceb3ebf997))
* **main:** app entry point with daemon lifecycle and router ([6a3f539](https://github.com/theburrowhub/heimdallm/commit/6a3f539266c64a0c6be51e75845fb9ef94754ae9))
* make release-local — firma local con Developer ID, notarización y GitHub release ([551e8ae](https://github.com/theburrowhub/heimdallm/commit/551e8aec9ddb34bf0ed3c88b15892f1e02842d12))
* **make:** add `make up-build` for local-source rebuild-and-start ([#89](https://github.com/theburrowhub/heimdallm/issues/89)) ([4b88603](https://github.com/theburrowhub/heimdallm/commit/4b886037145bc9c6ae8c535a29c929daa1cb6364))
* métricas de tiempo de revisión en Stats ([2c6c431](https://github.com/theburrowhub/heimdallm/commit/2c6c43111bcf64602a2126cda692430ff23788e4))
* **models:** PR, Review, Issue, AppConfig with json_serializable ([5e8a2f7](https://github.com/theburrowhub/heimdallm/commit/5e8a2f7141130cea7ae322466b44dc8988be3888))
* modos de revisión configurable — single (un comentario) y multi (un comentario por issue) ([a2564bb](https://github.com/theburrowhub/heimdallm/commit/a2564bb2aee4b472a3866a1a1368c6546f80680c))
* pantalla de error con mensaje claro, hint y botón Retry cuando el daemon no arranca ([84edfe3](https://github.com/theburrowhub/heimdallm/commit/84edfe3677632782f0c2e7c4a8fed2655ef3a330))
* **pipeline:** inject PR comments into AI prompt for full discussion context ([8a39fb7](https://github.com/theburrowhub/heimdallm/commit/8a39fb70b1eee35be536f655210d58c9cd769999))
* **pipeline:** review orchestration with interfaces for testability ([42fba3e](https://github.com/theburrowhub/heimdallm/commit/42fba3e8199613a186fd6ca7213a0e40bc9f023e))
* **pr-detail:** split-panel PR review screen ([32ce5cb](https://github.com/theburrowhub/heimdallm/commit/32ce5cb39d19c866c2f45cdf783d7dae37b9badf))
* prompt por repo en Repositories, PRs ordenadas pendiente→issues→resueltas, secciones colapsables ([6d5e511](https://github.com/theburrowhub/heimdallm/commit/6d5e5110e1639bd0fdf0b48eb05d4b9b873d2bfd))
* **providers:** Riverpod providers for PRs, detail, and config ([c2244b4](https://github.com/theburrowhub/heimdallm/commit/c2244b4274c378e9b6fc3b18e86edf685deacf2a))
* rediseño menú systray — limpio, orientado a acción ([938af0f](https://github.com/theburrowhub/heimdallm/commit/938af0f1dbd6949b5374223b6e5405ae580452b8))
* rename project from Heimdallr to Heimdallm (Heimdall + LLM) ([#35](https://github.com/theburrowhub/heimdallm/issues/35)) ([c3a6de5](https://github.com/theburrowhub/heimdallm/commit/c3a6de53c01ce5bf88b92e5ee9f19187ea9e825a)), closes [#22](https://github.com/theburrowhub/heimdallm/issues/22)
* repos agrupados por org + persistencia de repos no monitored ([1e411ff](https://github.com/theburrowhub/heimdallm/commit/1e411ff7e5d88e23d00ad0ac338a2cf55e5599b1))
* reviews publicadas en GitHub, no re-review si PR no cambió, retry si falla publicación ([6f874ce](https://github.com/theburrowhub/heimdallm/commit/6f874cef0e396c57792fa363bc8e6d7bb7cce379))
* scheduler, macOS notifications, and Keychain token storage ([6e5d50c](https://github.com/theburrowhub/heimdallm/commit/6e5d50cb24d8d9c73e358d6a3d5690adf358ba80))
* selector de ordenación en Reviews — Priority / Newest ([e45a2db](https://github.com/theburrowhub/heimdallm/commit/e45a2dbc91dfdb189fcf9a94cdb31914517472b4))
* **server:** REST handlers and SSE endpoint ([d20bbf2](https://github.com/theburrowhub/heimdallm/commit/d20bbf2434c86716dfb7b30b2c13f8afdf34af38))
* show GitHub review decision badge on PR list + detail ([#101](https://github.com/theburrowhub/heimdallm/issues/101)) ([0ad6eec](https://github.com/theburrowhub/heimdallm/commit/0ad6eecb84b44c77c1b79500c33d0a6e6f9a26bf))
* soporte Linux completo — credenciales, plataforma Flutter, .deb/.rpm/.AppImage ([11e63e9](https://github.com/theburrowhub/heimdallm/commit/11e63e9b477ac2b585839493c5f73b4f72e759f2))
* **sse+daemon:** SSE stream client and daemon lifecycle manager ([9227f8b](https://github.com/theburrowhub/heimdallm/commit/9227f8b45ca00c8f4c923fba81d1cf6303f13cd2))
* **sse:** fan-out SSE broker for real-time events ([ceb5996](https://github.com/theburrowhub/heimdallm/commit/ceb59969eaea9e846d744451e4e5b0facff9276a))
* **store:** SQLite store with PR, review, and config CRUD ([56cedd4](https://github.com/theburrowhub/heimdallm/commit/56cedd415d955866eea4ce321cfee2fd68a94738))
* systray menu rico con My PRs, My Reviews, Repositories, View on GH, Review Now ([1a6f1cc](https://github.com/theburrowhub/heimdallm/commit/1a6f1cc2659f4883b5e4cd7b8e2f470590f5afbf))
* tab Agents con prompts personalizados, fix Repositories (GET /config real), placeholders {title}{diff}etc ([e5a2530](https://github.com/theburrowhub/heimdallm/commit/e5a253015174edf5fc73208431c577700ec513f8))
* tab Agents, directorio local por repo y config por agente CLI ([1fe0c67](https://github.com/theburrowhub/heimdallm/commit/1fe0c67cd20de22a21e2a47e64e77a32cb579f14))
* tab Prompts con presets (Security/Performance/Architecture/etc), instrucciones vs template completo ([e13733d](https://github.com/theburrowhub/heimdallm/commit/e13733d766feda03e0c285783af83a02b2c11bb3))
* unify heimdallr + heimdallr-docker, rename to heimdallm ([#21](https://github.com/theburrowhub/heimdallm/issues/21)) ([e4d3f9d](https://github.com/theburrowhub/heimdallm/commit/e4d3f9d356748373b35838d677459db55db83cd2))
* **web_ui:** dark mode with system / light / dark toggle ([#74](https://github.com/theburrowhub/heimdallm/issues/74)) ([45cc987](https://github.com/theburrowhub/heimdallm/commit/45cc987caedbdbd08ccd94010ad4542d0d4562da))
* **web_ui:** reuse Heimdallm app icon in header + favicon ([#85](https://github.com/theburrowhub/heimdallm/issues/85)) ([53b439e](https://github.com/theburrowhub/heimdallm/commit/53b439e43335199c81d8b9eb81bdfc226c6bd652))
* **web_ui:** scaffold SvelteKit + API/SSE clients ([#30](https://github.com/theburrowhub/heimdallm/issues/30)) ([#60](https://github.com/theburrowhub/heimdallm/issues/60)) ([2ae3049](https://github.com/theburrowhub/heimdallm/commit/2ae30499b67d36cd782419ed1e33e3a37453038e))
* **web-ui:** Config, Agents and Logs routes ([#66](https://github.com/theburrowhub/heimdallm/issues/66)) ([142f87f](https://github.com/theburrowhub/heimdallm/commit/142f87fd1a85154b7ebdd2af0646d99df249fe7d))
* **widgets:** SeverityBadge, Toast, GoRouter, and screen stubs ([de95d43](https://github.com/theburrowhub/heimdallm/commit/de95d43cfd4d7cead531aa44c9a8bd5a382af767))


### Bug Fixes

* abrir en /config cuando daemon no corre, navegar a dashboard tras setup ([bd741f0](https://github.com/theburrowhub/heimdallm/commit/bd741f065d723628efe9e67fc68de2d6bcab56be))
* añadir ValidateExtraFlags a executor (reemplaza PR [#15](https://github.com/theburrowhub/heimdallm/issues/15) con conflicto) ([6d216f0](https://github.com/theburrowhub/heimdallm/commit/6d216f09ec381afbae4968bf1c65af7a373e64e0))
* applicationShouldTerminateAfterLastWindowClosed = false — tray app no sale al cerrar ventana ([7cf48cd](https://github.com/theburrowhub/heimdallm/commit/7cf48cd8cd48e43fd408b9b1af0bdd521275de4e))
* auto-review no disparaba con muchos repos — query GitHub demasiado larga ([5ef747b](https://github.com/theburrowhub/heimdallm/commit/5ef747bfdf8da874273bfdab19806fda9a2e5fd8))
* botón atrás en todas las vistas, notificaciones navegan a PR detail con pr_id ([2fa9e7f](https://github.com/theburrowhub/heimdallm/commit/2fa9e7f687e15035ef334aa6bc15a0b84370b0cd))
* botón atrás siempre visible, fallback a dashboard si no hay stack ([6054783](https://github.com/theburrowhub/heimdallm/commit/6054783eab1b2696d891bece240fa28b0341ecf5))
* botón Review/Re-review, feedback de errores y retención persistente ([8791918](https://github.com/theburrowhub/heimdallm/commit/8791918b3e15bbcab6d938e18e7a2298623e8bd8))
* capturar stdout en errores del executor — claude --bare escribe a stdout ([db8de35](https://github.com/theburrowhub/heimdallm/commit/db8de351efc1ec045f5026dea85ff0616b9c036e))
* **ci:** consolidate build jobs into release.yml ([#65](https://github.com/theburrowhub/heimdallm/issues/65)) ([3c7d1ea](https://github.com/theburrowhub/heimdallm/commit/3c7d1ea653d56d254317021698828fd4afff4cc1))
* claude falla con exit 1 — ejecutar via login shell para heredar ANTHROPIC_API_KEY ([6c8d34e](https://github.com/theburrowhub/heimdallm/commit/6c8d34ed596efab910d192b2521b7f47cb493a93))
* codesign CI preserva entitlements, main() captura errores de init, daemon path con debugPrint ([26595ea](https://github.com/theburrowhub/heimdallm/commit/26595eac37e55dfa8c2db4fa673a8bd200f3a2fa))
* config perdida entre compilaciones — dev-stop mata UI + skip single-instance en debug ([5ce0dee](https://github.com/theburrowhub/heimdallm/commit/5ce0dee25a3119c10f59feaa8b3dd094edec2c4c))
* config save + reload resilience (three linked bugs) ([#100](https://github.com/theburrowhub/heimdallm/issues/100)) ([d018754](https://github.com/theburrowhub/heimdallm/commit/d018754fe15cccdbefde5aca45bcf1d43cae1cd1))
* curly braces en _setError (flutter analyze) ([455b984](https://github.com/theburrowhub/heimdallm/commit/455b9848ebefad244b17c3547e771c64545bec28))
* daemon arranca sin repos, recarga config via POST /reload, dashboard sin panic ([b591612](https://github.com/theburrowhub/heimdallm/commit/b59161209b5f5a5d77d4916386eed99bf0aa9f0a))
* daemon en ProcessStartMode.detached — sobrevive al cierre de Flutter ([e9e3d82](https://github.com/theburrowhub/heimdallm/commit/e9e3d825e807e778fdf657c5f0d2fb340f8481ed))
* **daemon:** accept read-only fields in PUT /config so web UI saves don't 400 ([#87](https://github.com/theburrowhub/heimdallm/issues/87)) ([4a49c96](https://github.com/theburrowhub/heimdallm/commit/4a49c9647f4298c4badcdb66e424473d28329f45)), closes [#86](https://github.com/theburrowhub/heimdallm/issues/86)
* **daemon:** harden store-layer merge — atomic, strict reload, drop server_port ([#82](https://github.com/theburrowhub/heimdallm/issues/82)) ([4cec262](https://github.com/theburrowhub/heimdallm/commit/4cec2629f1c9a54b03d542752b5fce2b16ae8dc8))
* **daemon:** make /logs stream work under Docker ([#76](https://github.com/theburrowhub/heimdallm/issues/76)) ([6fbd26c](https://github.com/theburrowhub/heimdallm/commit/6fbd26c397f80adcfb297f20e7ae76edd8dc2af3))
* **daemon:** make PUT /config persist — third precedence layer (store &gt; env &gt; TOML) ([#80](https://github.com/theburrowhub/heimdallm/issues/80)) ([61f8fa4](https://github.com/theburrowhub/heimdallm/commit/61f8fa4c3851fa9d7b5ac43f8119fb3f13361c18)), closes [#79](https://github.com/theburrowhub/heimdallm/issues/79)
* **daemon:** write api_token with world-readable perms (0644) ([#72](https://github.com/theburrowhub/heimdallm/issues/72)) ([6f8efbe](https://github.com/theburrowhub/heimdallm/commit/6f8efbea00d3c0e9ff5526c269b5c45dfaa027e7)), closes [#71](https://github.com/theburrowhub/heimdallm/issues/71)
* desactivar app sandbox (bloquea Process.start), simplificar make dev ([408596f](https://github.com/theburrowhub/heimdallm/commit/408596fd11931283c85198320c5f906daa59c912))
* dialog prompts usa SizedBox en lugar de ConstrainedBox para evitar unbounded height ([862dde4](https://github.com/theburrowhub/heimdallm/commit/862dde411ce129f3d7d8e67c24cf5b1767a5905a))
* **discovery:** add non_monitored blacklist, org inference, and count drop warning ([#47](https://github.com/theburrowhub/heimdallm/issues/47)) ([320634d](https://github.com/theburrowhub/heimdallm/commit/320634dfc5a23f403b7dff671c02ffd531c2f35c)), closes [#39](https://github.com/theburrowhub/heimdallm/issues/39)
* **docker:** correct web service build context ([5623c52](https://github.com/theburrowhub/heimdallm/commit/5623c52c99301ae6107ae1b6630e849e5d1d56f0))
* **docker:** forward HEIMDALLM_ISSUE_* + HEIMDALLM_DISCOVERY_* env vars ([#96](https://github.com/theburrowhub/heimdallm/issues/96)) ([310c048](https://github.com/theburrowhub/heimdallm/commit/310c048deea31d4505c97545fafbc87637dece00))
* excluir PRs sin repo del dashboard ([dfcc280](https://github.com/theburrowhub/heimdallm/commit/dfcc280ad775f3059bef41a94bc5ce1df9f775a7))
* executor busca CLI en login shell — /opt/homebrew/bin invisible desde GUI ([a811fe3](https://github.com/theburrowhub/heimdallm/commit/a811fe31da00fcdbe078bc811224a14dfc0a3ff7))
* **executor,github:** restore PATH correctly, per-CLI args, proper URL encoding ([72bedc7](https://github.com/theburrowhub/heimdallm/commit/72bedc7cc77ff225b865e0220f6dae5e6695c972))
* **executor:** add opencode CLI support in buildArgs ([#62](https://github.com/theburrowhub/heimdallm/issues/62)) ([8ef0a7b](https://github.com/theburrowhub/heimdallm/commit/8ef0a7b90c72db15ffe544debea1bbd9b3081102))
* FetchPRs sin repos busca todas las PRs del usuario, sin guard vacío ([37a0d9d](https://github.com/theburrowhub/heimdallm/commit/37a0d9d2d359d9c139113661c60ec14d36be0222))
* **flutter:** SSE disconnect closes subscription, triggerReview as Notifier ([0389569](https://github.com/theburrowhub/heimdallm/commit/0389569b5a2eb50a481a72fc040a370a23032ab6))
* gh CLI lookup via login shell y paths hardcodeados, sin validación de repos ([7e4f228](https://github.com/theburrowhub/heimdallm/commit/7e4f22889e768c684b7dff5a8e5eb152ddfefb9c))
* import DaemonLifecycle en main.dart, _daemonBinaryPath delega sin duplicar lógica ([2d8791c](https://github.com/theburrowhub/heimdallm/commit/2d8791ce0e2501681ba0315edeed59059e3c54c9))
* layout tile PR, orden severidades y spinner de revisión en curso ([fc43e9e](https://github.com/theburrowhub/heimdallm/commit/fc43e9ec8b48ba7e49be909eab1ef44461bae7b8))
* Linux taskbar icon not showing on GNOME ([#10](https://github.com/theburrowhub/heimdallm/issues/10)) ([#11](https://github.com/theburrowhub/heimdallm/issues/11)) ([d2a1865](https://github.com/theburrowhub/heimdallm/commit/d2a1865324e5d8f6f8e8ee3f1498647a13a1fbf3))
* **logs:** leer stderr log + header auth correcto en SseClient ([8958f33](https://github.com/theburrowhub/heimdallm/commit/8958f339348659459a315b6f014b542f635723f9))
* **main:** remove dead broker field, stop broker on shutdown, modern launchctl, ParseDuration ([1c8acfe](https://github.com/theburrowhub/heimdallm/commit/1c8acfe96029ea497fabc8aeb5571d52e0102cb6))
* no pasar stdin por el login shell — consumía el prompt enviado a claude ([d0347c7](https://github.com/theburrowhub/heimdallm/commit/d0347c73d54e9c1419d68d61060106e0133b368c))
* nombre Heimdallr en ventana, icono en menubar macOS, splash sin timeout ([d0e3caf](https://github.com/theburrowhub/heimdallm/commit/d0e3caf83a53302f3eb6e562d9a797b21a948d1e))
* normalizar strings vacíos a null en repo_overrides del config ([4cd53de](https://github.com/theburrowhub/heimdallm/commit/4cd53de2aeb02c3a0b3c618060dfb93561ab109d))
* notificaciones solo desde Flutter, no parpadeo, layout responsive, Review funciona, Open on GitHub ([8b939a3](https://github.com/theburrowhub/heimdallm/commit/8b939a3d4827a4f9cf093340593efc7072dad08b))
* overflow en preset cards y stats bar chart ([0a75128](https://github.com/theburrowhub/heimdallm/commit/0a7512876692a69f08072bbb70a14e1b57cb219e))
* platform-agnostic daemon log path in /logs/stream ([f58578b](https://github.com/theburrowhub/heimdallm/commit/f58578b98b47d7b21228dacd786fba88484c4dc3))
* PRs con repo vacío — botón deshabilitado, aviso y SSE error propagado ([3987f2e](https://github.com/theburrowhub/heimdallm/commit/3987f2ee0feed5972014bd5521c45564161d14b5))
* PRs ordenadas por fecha desc dentro de cada nivel de severidad ([9738112](https://github.com/theburrowhub/heimdallm/commit/9738112a266397c91361e120d027e43dcac24ec2))
* queries GitHub separadas por qualifier (no OR), resolve repo desde repository_url ([204eb5b](https://github.com/theburrowhub/heimdallm/commit/204eb5baa66155b81dc9547b1ba46d5ccbb9fbbd))
* re-review loop — gracia de 30s para el updated_at que GitHub cambia al postear review ([9e8006c](https://github.com/theburrowhub/heimdallm/commit/9e8006ce2883ae192457a742ef8f53424a394742))
* re-reviews no longer repeat false positives — structured review cycle context ([#92](https://github.com/theburrowhub/heimdallm/issues/92)) ([1cc96b5](https://github.com/theburrowhub/heimdallm/commit/1cc96b5ac480fe6e0132db074a9b8534387dec78))
* renombrar rutas auto-pr → heimdallr en logs y LaunchAgent ([4c13332](https://github.com/theburrowhub/heimdallm/commit/4c13332377552bfbe8e48e6c84fb833306db7ef2))
* renombrar todo a Heimdallr, make dev completo para pruebas locales ([925d267](https://github.com/theburrowhub/heimdallm/commit/925d2679fb915785084b763f75e8b6c57e2ff143))
* retention no se guardaba + SnackBar permanente en dismiss ([2f009ad](https://github.com/theburrowhub/heimdallm/commit/2f009ad4d36eeb568a52b9a50dd5eeead50540bb))
* reviews en goroutine — poll loop no bloquea durante análisis largos ([81b937d](https://github.com/theburrowhub/heimdallm/commit/81b937d2cbefcb1b53a0555d1e3a002733eebd55))
* scheduler safe double-stop, SSE unsubscribe non-blocking after shutdown ([8e7c02f](https://github.com/theburrowhub/heimdallm/commit/8e7c02f9d00e23ca6d353d816cd880d1a24327a0))
* **security:** abort startup if API token cannot be created ([f1cd314](https://github.com/theburrowhub/heimdallm/commit/f1cd314e63ac597b50fb409c0c9605c7162a8054))
* **security:** allowlist CLI names + positional arg in resolveCLIPath (issue [#2](https://github.com/theburrowhub/heimdallm/issues/2)) ([#8](https://github.com/theburrowhub/heimdallm/issues/8)) ([ac1d5d4](https://github.com/theburrowhub/heimdallm/commit/ac1d5d40871b665835a4dcc21c71505730b07235))
* **security:** authenticate mutating API endpoints with per-daemon token (issue [#3](https://github.com/theburrowhub/heimdallm/issues/3)) ([#9](https://github.com/theburrowhub/heimdallm/issues/9)) ([7a73e03](https://github.com/theburrowhub/heimdallm/commit/7a73e031eca1ce6b6b4894cf17aaa23fb20f1a0e))
* **security:** block additional credential directories from AI workdir ([c9b54a5](https://github.com/theburrowhub/heimdallm/commit/c9b54a5ef17827b0feed8e52936bf11225578293))
* **security:** catch --flag=value bypass in ValidateExtraFlags, block --permission-mode ([#18](https://github.com/theburrowhub/heimdallm/issues/18)) ([fbc59f5](https://github.com/theburrowhub/heimdallm/commit/fbc59f5cf5bcbabfd12e9b9b86a218eb722c46ea))
* **security:** corregir 3 vulnerabilidades detectadas en auditoría ([#20](https://github.com/theburrowhub/heimdallm/issues/20)) ([94ce891](https://github.com/theburrowhub/heimdallm/commit/94ce891d936a4ca9d5e7ad749a15cdf5f97a75ca))
* **security:** corregir vulnerabilidades backend daemon (C-1, C-2, A-1, A-2, A-3, M-1, M-2, M-4, M-5, B-1) ([c8a15ab](https://github.com/theburrowhub/heimdallm/commit/c8a15ab8478e45e61f66283fa66bcc1935c5ccb5))
* **security:** corregir vulnerabilidades Flutter frontend (C-3, C-4, A-7, M-9, B-3) ([6d6d619](https://github.com/theburrowhub/heimdallm/commit/6d6d6191f8b6b90be46139bfec835c4748b4f63f))
* **security:** corregir vulnerabilidades infra (A-4, A-5, A-6, M-3, M-6, M-7, M-8) ([e079e53](https://github.com/theburrowhub/heimdallm/commit/e079e534a8ad57ceadb5103ec409c899ce1d8e0f))
* **security:** escape user strings in TOML config generation (issue [#6](https://github.com/theburrowhub/heimdallm/issues/6)) ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([7acb643](https://github.com/theburrowhub/heimdallm/commit/7acb64377522ad81d48ba3079a87424437074d5b))
* **security:** limit concurrent review triggers with counting semaphore ([3befdfe](https://github.com/theburrowhub/heimdallm/commit/3befdfe9d5f755640ccbbc5d12ea34c36daedefb))
* **security:** protect cachedLogin with mutex to eliminate data race ([d47adbc](https://github.com/theburrowhub/heimdallm/commit/d47adbc6154b69f2e72d100db01f489d3e2f353f))
* **security:** remove CORS wildcard from SSE endpoint (issue [#4](https://github.com/theburrowhub/heimdallm/issues/4)) ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([65ce4b1](https://github.com/theburrowhub/heimdallm/commit/65ce4b1b4fb05815dfa352481733ae9e5ecc8040))
* **security:** require auth on GET /config and GET /agents; allowlist PUT /config keys ([#19](https://github.com/theburrowhub/heimdallm/issues/19)) ([7d72a86](https://github.com/theburrowhub/heimdallm/commit/7d72a8613b1a61acdcca5b43f3352527992bb738))
* **security:** require auth token on /me, /prs, /stats endpoints ([2eb611a](https://github.com/theburrowhub/heimdallm/commit/2eb611a40aed083337f58d0f60a394debb63c253))
* **security:** resolve symlinks in ValidateWorkDir before applying denylist ([#17](https://github.com/theburrowhub/heimdallm/issues/17)) ([a33e400](https://github.com/theburrowhub/heimdallm/commit/a33e4006deea72aa0a3afca4803ba02e82c4fb04))
* **security:** use json.Marshal instead of fmt.Sprintf for SSE event JSON ([3657923](https://github.com/theburrowhub/heimdallm/commit/3657923109c6b2c0146649eeb41fb7043ec54d36))
* **security:** validate config values in PUT /config ([406a4b0](https://github.com/theburrowhub/heimdallm/commit/406a4b04e7203441ce6c71676df4f7ca16e89775))
* **security:** validate WorkDir before setting as AI CLI working directory ([#13](https://github.com/theburrowhub/heimdallm/issues/13)) ([750abd8](https://github.com/theburrowhub/heimdallm/commit/750abd8bd9a266db7a122cea2c562e31175e9e97))
* setPreventClose desde postFrameCallback — garantiza que el window está listo ([b383daf](https://github.com/theburrowhub/heimdallm/commit/b383dafacf03011cf076057026346efdfccafb9d))
* show() directo en setupWindow — waitUntilReadyToShow no dispara en bundles de producción ([51b0142](https://github.com/theburrowhub/heimdallm/commit/51b01423812181de3128fa1909a543b9098327e3))
* simplificar detección de token gh CLI, eliminar doble llamada ([cef3738](https://github.com/theburrowhub/heimdallm/commit/cef3738d869e30d66621d7df3a653ea87d674ce8))
* single instance en todos los modos — check activo en debug + dev-stop más agresivo ([676ab7a](https://github.com/theburrowhub/heimdallm/commit/676ab7a0223889c54089ed0720d1b4865b4380dc))
* single instance via PID file — funciona en debug y producción ([c22eb21](https://github.com/theburrowhub/heimdallm/commit/c22eb21d7213cb4ec64799b5b573813efea7b708))
* single instance vía SIGUSR1 — la app lo gestiona sin depender del OS ni del Makefile ([4f72082](https://github.com/theburrowhub/heimdallm/commit/4f720822420c22c0268bf91886809e9a78c8ef3d))
* SnackBar dismiss — showCloseIcon + duration explícito en todos los snackbars ([29d9501](https://github.com/theburrowhub/heimdallm/commit/29d9501bd7be01b69d36627bd5d0060636d3b408))
* solo high severity bloquea (REQUEST_CHANGES), todo lo demás aprueba (APPROVE) ([32db204](https://github.com/theburrowhub/heimdallm/commit/32db204ba97b8a5ce8fba92eef8d7a3bf01c1a72))
* splash infinita hasta que daemon responde, sin fallback a Settings si hay token ([24e8ced](https://github.com/theburrowhub/heimdallm/commit/24e8ced64c6656643090d74a23f41cf372c8b2ea))
* SSE reconnect + sort persistente en Reviews ([40e13a5](https://github.com/theburrowhub/heimdallm/commit/40e13a599ac45d90749db449b1a6810b5b2860b7))
* **sse:** close subscriber channels on broker Stop() ([199c478](https://github.com/theburrowhub/heimdallm/commit/199c4780fa8c816b62b964af7744ceeb2883b63c))
* **sse:** enviar token de auth en SseClient — corrige 401 en /events y /logs/stream ([d6227be](https://github.com/theburrowhub/heimdallm/commit/d6227be73b61fbc885fd49b33719d2fc311ee11e))
* **store:** add json tags to PR and Review structs for snake_case wire format ([76a60ed](https://github.com/theburrowhub/heimdallm/commit/76a60eda55a2bed1380987a7ae09309a7b211f58))
* **store:** use SQLite datetime format, propagate time parse errors ([d121755](https://github.com/theburrowhub/heimdallm/commit/d1217553793de000625f24fefc0c295cdc7fd879))
* sudo gem install fpm — permisos en Ubuntu CI ([8c2e757](https://github.com/theburrowhub/heimdallm/commit/8c2e757c3059f3cc5471decd0d36166822cdcd3a))
* tamaño ventana, notificaciones Flutter (icono correcto + click abre PR), botón atrás ([b032ac5](https://github.com/theburrowhub/heimdallm/commit/b032ac51a671cfaf060880af2c311d2969df1d10))
* test config_test actualizado (claude movido a Agents tab) + rpm en lugar de rpm-build en CI ([9e616f6](https://github.com/theburrowhub/heimdallm/commit/9e616f6b7187c409c6d2b7ed080b2d195f218ce5))
* tray mostraba mis PRs cuando me aún no cargó — prsProvider depende de meProvider ([496d3e3](https://github.com/theburrowhub/heimdallm/commit/496d3e3fdef9f710c31f19a31dcd9b611e11a04d))
* validar cli_flags de perfiles de prompt contra denylist antes de ejecutar ([faa8862](https://github.com/theburrowhub/heimdallm/commit/faa8862fa6774e3b8ff5804bb433fd11094a05a1))


### Documentation

* actualizar README, LLM guide y GitHub Pages para Linux y modos de revisión ([feab4b5](https://github.com/theburrowhub/heimdallm/commit/feab4b587cfa6bcd476c8b2247b2a225373bb1f2))
* add auto-pr design spec ([42cc246](https://github.com/theburrowhub/heimdallm/commit/42cc2466765a4e785838803ab1c13c64029c5820))
* add daemon and Flutter implementation plans ([75ba4bd](https://github.com/theburrowhub/heimdallm/commit/75ba4bd61a598a6693cb6c3b155fc4e3dbc4657d))
* entitlements embebidos en LLM guide (sin depender del repo), hdiutil detach robusto ([508b8df](https://github.com/theburrowhub/heimdallm/commit/508b8df14839069328cdac69d062ca0a575558e0))
* Heimdallm v2 design spec — issue tracking, rename, web UI ([43b4cb6](https://github.com/theburrowhub/heimdallm/commit/43b4cb6905b01f3cb778812e0f065c30a520714f))
* plan PR comments context injection ([ef214d1](https://github.com/theburrowhub/heimdallm/commit/ef214d1d0ac57449103f84308887273ae73b77c4))
* README, LLM-HOW-TO-INSTALL y GitHub Pages ([3e15bdc](https://github.com/theburrowhub/heimdallm/commit/3e15bdcc83955b6ddcbc311d1c85a7ad923389af))
* **readme:** cover three install gotchas that tripped a real user ([d8b16e9](https://github.com/theburrowhub/heimdallm/commit/d8b16e9eeb72d5d20348abf915f96f215118db75))
* **readme:** document issue pipeline, web UI, and topic discovery ([e03f3cb](https://github.com/theburrowhub/heimdallm/commit/e03f3cb05c7747acb3a1f0fffba1d1d148d26fd4))
* **readme:** document reusing host AI auth inside Docker ([f0bfe49](https://github.com/theburrowhub/heimdallm/commit/f0bfe49580990b2dfa4cf14cb0cbbc9230f151b6))
* **readme:** promote Claude OAuth path to first-class instructions ([35ec2e5](https://github.com/theburrowhub/heimdallm/commit/35ec2e522dd722daa8e4635312edf174c23b9eff))
* simplificar LLM guide — solo descargar, instalar, permitir uso ([9f5cea0](https://github.com/theburrowhub/heimdallm/commit/9f5cea00903378a0f68afb14316bb75f8d578ad5))
* spec PR comments context injection ([86a61b0](https://github.com/theburrowhub/heimdallm/commit/86a61b06c39eb6bf95a63fecc566dbf054604f4e))
* update documentation post-consolidation and rename to Heimdallm ([#37](https://github.com/theburrowhub/heimdallm/issues/37)) ([032398d](https://github.com/theburrowhub/heimdallm/commit/032398dfdd38583ef776eed2fbdee7a558fcfe0b))

## [0.2.0](https://github.com/theburrowhub/heimdallm/compare/v0.1.8...v0.2.0) (2026-04-20)


### ⚠ BREAKING CHANGES

* the `./config:/config` bind mount is replaced by a `heimdallm-config:/config` named volume. Operators with a customised `docker/config/config.toml` must copy it into the new volume before upgrading or the daemon will regenerate the file from env vars:

### Bug Fixes

* config save + reload resilience (three linked bugs) ([#100](https://github.com/theburrowhub/heimdallm/issues/100)) ([d018754](https://github.com/theburrowhub/heimdallm/commit/d018754fe15cccdbefde5aca45bcf1d43cae1cd1))

## [0.1.8](https://github.com/theburrowhub/heimdallm/compare/v0.1.7...v0.1.8) (2026-04-20)


### Features

* **issues:** issue dependencies + auto-promote when blockers close ([#93](https://github.com/theburrowhub/heimdallm/issues/93)) ([6823967](https://github.com/theburrowhub/heimdallm/commit/68239676ab31fdbbd1bcde53119add5a355b82b2))
* **issues:** sub-issues support + promotion robustness (closes [#94](https://github.com/theburrowhub/heimdallm/issues/94), [#97](https://github.com/theburrowhub/heimdallm/issues/97)) ([#98](https://github.com/theburrowhub/heimdallm/issues/98)) ([6831393](https://github.com/theburrowhub/heimdallm/commit/6831393aa96063ba1757580e48bb3bdc8205c5c4))
* **make:** add `make up-build` for local-source rebuild-and-start ([#89](https://github.com/theburrowhub/heimdallm/issues/89)) ([4b88603](https://github.com/theburrowhub/heimdallm/commit/4b886037145bc9c6ae8c535a29c929daa1cb6364))
* show GitHub review decision badge on PR list + detail ([#101](https://github.com/theburrowhub/heimdallm/issues/101)) ([0ad6eec](https://github.com/theburrowhub/heimdallm/commit/0ad6eecb84b44c77c1b79500c33d0a6e6f9a26bf))
* **web_ui:** reuse Heimdallm app icon in header + favicon ([#85](https://github.com/theburrowhub/heimdallm/issues/85)) ([53b439e](https://github.com/theburrowhub/heimdallm/commit/53b439e43335199c81d8b9eb81bdfc226c6bd652))


### Bug Fixes

* **ci:** consolidate build jobs into release.yml ([#65](https://github.com/theburrowhub/heimdallm/issues/65)) ([3c7d1ea](https://github.com/theburrowhub/heimdallm/commit/3c7d1ea653d56d254317021698828fd4afff4cc1))
* **daemon:** accept read-only fields in PUT /config so web UI saves don't 400 ([#87](https://github.com/theburrowhub/heimdallm/issues/87)) ([4a49c96](https://github.com/theburrowhub/heimdallm/commit/4a49c9647f4298c4badcdb66e424473d28329f45)), closes [#86](https://github.com/theburrowhub/heimdallm/issues/86)
* **daemon:** harden store-layer merge — atomic, strict reload, drop server_port ([#82](https://github.com/theburrowhub/heimdallm/issues/82)) ([4cec262](https://github.com/theburrowhub/heimdallm/commit/4cec2629f1c9a54b03d542752b5fce2b16ae8dc8))
* **docker:** forward HEIMDALLM_ISSUE_* + HEIMDALLM_DISCOVERY_* env vars ([#96](https://github.com/theburrowhub/heimdallm/issues/96)) ([310c048](https://github.com/theburrowhub/heimdallm/commit/310c048deea31d4505c97545fafbc87637dece00))
* re-reviews no longer repeat false positives — structured review cycle context ([#92](https://github.com/theburrowhub/heimdallm/issues/92)) ([1cc96b5](https://github.com/theburrowhub/heimdallm/commit/1cc96b5ac480fe6e0132db074a9b8534387dec78))

## [0.1.7](https://github.com/theburrowhub/heimdallm/compare/v0.1.6...v0.1.7) (2026-04-20)


### Features

* **daemon:** size-based rotation for heimdallm.log ([#78](https://github.com/theburrowhub/heimdallm/issues/78)) ([e24a488](https://github.com/theburrowhub/heimdallm/commit/e24a4880ec2471abe213ade0a2b705d4cad8df0d))
* **docker:** web UI service in compose + make setup ([#68](https://github.com/theburrowhub/heimdallm/issues/68)) ([d81b7e8](https://github.com/theburrowhub/heimdallm/commit/d81b7e80c1ed26498c110ae7a07f7a0895d4c199))
* **web_ui:** dark mode with system / light / dark toggle ([#74](https://github.com/theburrowhub/heimdallm/issues/74)) ([45cc987](https://github.com/theburrowhub/heimdallm/commit/45cc987caedbdbd08ccd94010ad4542d0d4562da))
* **web-ui:** Config, Agents and Logs routes ([#66](https://github.com/theburrowhub/heimdallm/issues/66)) ([142f87f](https://github.com/theburrowhub/heimdallm/commit/142f87fd1a85154b7ebdd2af0646d99df249fe7d))


### Bug Fixes

* **daemon:** make /logs stream work under Docker ([#76](https://github.com/theburrowhub/heimdallm/issues/76)) ([6fbd26c](https://github.com/theburrowhub/heimdallm/commit/6fbd26c397f80adcfb297f20e7ae76edd8dc2af3))
* **daemon:** make PUT /config persist — third precedence layer (store &gt; env &gt; TOML) ([#80](https://github.com/theburrowhub/heimdallm/issues/80)) ([61f8fa4](https://github.com/theburrowhub/heimdallm/commit/61f8fa4c3851fa9d7b5ac43f8119fb3f13361c18)), closes [#79](https://github.com/theburrowhub/heimdallm/issues/79)
* **daemon:** write api_token with world-readable perms (0644) ([#72](https://github.com/theburrowhub/heimdallm/issues/72)) ([6f8efbe](https://github.com/theburrowhub/heimdallm/commit/6f8efbea00d3c0e9ff5526c269b5c45dfaa027e7)), closes [#71](https://github.com/theburrowhub/heimdallm/issues/71)
* **docker:** correct web service build context ([5623c52](https://github.com/theburrowhub/heimdallm/commit/5623c52c99301ae6107ae1b6630e849e5d1d56f0))


### Documentation

* **readme:** cover three install gotchas that tripped a real user ([d8b16e9](https://github.com/theburrowhub/heimdallm/commit/d8b16e9eeb72d5d20348abf915f96f215118db75))
* **readme:** document issue pipeline, web UI, and topic discovery ([e03f3cb](https://github.com/theburrowhub/heimdallm/commit/e03f3cb05c7747acb3a1f0fffba1d1d148d26fd4))
* **readme:** document reusing host AI auth inside Docker ([f0bfe49](https://github.com/theburrowhub/heimdallm/commit/f0bfe49580990b2dfa4cf14cb0cbbc9230f151b6))
* **readme:** promote Claude OAuth path to first-class instructions ([35ec2e5](https://github.com/theburrowhub/heimdallm/commit/35ec2e522dd722daa8e4635312edf174c23b9eff))

## [0.1.6](https://github.com/theburrowhub/heimdallm/compare/v0.1.5...v0.1.6) (2026-04-19)


### Features

* **github:** add SetPRReviewers, AddLabels, SetAssignees methods ([#56](https://github.com/theburrowhub/heimdallm/issues/56)) ([e8c1937](https://github.com/theburrowhub/heimdallm/commit/e8c1937ce9c8514066d37547395e168bea915711))
* **web_ui:** scaffold SvelteKit + API/SSE clients ([#30](https://github.com/theburrowhub/heimdallm/issues/30)) ([#60](https://github.com/theburrowhub/heimdallm/issues/60)) ([2ae3049](https://github.com/theburrowhub/heimdallm/commit/2ae30499b67d36cd782419ed1e33e3a37453038e))

## [0.1.5](https://github.com/theburrowhub/heimdallm/compare/v0.1.4...v0.1.5) (2026-04-18)


### Features

* **issues:** configurable prompts for auto_implement ([#55](https://github.com/theburrowhub/heimdallm/issues/55)) ([#63](https://github.com/theburrowhub/heimdallm/issues/63)) ([28b6a60](https://github.com/theburrowhub/heimdallm/commit/28b6a6005404e8ab106552443c59f76720b3e90b))
* **issues:** configurable prompts for issue triage ([#53](https://github.com/theburrowhub/heimdallm/issues/53)) ([#57](https://github.com/theburrowhub/heimdallm/issues/57)) ([ba2ea6d](https://github.com/theburrowhub/heimdallm/commit/ba2ea6d7e5bddc493810ccd72c1c8d1202a5f757))


### Bug Fixes

* **executor:** add opencode CLI support in buildArgs ([#62](https://github.com/theburrowhub/heimdallm/issues/62)) ([8ef0a7b](https://github.com/theburrowhub/heimdallm/commit/8ef0a7b90c72db15ffe544debea1bbd9b3081102))

## [0.1.4](https://github.com/theburrowhub/heimdallm/compare/v0.1.3...v0.1.4) (2026-04-17)


### Features

* **issues:** integrate issue polling into daemon cycle ([#28](https://github.com/theburrowhub/heimdallm/issues/28)) ([#50](https://github.com/theburrowhub/heimdallm/issues/50)) ([4acfc25](https://github.com/theburrowhub/heimdallm/commit/4acfc25ff141896f01fb760e6db30d26edf1bdb0))

## [0.1.3](https://github.com/theburrowhub/heimdallm/compare/v0.1.2...v0.1.3) (2026-04-17)


### Features

* add make run-linux target for Docker-based GUI testing ([#48](https://github.com/theburrowhub/heimdallm/issues/48)) ([6c3f66d](https://github.com/theburrowhub/heimdallm/commit/6c3f66dcb1ffec758c1033207f6836ff5f1bf3dd)), closes [#16](https://github.com/theburrowhub/heimdallm/issues/16)
* **issues:** auto_implement pipeline — branch, commit, PR ([#45](https://github.com/theburrowhub/heimdallm/issues/45)) ([1186af4](https://github.com/theburrowhub/heimdallm/commit/1186af4e575bbe76c6b1d76feae5693e97fef4a7))


### Bug Fixes

* **discovery:** add non_monitored blacklist, org inference, and count drop warning ([#47](https://github.com/theburrowhub/heimdallm/issues/47)) ([320634d](https://github.com/theburrowhub/heimdallm/commit/320634dfc5a23f403b7dff671c02ffd531c2f35c)), closes [#39](https://github.com/theburrowhub/heimdallm/issues/39)

## [0.1.2](https://github.com/theburrowhub/heimdallm/compare/v0.1.1...v0.1.2) (2026-04-17)


### Features

* **discovery:** auto-discover repos by GitHub topic tag ([#41](https://github.com/theburrowhub/heimdallm/issues/41)) ([17f91fc](https://github.com/theburrowhub/heimdallm/commit/17f91fcf5690c7446b0e07514ca775400e4e8633))
* **issues:** GitHub client — FetchIssues with classification & priority sort ([#43](https://github.com/theburrowhub/heimdallm/issues/43)) ([4f9c574](https://github.com/theburrowhub/heimdallm/commit/4f9c574b76d8b20e910945d932220fe003f127d6))
* **issues:** review_only triage pipeline + fetcher ([#44](https://github.com/theburrowhub/heimdallm/issues/44)) ([14c276f](https://github.com/theburrowhub/heimdallm/commit/14c276f7ba84e0dee55ba6502930248ebf78f4f2))
* **issues:** SQLite schema + config surface for issue tracking ([#42](https://github.com/theburrowhub/heimdallm/issues/42)) ([cad4445](https://github.com/theburrowhub/heimdallm/commit/cad4445823defae6de89dd99eb37c45fe52d41e1))


### Documentation

* update documentation post-consolidation and rename to Heimdallm ([#37](https://github.com/theburrowhub/heimdallm/issues/37)) ([032398d](https://github.com/theburrowhub/heimdallm/commit/032398dfdd38583ef776eed2fbdee7a558fcfe0b))

## [0.1.1](https://github.com/theburrowhub/heimdallm/compare/v0.1.0...v0.1.1) (2026-04-16)


### Features

* auto-save con debounce en Repos y Agents ([4c4ee0d](https://github.com/theburrowhub/heimdallm/commit/4c4ee0ddc69d910fab91d687c9e6176c82ce1e90))
* **daemon:** GET /logs/stream SSE endpoint for log tailing ([ef1a118](https://github.com/theburrowhub/heimdallm/commit/ef1a118b23e37e88e6f2edd555b6abb6656714d5))
* descartar PRs — dismiss/undo en dashboard y detalle ([b08f5c0](https://github.com/theburrowhub/heimdallm/commit/b08f5c0712153cbc72c271548918babf3600239c))
* **executor:** add Comments to PRContext with placeholder and append fallback ([1f99180](https://github.com/theburrowhub/heimdallm/commit/1f9918063b9c25256668e2d8392901a6e67dae81))
* flags Claude avanzados en pestaña Agents — effort, permission-mode, bare, etc. ([6125d3b](https://github.com/theburrowhub/heimdallm/commit/6125d3b0f0625579fbaa556ab206cf517faebd63))
* flags como chips editables + Save con feedback visual en Agents ([59d8541](https://github.com/theburrowhub/heimdallm/commit/59d8541a3bedc650097e5129ef051853f1994bfd))
* **flutter:** LogsScreen con SSE streaming y auto-scroll inteligente ([a56b5a4](https://github.com/theburrowhub/heimdallm/commit/a56b5a4198ce78b460038d1db39f8d09da7710ff))
* generación automática de iconos desde source 1024x1024 ([be00756](https://github.com/theburrowhub/heimdallm/commit/be00756739512d7e4bd6525fbd49d02dc80aa3cd))
* **github:** add Comment type and FetchComments for PR discussion context ([93b0247](https://github.com/theburrowhub/heimdallm/commit/93b02479d06163e5263271210f31c40476cd92c2))
* instancia única, hide-to-tray y directorio visible en repo list ([01d6af0](https://github.com/theburrowhub/heimdallm/commit/01d6af0dee72bab0dc5049524554991c878b3858))
* **logs:** UI estilo terminal — monospace, colores por nivel, wrap toggle ([631b717](https://github.com/theburrowhub/heimdallm/commit/631b717c7e5e13850dc11dc1e38686ceb3ebf997))
* métricas de tiempo de revisión en Stats ([2c6c431](https://github.com/theburrowhub/heimdallm/commit/2c6c43111bcf64602a2126cda692430ff23788e4))
* modos de revisión configurable — single (un comentario) y multi (un comentario por issue) ([a2564bb](https://github.com/theburrowhub/heimdallm/commit/a2564bb2aee4b472a3866a1a1368c6546f80680c))
* **pipeline:** inject PR comments into AI prompt for full discussion context ([8a39fb7](https://github.com/theburrowhub/heimdallm/commit/8a39fb70b1eee35be536f655210d58c9cd769999))
* rediseño menú systray — limpio, orientado a acción ([938af0f](https://github.com/theburrowhub/heimdallm/commit/938af0f1dbd6949b5374223b6e5405ae580452b8))
* rename project from Heimdallr to Heimdallm (Heimdall + LLM) ([#35](https://github.com/theburrowhub/heimdallm/issues/35)) ([c3a6de5](https://github.com/theburrowhub/heimdallm/commit/c3a6de53c01ce5bf88b92e5ee9f19187ea9e825a)), closes [#22](https://github.com/theburrowhub/heimdallm/issues/22)
* repos agrupados por org + persistencia de repos no monitored ([1e411ff](https://github.com/theburrowhub/heimdallm/commit/1e411ff7e5d88e23d00ad0ac338a2cf55e5599b1))
* selector de ordenación en Reviews — Priority / Newest ([e45a2db](https://github.com/theburrowhub/heimdallm/commit/e45a2dbc91dfdb189fcf9a94cdb31914517472b4))
* soporte Linux completo — credenciales, plataforma Flutter, .deb/.rpm/.AppImage ([11e63e9](https://github.com/theburrowhub/heimdallm/commit/11e63e9b477ac2b585839493c5f73b4f72e759f2))
* tab Agents, directorio local por repo y config por agente CLI ([1fe0c67](https://github.com/theburrowhub/heimdallm/commit/1fe0c67cd20de22a21e2a47e64e77a32cb579f14))
* unify heimdallr + heimdallr-docker, rename to heimdallm ([#21](https://github.com/theburrowhub/heimdallm/issues/21)) ([e4d3f9d](https://github.com/theburrowhub/heimdallm/commit/e4d3f9d356748373b35838d677459db55db83cd2))


### Bug Fixes

* añadir ValidateExtraFlags a executor (reemplaza PR [#15](https://github.com/theburrowhub/heimdallm/issues/15) con conflicto) ([6d216f0](https://github.com/theburrowhub/heimdallm/commit/6d216f09ec381afbae4968bf1c65af7a373e64e0))
* applicationShouldTerminateAfterLastWindowClosed = false — tray app no sale al cerrar ventana ([7cf48cd](https://github.com/theburrowhub/heimdallm/commit/7cf48cd8cd48e43fd408b9b1af0bdd521275de4e))
* auto-review no disparaba con muchos repos — query GitHub demasiado larga ([5ef747b](https://github.com/theburrowhub/heimdallm/commit/5ef747bfdf8da874273bfdab19806fda9a2e5fd8))
* botón Review/Re-review, feedback de errores y retención persistente ([8791918](https://github.com/theburrowhub/heimdallm/commit/8791918b3e15bbcab6d938e18e7a2298623e8bd8))
* capturar stdout en errores del executor — claude --bare escribe a stdout ([db8de35](https://github.com/theburrowhub/heimdallm/commit/db8de351efc1ec045f5026dea85ff0616b9c036e))
* claude falla con exit 1 — ejecutar via login shell para heredar ANTHROPIC_API_KEY ([6c8d34e](https://github.com/theburrowhub/heimdallm/commit/6c8d34ed596efab910d192b2521b7f47cb493a93))
* config perdida entre compilaciones — dev-stop mata UI + skip single-instance en debug ([5ce0dee](https://github.com/theburrowhub/heimdallm/commit/5ce0dee25a3119c10f59feaa8b3dd094edec2c4c))
* daemon en ProcessStartMode.detached — sobrevive al cierre de Flutter ([e9e3d82](https://github.com/theburrowhub/heimdallm/commit/e9e3d825e807e778fdf657c5f0d2fb340f8481ed))
* excluir PRs sin repo del dashboard ([dfcc280](https://github.com/theburrowhub/heimdallm/commit/dfcc280ad775f3059bef41a94bc5ce1df9f775a7))
* executor busca CLI en login shell — /opt/homebrew/bin invisible desde GUI ([a811fe3](https://github.com/theburrowhub/heimdallm/commit/a811fe31da00fcdbe078bc811224a14dfc0a3ff7))
* layout tile PR, orden severidades y spinner de revisión en curso ([fc43e9e](https://github.com/theburrowhub/heimdallm/commit/fc43e9ec8b48ba7e49be909eab1ef44461bae7b8))
* Linux taskbar icon not showing on GNOME ([#10](https://github.com/theburrowhub/heimdallm/issues/10)) ([#11](https://github.com/theburrowhub/heimdallm/issues/11)) ([d2a1865](https://github.com/theburrowhub/heimdallm/commit/d2a1865324e5d8f6f8e8ee3f1498647a13a1fbf3))
* **logs:** leer stderr log + header auth correcto en SseClient ([8958f33](https://github.com/theburrowhub/heimdallm/commit/8958f339348659459a315b6f014b542f635723f9))
* no pasar stdin por el login shell — consumía el prompt enviado a claude ([d0347c7](https://github.com/theburrowhub/heimdallm/commit/d0347c73d54e9c1419d68d61060106e0133b368c))
* normalizar strings vacíos a null en repo_overrides del config ([4cd53de](https://github.com/theburrowhub/heimdallm/commit/4cd53de2aeb02c3a0b3c618060dfb93561ab109d))
* platform-agnostic daemon log path in /logs/stream ([f58578b](https://github.com/theburrowhub/heimdallm/commit/f58578b98b47d7b21228dacd786fba88484c4dc3))
* PRs con repo vacío — botón deshabilitado, aviso y SSE error propagado ([3987f2e](https://github.com/theburrowhub/heimdallm/commit/3987f2ee0feed5972014bd5521c45564161d14b5))
* PRs ordenadas por fecha desc dentro de cada nivel de severidad ([9738112](https://github.com/theburrowhub/heimdallm/commit/9738112a266397c91361e120d027e43dcac24ec2))
* re-review loop — gracia de 30s para el updated_at que GitHub cambia al postear review ([9e8006c](https://github.com/theburrowhub/heimdallm/commit/9e8006ce2883ae192457a742ef8f53424a394742))
* renombrar rutas auto-pr → heimdallr en logs y LaunchAgent ([4c13332](https://github.com/theburrowhub/heimdallm/commit/4c13332377552bfbe8e48e6c84fb833306db7ef2))
* retention no se guardaba + SnackBar permanente en dismiss ([2f009ad](https://github.com/theburrowhub/heimdallm/commit/2f009ad4d36eeb568a52b9a50dd5eeead50540bb))
* reviews en goroutine — poll loop no bloquea durante análisis largos ([81b937d](https://github.com/theburrowhub/heimdallm/commit/81b937d2cbefcb1b53a0555d1e3a002733eebd55))
* **security:** abort startup if API token cannot be created ([f1cd314](https://github.com/theburrowhub/heimdallm/commit/f1cd314e63ac597b50fb409c0c9605c7162a8054))
* **security:** allowlist CLI names + positional arg in resolveCLIPath (issue [#2](https://github.com/theburrowhub/heimdallm/issues/2)) ([#8](https://github.com/theburrowhub/heimdallm/issues/8)) ([ac1d5d4](https://github.com/theburrowhub/heimdallm/commit/ac1d5d40871b665835a4dcc21c71505730b07235))
* **security:** authenticate mutating API endpoints with per-daemon token (issue [#3](https://github.com/theburrowhub/heimdallm/issues/3)) ([#9](https://github.com/theburrowhub/heimdallm/issues/9)) ([7a73e03](https://github.com/theburrowhub/heimdallm/commit/7a73e031eca1ce6b6b4894cf17aaa23fb20f1a0e))
* **security:** block additional credential directories from AI workdir ([c9b54a5](https://github.com/theburrowhub/heimdallm/commit/c9b54a5ef17827b0feed8e52936bf11225578293))
* **security:** catch --flag=value bypass in ValidateExtraFlags, block --permission-mode ([#18](https://github.com/theburrowhub/heimdallm/issues/18)) ([fbc59f5](https://github.com/theburrowhub/heimdallm/commit/fbc59f5cf5bcbabfd12e9b9b86a218eb722c46ea))
* **security:** corregir 3 vulnerabilidades detectadas en auditoría ([#20](https://github.com/theburrowhub/heimdallm/issues/20)) ([94ce891](https://github.com/theburrowhub/heimdallm/commit/94ce891d936a4ca9d5e7ad749a15cdf5f97a75ca))
* **security:** corregir vulnerabilidades backend daemon (C-1, C-2, A-1, A-2, A-3, M-1, M-2, M-4, M-5, B-1) ([c8a15ab](https://github.com/theburrowhub/heimdallm/commit/c8a15ab8478e45e61f66283fa66bcc1935c5ccb5))
* **security:** corregir vulnerabilidades Flutter frontend (C-3, C-4, A-7, M-9, B-3) ([6d6d619](https://github.com/theburrowhub/heimdallm/commit/6d6d6191f8b6b90be46139bfec835c4748b4f63f))
* **security:** corregir vulnerabilidades infra (A-4, A-5, A-6, M-3, M-6, M-7, M-8) ([e079e53](https://github.com/theburrowhub/heimdallm/commit/e079e534a8ad57ceadb5103ec409c899ce1d8e0f))
* **security:** escape user strings in TOML config generation (issue [#6](https://github.com/theburrowhub/heimdallm/issues/6)) ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([7acb643](https://github.com/theburrowhub/heimdallm/commit/7acb64377522ad81d48ba3079a87424437074d5b))
* **security:** limit concurrent review triggers with counting semaphore ([3befdfe](https://github.com/theburrowhub/heimdallm/commit/3befdfe9d5f755640ccbbc5d12ea34c36daedefb))
* **security:** protect cachedLogin with mutex to eliminate data race ([d47adbc](https://github.com/theburrowhub/heimdallm/commit/d47adbc6154b69f2e72d100db01f489d3e2f353f))
* **security:** remove CORS wildcard from SSE endpoint (issue [#4](https://github.com/theburrowhub/heimdallm/issues/4)) ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([65ce4b1](https://github.com/theburrowhub/heimdallm/commit/65ce4b1b4fb05815dfa352481733ae9e5ecc8040))
* **security:** require auth on GET /config and GET /agents; allowlist PUT /config keys ([#19](https://github.com/theburrowhub/heimdallm/issues/19)) ([7d72a86](https://github.com/theburrowhub/heimdallm/commit/7d72a8613b1a61acdcca5b43f3352527992bb738))
* **security:** require auth token on /me, /prs, /stats endpoints ([2eb611a](https://github.com/theburrowhub/heimdallm/commit/2eb611a40aed083337f58d0f60a394debb63c253))
* **security:** resolve symlinks in ValidateWorkDir before applying denylist ([#17](https://github.com/theburrowhub/heimdallm/issues/17)) ([a33e400](https://github.com/theburrowhub/heimdallm/commit/a33e4006deea72aa0a3afca4803ba02e82c4fb04))
* **security:** use json.Marshal instead of fmt.Sprintf for SSE event JSON ([3657923](https://github.com/theburrowhub/heimdallm/commit/3657923109c6b2c0146649eeb41fb7043ec54d36))
* **security:** validate config values in PUT /config ([406a4b0](https://github.com/theburrowhub/heimdallm/commit/406a4b04e7203441ce6c71676df4f7ca16e89775))
* **security:** validate WorkDir before setting as AI CLI working directory ([#13](https://github.com/theburrowhub/heimdallm/issues/13)) ([750abd8](https://github.com/theburrowhub/heimdallm/commit/750abd8bd9a266db7a122cea2c562e31175e9e97))
* setPreventClose desde postFrameCallback — garantiza que el window está listo ([b383daf](https://github.com/theburrowhub/heimdallm/commit/b383dafacf03011cf076057026346efdfccafb9d))
* single instance en todos los modos — check activo en debug + dev-stop más agresivo ([676ab7a](https://github.com/theburrowhub/heimdallm/commit/676ab7a0223889c54089ed0720d1b4865b4380dc))
* single instance via PID file — funciona en debug y producción ([c22eb21](https://github.com/theburrowhub/heimdallm/commit/c22eb21d7213cb4ec64799b5b573813efea7b708))
* single instance vía SIGUSR1 — la app lo gestiona sin depender del OS ni del Makefile ([4f72082](https://github.com/theburrowhub/heimdallm/commit/4f720822420c22c0268bf91886809e9a78c8ef3d))
* SnackBar dismiss — showCloseIcon + duration explícito en todos los snackbars ([29d9501](https://github.com/theburrowhub/heimdallm/commit/29d9501bd7be01b69d36627bd5d0060636d3b408))
* SSE reconnect + sort persistente en Reviews ([40e13a5](https://github.com/theburrowhub/heimdallm/commit/40e13a599ac45d90749db449b1a6810b5b2860b7))
* **sse:** enviar token de auth en SseClient — corrige 401 en /events y /logs/stream ([d6227be](https://github.com/theburrowhub/heimdallm/commit/d6227be73b61fbc885fd49b33719d2fc311ee11e))
* sudo gem install fpm — permisos en Ubuntu CI ([8c2e757](https://github.com/theburrowhub/heimdallm/commit/8c2e757c3059f3cc5471decd0d36166822cdcd3a))
* test config_test actualizado (claude movido a Agents tab) + rpm en lugar de rpm-build en CI ([9e616f6](https://github.com/theburrowhub/heimdallm/commit/9e616f6b7187c409c6d2b7ed080b2d195f218ce5))
* tray mostraba mis PRs cuando me aún no cargó — prsProvider depende de meProvider ([496d3e3](https://github.com/theburrowhub/heimdallm/commit/496d3e3fdef9f710c31f19a31dcd9b611e11a04d))
* validar cli_flags de perfiles de prompt contra denylist antes de ejecutar ([faa8862](https://github.com/theburrowhub/heimdallm/commit/faa8862fa6774e3b8ff5804bb433fd11094a05a1))


### Documentation

* actualizar README, LLM guide y GitHub Pages para Linux y modos de revisión ([feab4b5](https://github.com/theburrowhub/heimdallm/commit/feab4b587cfa6bcd476c8b2247b2a225373bb1f2))
* Heimdallm v2 design spec — issue tracking, rename, web UI ([43b4cb6](https://github.com/theburrowhub/heimdallm/commit/43b4cb6905b01f3cb778812e0f065c30a520714f))
* plan PR comments context injection ([ef214d1](https://github.com/theburrowhub/heimdallm/commit/ef214d1d0ac57449103f84308887273ae73b77c4))
* spec PR comments context injection ([86a61b0](https://github.com/theburrowhub/heimdallm/commit/86a61b06c39eb6bf95a63fecc566dbf054604f4e))

## [0.1.3](https://github.com/theburrowhub/heimdallm/compare/v0.1.2...v0.1.3) (2026-04-12)


### Features

* add local test infrastructure with 3-level smoke/github/e2e tests ([e791243](https://github.com/theburrowhub/heimdallm/commit/e7912431c7aed43ca9d81fa01392962129e5b228))


### Documentation

* add E2E test guide with step-by-step verification plan ([#14](https://github.com/theburrowhub/heimdallm/issues/14)) ([558c76a](https://github.com/theburrowhub/heimdallm/commit/558c76a626f7c09a0a43cbabfa4ee51277920f0c)), closes [#7](https://github.com/theburrowhub/heimdallm/issues/7)
* add MIT LICENSE file ([#12](https://github.com/theburrowhub/heimdallm/issues/12)) ([ba938e8](https://github.com/theburrowhub/heimdallm/commit/ba938e88fb2408aec65e98742283e3f8bdd52972)), closes [#5](https://github.com/theburrowhub/heimdallm/issues/5)
* document Gemini CLI authentication options for Docker ([#15](https://github.com/theburrowhub/heimdallm/issues/15)) ([b757d5a](https://github.com/theburrowhub/heimdallm/commit/b757d5af4d963a3b3968a8bbad8b7cd662a657e3)), closes [#8](https://github.com/theburrowhub/heimdallm/issues/8)

## [0.1.2](https://github.com/theburrowhub/heimdallm/compare/v0.1.1...v0.1.2) (2026-04-11)


### Bug Fixes

* chain docker build in release workflow to bypass GITHUB_TOKEN limitation ([967b75d](https://github.com/theburrowhub/heimdallm/commit/967b75dda3afad5d2521a9548f084a1191aaddce))

## [0.1.1](https://github.com/theburrowhub/heimdallm/compare/v0.1.0...v0.1.1) (2026-04-11)


### Bug Fixes

* trigger docker build on release event instead of tag push ([0ca7f5f](https://github.com/theburrowhub/heimdallm/commit/0ca7f5f3ef5490b3ef91257ea87fbae3ea6ce88c))

## 0.1.0 (2026-04-11)


### Features

* initial release of heimdallm ([bb91e08](https://github.com/theburrowhub/heimdallm/commit/bb91e0808f244d369f0ba22e3bfa8dc68aec3c18))


### Bug Fixes

* remove $schema from release-please manifest ([9065608](https://github.com/theburrowhub/heimdallm/commit/90656085b85159e4072c2fe1f08d52655613d73c))
