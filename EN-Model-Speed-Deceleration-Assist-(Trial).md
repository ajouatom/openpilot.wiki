<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="ModelVSignalDecel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Model Speed Deceleration Assist (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN ModelVSignalDecel -->
<a id="ModelVSignalDecel"></a>

## Model Speed Deceleration Assist (Trial)

`ModelVSignalDecel`

Helps slow for up to 3 seconds on bends when a red light and predicted slowing coincide. Closed courses only. Requires openpilot longitudinal control, Signal Assist 2 and traffic light detection. Stays on across drives until switched off. Turn off before public roads. May slow unnecessarily. Brake to stop.

<!-- CARROT:AUTO:BEGIN ModelVSignalDecel -->
<!-- CARROT:AUTO:SOURCE facts="ed932fe8dbe98118ddf3ed06c12b63a5787ed486ceabe24ddb293c071eb75b77" semantic="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelVSignalDecel -->

<!-- CARROT:MANUAL:BEGIN ModelVSignalDecel -->
<!-- CARROT:REVIEW reviewed-for="519388e7216978d9002be93b7d283442f7d99c9fab0ff10c7c261e742c8cba9d" reviewed-at="2026-12-18T04:25:24.693839+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

In D with normal ACC at 25 to under 82 km/h, assistance requires a forward red light, a bend and predicted slowing for at least 0.5 seconds. Switching it off leaves the existing signal settings in effect.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use only on closed courses with openpilot longitudinal control, regardless of vehicle model. Stock cruise alone and passive mode are unsupported. Select Signal Assistance Mode 2 and traffic light detection 1 or 2.

Your choice persists across drives and restarts. The system cannot identify a closed course, so switch it off before entering public roads.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

A red light for another lane may trigger slowing, and normal control may accelerate again when assistance ends after at most three seconds. Brake when needed without waiting for assistance.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelVSignalDecel -->

<!-- CARROT:SETTING:END ModelVSignalDecel -->
