# NOTORYX POWER Releases

Downloads for NOTORYX POWER, a Python library for planning and checking the power systems of remote mesh nodes.

**Status:** early alpha for developers. It has not been checked against real batteries, panels or radios. It is not an app and does not connect to radios.

Get the latest version from the [Releases page](https://github.com/notoryxappdev/Notoryx-Power-Releases/releases). Each release has install steps, known limits and checksums.

## Install

You need Python 3.11 or newer. Download the `.whl` file, then:

```bash
python3 -m pip install notoryx_power-0.1.0a3-py3-none-any.whl
```

## Check a download

Put `SHA256SUMS` in the same folder as both files, then:

```bash
shasum -a 256 -c SHA256SUMS
```

License: Apache 2.0, see [LICENSE](LICENSE).

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX POWER is a planning library. It doesn't connect to a radio or transmit. It doesn't certify equipment, grant a license or decide whether a radio setting is legal. If you act on its output with a real radio, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5) and [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Estimates only.** Battery and solar results depend on the numbers you enter and haven't been checked against real batteries, panels or radios.
- **Batteries and wiring can hurt you.** Follow the makers' instructions and electrical codes, use the right fuses and charge controllers, and don't charge lithium batteries below the temperature their maker allows.
- **Not for life safety.** Don't use it as the only basis for powering anything people depend on.
<!-- disclaimer:end -->
