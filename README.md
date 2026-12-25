# NOTORYX POWER Releases

Downloads for NOTORYX POWER, a Python library for planning and checking the power systems of remote mesh nodes.

**Status:** early alpha for developers. It has not been checked against real batteries, panels or radios. It is not an app and does not connect to radios.

Get the latest version from the [Releases page](https://github.com/notoryxappdev/Notoryx-Power-Releases/releases). Each release has install steps, known limits and checksums.

## Install

You need Python 3.11 or newer. Download the `.whl` file, then:

```bash
python3 -m pip install notoryx_power-0.1.0a2-py3-none-any.whl
```

## Check a download

Put `SHA256SUMS` in the same folder as both files, then:

```bash
shasum -a 256 -c SHA256SUMS
```

Source code and documentation: [notoryxappdev/Notoryx-Power](https://github.com/notoryxappdev/Notoryx-Power)

License: Apache 2.0, see [LICENSE](LICENSE).
