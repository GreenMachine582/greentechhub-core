# Changelog

All notable changes to `greentechhub-core`. Versions follow semver (pre-1.0: a breaking change bumps the minor
version). From v0.6.0 on, entries are written by [release-please](https://github.com/googleapis/release-please)
from conventional commits; the same notes are published as
[GitHub Releases](https://github.com/GreenMachine582/greentechhub-core/releases).

## [0.18.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.17.0...v0.18.0) (2026-11-30)


### Features

* resolve local GTH checkouts in a fixed order ([6473cc5](https://github.com/GreenMachine582/greentechhub-core/commit/6473cc5ed889db12aaa5aeb3c58a3a504166ff62))

## [0.17.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.16.0...v0.17.0) (2026-11-05)


### Features

* **background:** job runner with progress, pause and cancel ([#90](https://github.com/GreenMachine582/greentechhub-core/issues/90)) ([d9b8bdb](https://github.com/GreenMachine582/greentechhub-core/commit/d9b8bdb1f6057cae6c04c87fe937f5454b02c011))
* **email:** progress callback for ImapReader.fetch ([#88](https://github.com/GreenMachine582/greentechhub-core/issues/88)) ([9fff465](https://github.com/GreenMachine582/greentechhub-core/commit/9fff4652c852c30a2b0520ece207d14c1762d1c1))
* **files:** safe folder listing ([#91](https://github.com/GreenMachine582/greentechhub-core/issues/91)) ([ee412fc](https://github.com/GreenMachine582/greentechhub-core/commit/ee412fcc1a7fcf665fb538e8b3311c0776f3b060))

## [0.16.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.15.0...v0.16.0) (2026-10-20)


### Features

* **exports:** CSV text ([#82](https://github.com/GreenMachine582/greentechhub-core/issues/82)) ([554ce24](https://github.com/GreenMachine582/greentechhub-core/commit/554ce248714c121d63c475854dcdffeddb7afadd))
* **identity:** display_name, email_verified, provider ([#83](https://github.com/GreenMachine582/greentechhub-core/issues/83)) ([ea33d55](https://github.com/GreenMachine582/greentechhub-core/commit/ea33d5524722d45c47bb60712da110ad42451c47))
* **permissions:** ROLE_BOOTSTRAP by username ([#85](https://github.com/GreenMachine582/greentechhub-core/issues/85)) ([bec328d](https://github.com/GreenMachine582/greentechhub-core/commit/bec328dbfd1e27e87d1fa7c4223c763b03d8e933))
* **users:** user accounts and identity links ([#84](https://github.com/GreenMachine582/greentechhub-core/issues/84)) ([e6a7200](https://github.com/GreenMachine582/greentechhub-core/commit/e6a7200faff3e567f112b80820a6121c05dd3df8))

## [0.15.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.14.0...v0.15.0) (2026-10-15)


### Features

* **background:** held_lock ([#77](https://github.com/GreenMachine582/greentechhub-core/issues/77)) ([d39c5c2](https://github.com/GreenMachine582/greentechhub-core/commit/d39c5c24427fb537ef7d304713a1becfbfb98f60))
* **config:** retired settings ([#78](https://github.com/GreenMachine582/greentechhub-core/issues/78)) ([678d9aa](https://github.com/GreenMachine582/greentechhub-core/commit/678d9aa2de0b88d12c80a01fefdc373e14ad9bef))
* **security:** API token store ([#76](https://github.com/GreenMachine582/greentechhub-core/issues/76)) ([546c1a4](https://github.com/GreenMachine582/greentechhub-core/commit/546c1a42e81ced3a5316f679bb623d7c4b294f9c))


### Bug Fixes

* **testing:** a store's writes survive a route's rollback ([#79](https://github.com/GreenMachine582/greentechhub-core/issues/79)) ([3b986c7](https://github.com/GreenMachine582/greentechhub-core/commit/3b986c746c1503d41f5b2770a9b2d1f6e0c5f471))

## [0.14.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.13.0...v0.14.0) (2026-10-09)


### Features

* **testing:** savepoint database fixtures ([#70](https://github.com/GreenMachine582/greentechhub-core/issues/70)) ([ec3b481](https://github.com/GreenMachine582/greentechhub-core/commit/ec3b481664baa54bc3c9f0ab14f0d92c3b15953e))


### Bug Fixes

* **email:** ImapReader.fetch skips a message deleted since the search ([#69](https://github.com/GreenMachine582/greentechhub-core/issues/69)) ([6739e3b](https://github.com/GreenMachine582/greentechhub-core/commit/6739e3b32717839146336270a1d68f548060078c))

## [0.13.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.12.0...v0.13.0) (2026-10-07)


### Features

* **background:** held lock context manager ([#65](https://github.com/GreenMachine582/greentechhub-core/issues/65)) ([43533b4](https://github.com/GreenMachine582/greentechhub-core/commit/43533b48cdb2d1c81190e6359ccfdbd0bc61101a))
* **config:** adapter settings readers ([#61](https://github.com/GreenMachine582/greentechhub-core/issues/61)) ([c9a1005](https://github.com/GreenMachine582/greentechhub-core/commit/c9a100597677821e8889cacca57065985626ae02))
* **config:** service basics on GTHBaseSettings ([#63](https://github.com/GreenMachine582/greentechhub-core/issues/63)) ([e689eab](https://github.com/GreenMachine582/greentechhub-core/commit/e689eabea34b7041e05f1ca800994f211824fbab))
* **email:** reading mail over IMAP ([#66](https://github.com/GreenMachine582/greentechhub-core/issues/66)) ([7e15d61](https://github.com/GreenMachine582/greentechhub-core/commit/7e15d6143ce3159d893f4c5428955c205f4525f4))
* **security:** shared form checks ([#62](https://github.com/GreenMachine582/greentechhub-core/issues/62)) ([96ee9e1](https://github.com/GreenMachine582/greentechhub-core/commit/96ee9e1dc83cbae9ac2928c9539a6c93bb0f619b))
* **sqlalchemy:** Database session plumbing ([#64](https://github.com/GreenMachine582/greentechhub-core/issues/64)) ([13ba1dc](https://github.com/GreenMachine582/greentechhub-core/commit/13ba1dc1a8fddbc928a23efae5f8622a1302c9cb))

## [0.12.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.11.0...v0.12.0) (2026-10-06)


### Features

* **config:** the adapter settings on GTHBaseSettings ([#55](https://github.com/GreenMachine582/greentechhub-core/issues/55)) ([bf5459f](https://github.com/GreenMachine582/greentechhub-core/commit/bf5459f1d644cbc15889b7259199f56ac9bdcb86))
* **security:** throttle keys and Retry-After helpers ([#56](https://github.com/GreenMachine582/greentechhub-core/issues/56)) ([3ef616c](https://github.com/GreenMachine582/greentechhub-core/commit/3ef616c9d887d6681b5078e697a244840af3eb27))

## [0.11.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.10.0...v0.11.0) (2026-10-05)


### Features

* **email:** messages, senders and SMTP settings ([#49](https://github.com/GreenMachine582/greentechhub-core/issues/49)) ([c6f9e9b](https://github.com/GreenMachine582/greentechhub-core/commit/c6f9e9b0761226b83acb5bf90030f14398af3b4c))
* **query:** filter validation by field type ([#52](https://github.com/GreenMachine582/greentechhub-core/issues/52)) ([3d8f6f6](https://github.com/GreenMachine582/greentechhub-core/commit/3d8f6f6d0292f43d99d3168c2ac91a85ed57de03))
* **settings:** a settings cipher from config ([#51](https://github.com/GreenMachine582/greentechhub-core/issues/51)) ([01c05ae](https://github.com/GreenMachine582/greentechhub-core/commit/01c05aee392be9b416bc77207e4c163c4566b4e2))

## [0.10.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.9.0...v0.10.0) (2026-10-04)


### Features

* **audit:** an activity log ([#44](https://github.com/GreenMachine582/greentechhub-core/issues/44)) ([7102b64](https://github.com/GreenMachine582/greentechhub-core/commit/7102b64cf1372036c936dd709253a5126968348a))
* **notifications:** a notification model and store ([#41](https://github.com/GreenMachine582/greentechhub-core/issues/41)) ([9231706](https://github.com/GreenMachine582/greentechhub-core/commit/92317061d702bc83861cb7da8bec48754124f624))
* **notifications:** delivery preferences ([#42](https://github.com/GreenMachine582/greentechhub-core/issues/42)) ([f2ee996](https://github.com/GreenMachine582/greentechhub-core/commit/f2ee996d703649bdab4db7c0ea33c650eabccead))
* **security:** login throttling ([#39](https://github.com/GreenMachine582/greentechhub-core/issues/39)) ([4431fb9](https://github.com/GreenMachine582/greentechhub-core/commit/4431fb9804b1cc4bf24e3be2eeb6fa3cd98aff5a))
* **security:** single-use tokens ([#43](https://github.com/GreenMachine582/greentechhub-core/issues/43)) ([563bc09](https://github.com/GreenMachine582/greentechhub-core/commit/563bc092a27d1aaf66cc44ffafb232ec1bb69575))
* **settings:** a self-signup setting ([#40](https://github.com/GreenMachine582/greentechhub-core/issues/40)) ([2133a63](https://github.com/GreenMachine582/greentechhub-core/commit/2133a63b5f87586411c6528fa4c996e4735806dd))


### Bug Fixes

* **sqlalchemy:** paginate without SQLModel's execute warning ([#37](https://github.com/GreenMachine582/greentechhub-core/issues/37)) ([799da8e](https://github.com/GreenMachine582/greentechhub-core/commit/799da8e6df139e4a8c12d3d8ba599b5e7406ca3d))

## [0.9.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.8.0...v0.9.0) (2026-10-03)


### Features

* **dates:** fiscal years ([#34](https://github.com/GreenMachine582/greentechhub-core/issues/34)) ([b521eff](https://github.com/GreenMachine582/greentechhub-core/commit/b521effb93b9d2904af0a4cfe8e74cb5ab5af941))
* **errors:** an explicit HTTP status, and BadRequestError ([#28](https://github.com/GreenMachine582/greentechhub-core/issues/28)) ([8b5af7f](https://github.com/GreenMachine582/greentechhub-core/commit/8b5af7f5030ae757ff615944468eda6084820a90))
* **query:** filter groups and a SQLAlchemy where ([#32](https://github.com/GreenMachine582/greentechhub-core/issues/32)) ([ea35655](https://github.com/GreenMachine582/greentechhub-core/commit/ea35655e73f3ecc499f0128eb6c9ad31057c49f4))
* **settings:** site banner setting definitions ([#29](https://github.com/GreenMachine582/greentechhub-core/issues/29)) ([e49ec4d](https://github.com/GreenMachine582/greentechhub-core/commit/e49ec4d351210b14199aae973e9a98f72ca39ccf))
* **sqlalchemy:** page() from a PageRequest ([#33](https://github.com/GreenMachine582/greentechhub-core/issues/33)) ([74cca9d](https://github.com/GreenMachine582/greentechhub-core/commit/74cca9d4bc9ea2343483536050423fdba94c9ef8))
* **sqlalchemy:** paging and sorting helpers ([#30](https://github.com/GreenMachine582/greentechhub-core/issues/30)) ([134d161](https://github.com/GreenMachine582/greentechhub-core/commit/134d161c590b33203f35741314ff1157787123aa))

## [0.8.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.7.0...v0.8.0) (2026-10-02)


### Features

* **settings:** landing_page_setting factory ([#23](https://github.com/GreenMachine582/greentechhub-core/issues/23)) ([cb626e4](https://github.com/GreenMachine582/greentechhub-core/commit/cb626e47881ad488af0760cd4d0807fd08747203))
* **settings:** secret settings ([#22](https://github.com/GreenMachine582/greentechhub-core/issues/22)) ([5d4bc60](https://github.com/GreenMachine582/greentechhub-core/commit/5d4bc60928219be965347c8d0802ac2c83c55289))

## [0.7.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.6.0...v0.7.0) (2026-10-01)


### Features

* **permissions:** resolve granted permissions from groups and grants ([#8](https://github.com/GreenMachine582/greentechhub-core/issues/8)) ([88d2dff](https://github.com/GreenMachine582/greentechhub-core/commit/88d2dffb7fd96bf174e071e6e98845b07d3f398e))
* **settings:** density, motion, sidebar, number and time format built-ins ([#13](https://github.com/GreenMachine582/greentechhub-core/issues/13)) ([c627600](https://github.com/GreenMachine582/greentechhub-core/commit/c627600de9903eabae4c58a26fa5c4e23cb8d9f4))
* **settings:** setting definitions, registry and resolution ([#9](https://github.com/GreenMachine582/greentechhub-core/issues/9)) ([6527cd3](https://github.com/GreenMachine582/greentechhub-core/commit/6527cd3da0a4cffb77c46864e5aac5e1313fa345))
* **settings:** SettingsStore protocol, in-memory/JSON stores and Settings service ([#10](https://github.com/GreenMachine582/greentechhub-core/issues/10)) ([5bd6a9f](https://github.com/GreenMachine582/greentechhub-core/commit/5bd6a9f16dc53f37da0047f22980f43a2cd7b71c))
* **sqlalchemy:** SQLAlchemy settings and grant stores ([#11](https://github.com/GreenMachine582/greentechhub-core/issues/11)) ([5dbe967](https://github.com/GreenMachine582/greentechhub-core/commit/5dbe96774202d7f4b5b687e47c2f9355bdcd20df))

## [0.6.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.5.0...v0.6.0) (2026-09-13)

### Features

* **events:** `publish_sync` for synchronous publishers.
* **health:** `check_database` / `check_external`; `observability.resource`; service/version in logs.
* **background:** `Lock` / `FileLock` (scheduler/tasks deferred).

## [0.5.0](https://github.com/GreenMachine582/greentechhub-core/compare/v0.4.1...v0.5.0) (2026-09-11)

### Features

* **identity:** `AuthentikIdentityProvider` (forward-auth header path).

## [0.4.1](https://github.com/GreenMachine582/greentechhub-core/compare/v0.4.0...v0.4.1) (2026-09-11)

### Features

* **contracts:** `greentechhub_core.contracts`.

### Documentation

* Package-layout entries not yet built are marked planned, not shipped.

## [0.4.0](https://github.com/GreenMachine582/greentechhub-core/releases/tag/v0.4.0) (2026-09-11)

### Features

* `config.GTHBaseSettings`, JSON `logging`, `health` checks, `proxy.resolve_forwarded`, `version.get_version_info`.
* `query` types + envelope (pagination/filtering contract), `types.common` / `types.errors`.
* `security` (passwords, tokens, redact), `identity` (`Identity`, `RawAuthContext`, development provider),
  `permissions` (`Permission`, `Role`, `has_permission`).
* `events.publish` / `subscribe`, `feature_flags` providers.
