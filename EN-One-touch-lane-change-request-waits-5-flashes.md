<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_LEVER" param="LaneChangeLeverWait" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# One-touch lane change request waits 5 flashes

**Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior

---

<!-- CARROT:SETTING:BEGIN LaneChangeLeverWait -->
<a id="LaneChangeLeverWait"></a>

## One-touch lane change request waits 5 flashes

`LaneChangeLeverWait`

After a tap, wait up to five flashes (about 4 s) for lane-change conditions, then cancel. Supported Hyundai CAN-FD only.

<!-- CARROT:AUTO:BEGIN LaneChangeLeverWait -->
<!-- CARROT:AUTO:SOURCE facts="6b487a87b31b8bc4021dccb7f10f5a7dc724c5a9d7670ad4b81eee8db8ef7ea9" semantic="ae33831bc0e5141171b75224bf864786e7903e5addc1ddf98a8150add9c62d6d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Lever Behavior
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneChangeLeverWait -->

<!-- CARROT:MANUAL:BEGIN LaneChangeLeverWait -->
<!-- CARROT:REVIEW reviewed-for="ea223332818ad995bfa4b772614a0e20f4c64f676f70ec1be8afd5eb871ae2db" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, a one-touch lane-change request blocked by BSD or lane checks holds the signal and request for about four seconds, plus the configured entry delay. It then expires. When disabled, existing lamp-based waiting applies.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

A latched lever continues waiting under the existing checks. Make a new request after a timed request expires.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END LaneChangeLeverWait -->

<!-- CARROT:SETTING:END LaneChangeLeverWait -->
