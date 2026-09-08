<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="DynamicTFollowLC" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lane Change Response (100%)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN DynamicTFollowLC -->
<a id="DynamicTFollowLC"></a>

## Lane Change Response (100%)

`DynamicTFollowLC`

Reduces the target gap for about 1.5 seconds when a lane change starts to reduce hesitation. 100% makes no change; lower values respond faster but reduce space and comfort.

<!-- CARROT:AUTO:BEGIN DynamicTFollowLC -->
<!-- CARROT:AUTO:SOURCE facts="8b9efc53f379d9f01fc63abb6de17f08c23df0610896377fefa692caa6ab6a41" semantic="fd6d7dcac01c7358846f73d6d06ea83d4571745afa9aa0560dc273ed57afd169" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `20%` ~ `100%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DynamicTFollowLC -->

<!-- CARROT:MANUAL:BEGIN DynamicTFollowLC -->
<!-- CARROT:REVIEW reviewed-for="1ed36e6a0d1f89b6163c828e97a53bb90073e86d6613049bbbaa566d3a68c113" reviewed-at="2026-09-08T22:51:07.200609+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Keeps base TF and permits bounded post-clearance relief for the old lead only when measured lateral movement, predicted body clearance and destination-lead spacing are confirmed. Destination leads retain normal spacing.

- **Higher:** Less additional relief; the maximum disables it.
- **Lower:** More relief in confirmed intervals, subject to the same cap for low legacy values.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Establish baseline behavior at the default, then adjust one step at a time. Missing sensor or target confirmation, or a blind-spot warning, blocks relief even at a lower setting.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END DynamicTFollowLC -->

<!-- CARROT:SETTING:END DynamicTFollowLC -->
