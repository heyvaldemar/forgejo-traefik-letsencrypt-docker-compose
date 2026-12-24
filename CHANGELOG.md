# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.2.20] - 2026-12-24

### Changed

- **`codeberg.org/forgejo/forgejo:17.0.4` moved to `codeberg.org/forgejo/forgejo:17.0.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.19] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.18] - 2026-12-18

### Changed

- **`codeberg.org/forgejo/forgejo:17.0.3` moved to `codeberg.org/forgejo/forgejo:17.0.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.17] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.16] - 2026-12-11

### Changed

- **`codeberg.org/forgejo/forgejo:17.0.2` moved to `codeberg.org/forgejo/forgejo:17.0.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.15] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.14] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.2.13] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.12] - 2026-11-19

### Changed

- **`codeberg.org/forgejo/forgejo:17.0.1` moved to `codeberg.org/forgejo/forgejo:17.0.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.2.11] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.10] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.2.9] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.8] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.7] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.6] - 2026-10-27

### Changed

- **`codeberg.org/forgejo/forgejo:17.0.0` moved to `codeberg.org/forgejo/forgejo:17.0.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.5] - 2026-10-23

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.4] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.3] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:822614ea121e…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.2] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:822614ea121e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.2.1] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- The README still called 16.0 the latest stable Forgejo, and the example in `.env.example` still named 16.0.6, after 1.2.0 moved the pin to 17.0.0. The fleet's conformance check refused the template for it from 2026-10-18.

## [1.2.0] - 2026-10-18

### Changed

- **`codeberg.org/forgejo/forgejo:16.0.6` moved to `codeberg.org/forgejo/forgejo:17.0.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Upgrading

Forgejo 17 is a major release. Its [upgrade guide](https://forgejo.org/docs/v17.0/admin/upgrade/) lists no required manual action; the one version-specific step is optional, deleting the migrated pull-request patch files Forgejo no longer uses. Take a backup before upgrading, as for any major release.

Before it landed, the deploy job booted the stack on 17.0.0 and pushed a real commit through Traefik, and the clean-machine drill restored 1.1.5's backups onto it and read its marker back.

## [1.1.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.4] - 2026-10-12

### Security

- **Forgejo 16.0.5 → 16.0.6, a security release** ([release notes](https://codeberg.org/forgejo/forgejo/src/branch/forgejo/release-notes-published/16.0.6.md)). The one that matters most here: a fork's pull request could trigger Forgejo Actions workflows that listen to `pull_request_review` or `pull_request_review_comment` without the approval step, and with the repository's secrets. Also fixed: label metadata from another repository readable through the label API, and label deletion across an organization and a repository that share an id. The deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.1.3] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.1.1] - 2026-09-28

### Security

- **The HTTPS entry point's read timeout is no longer zero.** `FORGEJO_GIT_TIMEOUT` and
  the fleet-wide `TRAEFIK_READ_TIMEOUT` defaulted to `0s`, which tells
  Traefik to wait for a request body for ever. A request that carries a
  `Content-Length` and sends no body then holds its connection until the
  connections run out, the shape of CVE-2024-28869, which Traefik closed in
  2.11.2 by giving that timeout a default. The comment justified the zero
  with the length of the responses this stack serves; a long response is
  the write timeout's business, and that stays `0s`. The default is now
  `3600s`. A large git push is one long request, so this allows an hour for it.

## [1.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `FORGEJO_GIT_TIMEOUT`, `FORGEJO_IDLE_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [1.0.4] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.0.3] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.2] - 2026-09-19

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:365499d9dccb…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.1] - 2026-09-18

### Changed

- **`codeberg.org/forgejo/forgejo:16.0.4` moved to `codeberg.org/forgejo/forgejo:16.0.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:365499d9dccb…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.0] - 2026-09-10

First release. A production deployment of Forgejo behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Forgejo 16.0 behind Traefik with Let's Encrypt TLS.** Three images pinned
  by `tag@sha256:<digest>` in the compose `x-images` block: the server,
  Traefik, and a plain alpine for the backups sidecar.
- **No web installer, and no default password.** Forgejo ships an installer and
  most compose files leave it on, which means whoever reaches a new hostname
  first configures the instance and becomes its administrator. On a public IP
  that is minutes, not days: scanners watch certificate transparency logs.
  `INSTALL_LOCK` is set, the admin is created from the CLI, and CI asserts that
  `/install` stays closed. Registration is disabled and nothing is visible
  without signing in, so this starts private and opens by decision.
- **A `git push` that is not cut off by the proxy.** Traefik gives an entry
  point 60 seconds to read an entire request body by default, and a first push
  of a large repository over a domestic uplink goes past that; packing one
  server-side can likewise take minutes before the first byte of the response.
  Both timeouts are lifted here, and the idle timeout is raised to ten minutes.
  Deliberately absent: a Buffering middleware. Traefik streams bodies unless
  you attach one, so attaching it with zero limits would turn buffering on with
  no size ceiling — the opposite of the intent. Measured on this stack against
  a response that takes four seconds to produce: 0.03s to the first byte
  without it, 4.15s with it.
- **A `git push` proven in CI, not asserted.** The deploy job creates an admin
  from the CLI, creates a repository through the API, pushes a commit carrying
  a 5 MB blob over HTTPS through Traefik, requires the API to report that exact
  commit on `main`, and then clones it back and checks that the commit and the
  whole blob came with it.
- **SQLite, deliberately**, against the fleet's own PostgreSQL pattern. It is
  officially supported and it is what upstream tests; choosing it removes a
  container, a second image pin, and a database version that would have to stay
  in lockstep with whatever takes the dumps. The cost is stated rather than
  hidden: SQLite is one writer at a time, and the README says where the line
  is and how to cross it.
- **Git over SSH as an opt-in override file.** The base stack serves git over
  HTTPS, which needs no second published port and survives a proxy that
  terminates TLS. `git-over-ssh.override.yml` turns the built-in server on for
  people who want public keys, published on 2222 rather than 22 — port 22
  belongs to the host's own sshd — and spells out the difference between
  `SSH_LISTEN_PORT` and `SSH_PORT`, which is the setting people get wrong.
- **A backup loop that reads its own archive back before naming it a backup.**
  Each cycle writes `.partial`, verifies it with `tar -tzf`, and only then
  renames. BusyBox tar returns exit code 1 both for "a file changed while I
  read it" and for "I could not write the output at all", so the exit code
  alone would rename an empty file into place and log it as OK.
- **A restore script that stops the server first**, because SQLite is written
  on every push and every page view.
- **Deployment Verification workflow.** shellcheck and actionlint, Trivy scans
  of all three images, a daily freshness check against Codeberg, and the deploy
  job described above followed by eight backup and restore scenarios.
- **`update.sh`**, container hardening on every service, resource limits and
  reservations on all three, and a sixty-second `stop_grace_period`: SQLite
  tolerates a hard kill far worse than it looks, and a push interrupted
  mid-transaction can leave a repository the database references and the disk
  does not have.

### Notes

- **The database file must live under `/data/gitea`, and that is not
  cosmetic.** The image starts as root, creates `/data/git` and `/data/gitea`,
  chowns those two to the uid Forgejo then runs as, and leaves `/data` itself
  owned by root. A database path anywhere else under `/data` cannot be created
  by the process that needs it: the container comes up, retries ten times with
  `mkdir /data/…: permission denied`, and never turns healthy. It works on a
  bind mount whose whole tree was chowned by hand, which is exactly why it is
  written down — a setting that is fine on the maintainer's host and broken on
  a named volume is the kind that ships. Found by this template's own first
  boot.
- **The health probe isolates the first `status` before matching it.**
  `/api/healthz` reports one overall verdict and then one per component;
  matching `"pass"` anywhere in that document goes green on a body whose top
  line reads `fail` and whose cache happens to be fine. CI asserts the overall
  status and `database:ping` by name.
- **The post-restore check asks for a repository, not for a status code.**
  Forgejo starts perfectly well on an empty database — that is what a fresh
  install is — so a check that only asks whether it answers would pass a
  restore that lost everything.
- **An archive taken a moment before a push cannot contain what the push
  delivered.** The first CI run failed on exactly that: the newest archive on
  disk predated `receive-pack` by two seconds, and a test that asked the newest
  archive for the repository reported it missing. The workflow now stamps the
  backup directory after the push and waits for the next archive, and
  `/data/git/repositories` is asserted only there — the generic suite runs on
  instances that legitimately have no repositories yet, where that directory
  does not exist.
- **The commit is not in the database the instant `git push` returns.** The
  branch is written a moment later, and asking immediately gets a null back
  from a push that entirely succeeded. CI waits rather than calling that a
  failure.
- **There is no Buffering middleware, and that is the point.** The first draft
  of this file carried one with every limit set to `0`, on the belief that
  Traefik buffers by default and that zero turns it off. Both halves are wrong:
  Traefik streams bodies unless a Buffering middleware is attached, attaching
  one is what turns buffering on, and `0` on its limits means *no size
  ceiling*. Measured against a response that takes four seconds to produce,
  0.03s to the first byte without it and 4.15s with it. It never reached a
  release here; it did reach one in the Jellyfin template the same day, fixed
  there in v1.0.1.

[Unreleased]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.20...HEAD
[1.2.20]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.19...v1.2.20
[1.2.19]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.18...v1.2.19
[1.2.18]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.17...v1.2.18
[1.2.17]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.16...v1.2.17
[1.2.16]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.15...v1.2.16
[1.2.15]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.14...v1.2.15
[1.2.14]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.13...v1.2.14
[1.2.13]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.12...v1.2.13
[1.2.12]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.11...v1.2.12
[1.2.11]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.10...v1.2.11
[1.2.10]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.9...v1.2.10
[1.2.9]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.8...v1.2.9
[1.2.8]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.7...v1.2.8
[1.2.7]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.2.0
[1.1.5]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.0.4...v1.1.0
[1.0.3]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/forgejo-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
