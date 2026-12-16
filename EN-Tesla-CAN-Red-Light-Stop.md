<!-- CARROT:GENERATED schema="1" locale="en" group="TESLA_FEATURES" param="TeslaCanTrafficStop" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla CAN Red Light Stop

**Menu:** Driving \> Tesla \> Tesla Features

---

<!-- CARROT:SETTING:BEGIN TeslaCanTrafficStop -->
<a id="TeslaCanTrafficStop"></a>

## Tesla CAN Red Light Stop

`TeslaCanTrafficStop`

Use Model 3/Y red-light data to assist stopping under openpilot speed control. Late detection may prevent stopping. Restart required. Closed-course testing only.

<!-- CARROT:AUTO:BEGIN TeslaCanTrafficStop -->
<!-- CARROT:AUTO:SOURCE facts="7865ab6aa069d58eb5f8af2e4dd60662fb9db4c5bbe78274f2e370c01276292e" semantic="85322a5b42a11c81b9852dc1ab18cd46af4078b24083d7ef6cca599c577a5342" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Tesla \> Tesla Features
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaCanTrafficStop -->

<!-- CARROT:MANUAL:BEGIN TeslaCanTrafficStop -->
<!-- CARROT:REVIEW reviewed-for="046215718bed37d52f0c6633e5d551de2ff163be2a341b1cb647fab8b5f803dc" reviewed-at="2026-11-08T01:13:19.652113+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

ON supplements stops on Tesla Model 3/Y with active openpilot longitudinal control; OFF preserves existing behavior. Three unique red samples spanning 0.2 seconds and a positive line distance below 126 m admit a constraint in ACC or blended; green needs three same-target samples spanning 0.5 seconds and releases only this constraint. Active CAN stops temporarily use ACC solving in blended, retain stronger model braking and restore the selected mode on release.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Restart after changing. Independent of turn lamps, Share Data and Signal Assist. Only the exact 8-byte, metre-scale, vision-backed APP_trafficControl profile qualifies; six-byte DAS_road is rejected. Pedal input suppresses this feature until disengagement and new engagement. Other brands ignore the switch.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Verify raw vehicle CAN, direction relevance and the provisional 2 m stop buffer on a closed course before use. Late red can exceed braking capability. Signal loss after 0.5 seconds or target inconsistency requests takeover and soft-disable, which ultimately disengages; the driver must brake. No new Panda permission or road acceptance. Details: docs/user/en/tesla.md in the source repository.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TeslaCanTrafficStop -->

<!-- CARROT:SETTING:END TeslaCanTrafficStop -->
