<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="ModelVSignalDecel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Model Speed Deceleration Assist (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN ModelVSignalDecel -->
<a id="ModelVSignalDecel"></a>

## Model Speed Deceleration Assist (Trial)

`ModelVSignalDecel`

Helps slow for up to 3 seconds on bends when a red light and predicted slowing coincide. IONIQ 5 PE on closed courses only. Requires Signal Assist 2 and traffic light detection. May slow unnecessarily. Brake to stop. Turns off at the end of the drive.

<!-- CARROT:AUTO:BEGIN ModelVSignalDecel -->
<!-- CARROT:AUTO:SOURCE facts="0bbc67e58d13e7db680ed71b9ce9030c8da9c0fc5b36b5fe7cce4662f21d35bd" semantic="432d1fff1f20db08786b1e2b8219a0fd303ecfb78ae7b344a38a53772bc1f00d" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelVSignalDecel -->

<!-- CARROT:MANUAL:BEGIN ModelVSignalDecel -->
<!-- CARROT:REVIEW reviewed-for="432d1fff1f20db08786b1e2b8219a0fd303ecfb78ae7b344a38a53772bc1f00d" reviewed-at="2026-12-18T04:08:17.955853+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

In D with normal ACC at 25 to under 82 km/h, assistance requires a forward red light, a bend and predicted slowing for at least 0.5 seconds. Switching it off leaves the existing signal settings in effect.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use only on a closed course in an IONIQ 5 PE with openpilot longitudinal control. Select Signal Assistance Mode 2 and traffic light detection 1 or 2.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

A red light for another lane may trigger slowing, and normal control may accelerate again when assistance ends after at most three seconds. Brake when needed without waiting for assistance.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelVSignalDecel -->

<!-- CARROT:SETTING:END ModelVSignalDecel -->
