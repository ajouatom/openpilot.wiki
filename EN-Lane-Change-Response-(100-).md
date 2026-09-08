<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="DynamicTFollowLC" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lane Change Response (100%)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN DynamicTFollowLC -->
<a id="DynamicTFollowLC"></a>

## Lane Change Response (100%)

`DynamicTFollowLC`

Keeps the base TF during lane changes. Only after measured lateral movement, predicted body clearance and sufficient destination-lead spacing are confirmed, the old lead receives bounded post-clearance relief. 100 disables additional relief; lower values increase it, with the same cap at 80 and below. Relief is limited to 0.25 seconds and 4 metres. Destination leads retain normal spacing. Missing sensor/target confirmation or a blind-spot warning blocks relief.

<!-- CARROT:AUTO:BEGIN DynamicTFollowLC -->
<!-- CARROT:AUTO:SOURCE facts="efe598e1c49d8f2aebd1877c85513f470cf7889d5ceb1d3a87beb90c5fcf95fc" semantic="1ed36e6a0d1f89b6163c828e97a53bb90073e86d6613049bbbaa566d3a68c113" review="current" -->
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
