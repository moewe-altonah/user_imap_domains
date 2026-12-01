# Changelog

All notable changes to this project will be documented in this file. See
[commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [0.0.4](https://github.com/moewe-altonah/user_imap_domains/compare/v0.0.3...v0.0.4) (2026-12-01)

## [0.0.3](https://github.com/moewe-altonah/user_imap_domains/compare/v0.0.2...v0.0.3) (2026-12-01)


### Bug Fixes

- add krankerl.toml + composer.json
  ([d50deb7](https://github.com/moewe-altonah/user_imap_domains/commit/d50deb78e087b7cd9a3ddc4d52a803d4e7a8e8b6))

## 0.0.2 (2026-12-01)


### Features

- add pre-commit hooks
  ([f94581d](https://github.com/moewe-altonah/user_imap_domains/commit/f94581d1a09fc258d2d5e9cf1fc5bfa8bd001698))
- downgrade version to 0.0.1
  ([aae12d2](https://github.com/moewe-altonah/user_imap_domains/commit/aae12d233bee4abbb0b2b1eed48068ba99ae0c4a))
- first version
  ([2a711ba](https://github.com/moewe-altonah/user_imap_domains/commit/2a711bac86bcf301353cc63ed2396c8ea073e669))


### Bug Fixes

- ignore all javascript files
  ([25776dd](https://github.com/moewe-altonah/user_imap_domains/commit/25776dd5751e14414e657ebd8258f47e67abd869))
- remove Typscript dependency
  ([599939d](https://github.com/moewe-altonah/user_imap_domains/commit/599939d6d4d08bf40fb28ae21db9eb0fec0f9a80))

## 0.0.1

First release.

- User backend that authenticates users against the IMAP server of their email domain; no other app needed
- Domain mappings with IMAP server, encryption, login prefix, login domain, groups, quota and optional user IDs without
  domain
- Users are created on their first login with display name, email address (the IMAP login), groups and quota
- Existing users keep their account and user ID when the settings of their domain change
- Logins whose user ID belongs to another account or backend are refused
- Admin settings page with login preview, validation and setup checks
- Import of users from `user_external` (`occ user_imap_domains:migrate-backend`), keeping their user IDs
- Configuration via `occ config:app:set` for automated deployments
