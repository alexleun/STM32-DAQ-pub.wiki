# Contributing

Bug reports, feature requests and pull requests are welcome. The full guide is
[CONTRIBUTING.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/CONTRIBUTING.md).

## Issues and pull requests

- **Bug reports:** open an issue using the Bug report form
  ([new issue](https://github.com/alexleun/STM32-DAQ-pub/issues/new/choose)).
  Include component, firmware/host version or commit, steps to reproduce and
  relevant logs or bench notes.
- **Feature requests:** use the Feature request form; describe the measurement
  or workflow problem first.
- **Pull requests:** fork from `main`, keep the change focused, complete the
  PR template checklist and run the relevant tests/build. Host-only PRs run
  the Windows GitHub Actions workflow automatically; firmware changes need
  `build.cmd` plus flash/bench observation notes.

**Public hygiene:** do not include ST-LINK probe serial numbers, MAC addresses
or personal file paths in issues, screenshots, docs or diffs. Use `<SN>` and
`xx` placeholders for fleet examples.

## Checks to run

Host changes:

```bat
python -m pip install -e "host[test]"
python -m pytest host\tests
```

Firmware / CubeMX changes:

```bat
fetch-deps.cmd
build.cmd
flash.cmd
monitor.cmd -Seconds 10
python tools\udp_receiver.py --seconds 10
```

Behavior/spec changes:

```bat
openspec validate --specs --strict
```

UI changes should refresh the relevant screenshot generator under
`host/scripts/` and the images in `docs/images/`.

## OpenSpec workflow

Behavior contracts are kept in `openspec/specs/` and planned changes in
`openspec/changes/<name>/` (proposal, design, delta specs, tasks). Completed
changes are archived under `openspec/changes/archive/` and their specs synced
into `openspec/specs/`. This keeps firmware, host and protocol behavior
reviewable before code is written; see `AGENTS.md` and
[docs/PROGRAMMING_GUIDE.md](https://github.com/alexleun/STM32-DAQ-pub/blob/main/docs/PROGRAMMING_GUIDE.md).

## License

Original project code is released under the **MIT License**; see
[LICENSE](https://github.com/alexleun/STM32-DAQ-pub/blob/main/LICENSE). By
contributing you agree your contribution may be distributed under the same
license. Keep third-party notices with any compatible components you add. The
public repository does not redistribute ST HAL/CMSIS/LwIP sources;
`fetch-deps.cmd` copies them from your local STM32CubeF7 package.
