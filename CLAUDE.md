# sonication_station (group fork): session guide

Read this first in every session, and update it when the status changes. Status as of 2026-12-22, from the repository itself.

## What this is

The group's fork of [machineagency/sonication_station](https://github.com/machineagency/sonication_station): sample preparation with a sonicator on Jubilee.

## Objectives

Control Jubilee and a sonicator over HTTP. Next steps are not written down in this repository. **Ask Lilo Pozzo or the maintainer before starting new work.**

## Status

- Last change 2023-05-31. Two commits ahead of upstream: the robot connection uses HTTP, and the README says it is a fork.
- Newer Science Jubilee software has its own `Sonicator` tool. Compare both before starting new work.

## Where things are

| Folder | Contents |
|---|---|
| `sonication_station/` | Python driver |
| `duet_configs/` | Controller files of the machine |
| `pcb/` | Interface board |
| `docs/quickstart.md` | Operating procedure |
| `examples/` | Protocols |

## Working here

`pip3 install -e .` The default branch is `master`.

## Known gaps

- No licence file, so reuse is not clearly allowed. Ask upstream.

## Rules

- **Never move a real robot without a clear go-ahead for that run.** Test in simulation first. The person at the machine starts it, with a hand near the emergency stop.
- Never invent offsets, calibration values or concentrations. They are measured at the machine.
- Changes go through a branch and a pull request. The maintainer decides what is merged.
- Follow the group's [repository guide](https://github.com/pozzo-research-group/.github/blob/main/REPOSITORY_GUIDE.md). No passwords, raw data or large files.
- The horn damages plates and hearing, and heats samples. Never let it run dry or touch a wall.
