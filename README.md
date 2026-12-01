# airtouch2_python
In-development Python client for the Polyaire AirTouch 2 and 2+ airconditioning systems.

> **aramshaw fork: not the working copy.** Since December 2026 the master copy of this fork's library is the one bundled in [aramshaw/homeassistant-airtouch2plus](https://github.com/aramshaw/homeassistant-airtouch2plus) (`custom_components/airtouch2plus/airtouch2`), with its tests in that repo's `tests/library`. This repo is kept only to send pull requests to [nathanvdh/airtouch2-python](https://github.com/nathanvdh/airtouch2-python). Don't develop here.

## Fork notes (aramshaw)

**How this fork is used:** each branch exists only to carry one pull request to nathanvdh. To send a change upstream:
1. Branch fresh from nathanvdh's current `master` (`git fetch upstream`, then `git switch -c <name> upstream/master`).
2. Port the change from the integration repo's bundled library, with its tests.
3. Open the PR against `nathanvdh/airtouch2-python`.
4. Delete the branch once the PR is merged or closed.

**Branches (December 2026):**

| Branch | Purpose | Delete when |
|---|---|---|
| `feat/at2plus-favourites` | Default branch, holding these notes. Also the old June-Nov 2026 working branch (acks, poll, favourites, 0x2B decode). Source for a possible favourites PR (0x31 read, 0x30 activate) | Never while it's the default |
| `master` | Aug 2025 copy of upstream. Head of upstream PR #16 (modes and acks) | #16 closes. Never commit here |
| `feat/0x2b-sensor-status` | Head of upstream PR #22 (0x2B sensor status: console temperature) | #22 is merged or closed |
| `fix/at2plus-dropout` | Head of upstream PR #18 (0xC0 ack and keep-alive poll). The 2026 stock test showed neither is needed with a working TCP keepalive | #18 closes |

Issues are turned off here; they live in the integration repo. History: `fix-undocumented-airtouch2+commands` (the original 2025 working branch) was deleted in December 2026.

## Thanks to
https://github.com/tonymyatt/airtouch3api

https://github.com/ozczecho/vzduch-dotek

https://community.home-assistant.io/t/polyaire-air-touch-2-or-3/19650/44
