# bh_system_funtest

Production test runner for Blackhole systems. This repository contains the compiled
`bh_system_funtest` binary and related assets used to validate hardware, firmware,
and platform health in manufacturing or lab environments. Refer to Code References
section to view source code.


## Purpose

`bh_system_funtest` orchestrates a standardized sequence of diagnostics and stress
tests (PCIe, firmware, DRAM, thermal, ethernet, etc.) and produces a structured
test log for traceability and analysis.

It targets the Deskbox, Quietbox, Quietbox GE, and Rackbox system variants and
uploads results to an Elastic DB for storage and parsing (unless uploads are
disabled).

## Current Versions

- bh_system version: 1.0.0
- DB alias: 0.1.0

## Test Coverage

Primary tests included in the default flow:

- Server diagnostic
- PCIe enumeration
- PCIe speed + width
- PCIe NOC/DMA
- Flash
- Reset
- Firmware version check
- Ethernet test
- DRAM (training, PCI DDR test, Tensix DDR test, Ethernet DDR test)
- Thermal (EMC test, memtest, CPU stress test)
- Metal upstream

## Requirements

- Linux host with access to the target Blackhole system
- Required system tools and drivers installed on the host
- Permissions to access devices and run the test suite


## Usage

Run the default full suite:

```sh
sudo ./bh_system_funtest
```

Run thermal-only tests without firmware flashing step:

```sh
sudo ./bh_system_funtest --test_type thermal --no_flash
```

Run a single test:

```sh
sudo ./bh_system_funtest --single-test check_pcie_enumeration
```

Common options which can be appended to default cmdline:

- `--dev` : run in dev mode with console output
- `--no_upload` : do not upload results (store locally only)
- `--no_flash` : skip the flash step
- `--single-test <name>` : run a single test by name
- `--system <autodetect|deskbox|quietbox_ae|quietbox_ge|loudbox>` : force system type
- `--test_type <full|thermal|thermal_wifi>` : select test profile
- `--continue_on_fail` : continue even if a step fails
- `--reboot_on_fail` : reboot on failure
- `--uadc` : enable UADC logging
- `--verbose <info|debug>` : verbosity level

## Output and Logs

- The tool prints a high-level progress summary to stdout.
- Detailed logs are stored locally, and may be uploaded unless `--no_upload` is set.

## Error Codes

The test runner surfaces error codes mapped to hardware or test failures. A
complete list and operator guidance are provided in the detailed documentation.

## Code References

- github repository: https://yyz-gitlab.local.tenstorrent.com/tenstorrent/syseng
- branch: blackhole-bringup
- Entrypoint and test flow: `src/t6ifc/t6py/packages/system_funtest/bh_system_funtest.py`
- Functional test code: `src/t6ifc/t6py/packages/system_funtest/bh_system_funtest_backend.py`
- Error code definitions: `src/t6ifc/t6py/packages/system_funtest/constants.py`
- System definitions: ``src/t6ifc/t6py/packages/system_funtest/systems.py`
- Error code catalog (YAML): `src/t6ifc/t6py/bin/funtest/funtest_error_codes.yaml`

## Additional Documentation

For the full help text, error code table, and operational notes, see
`src/t6ifc/t6py/packages/system_funtest/README.md`.

## Support

For issues or questions, contact sahluwalia@tenstorrent.com
