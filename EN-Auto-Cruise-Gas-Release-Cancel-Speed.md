<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_AUTOCRUISE" param="AutoGasCancelSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Auto Cruise: Gas Release Cancel Speed

**Menu:** Driving \> Start & Auto \> Auto Cruise

---

<!-- CARROT:SETTING:BEGIN AutoGasCancelSpeed -->
<a id="AutoGasCancelSpeed"></a>

## Auto Cruise: Gas Release Cancel Speed

`AutoGasCancelSpeed`

When releasing the accelerator pedal, cruise is canceled below this speed.

<!-- CARROT:AUTO:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:AUTO:SOURCE facts="fa733019845d0c385d76a521cec764c6c3ed3231dddbb7c41424e2cc974cc573" semantic="aab994319d3da1bd0b7c5e38cf40bbb3ef3f80f31d5b4b82ed25fedd8629bc6c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `30km/h / mph (IsMetric)`
- **Range:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **Step:** `5`
- **Display unit:** `km/h / mph (IsMetric)`
- **Menu:** Driving \> Start & Auto \> Auto Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoGasCancelSpeed -->

<!-- CARROT:MANUAL:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:REVIEW reviewed-for="93fa59e0c6761db851d9a73b8ceb501e211a24304f3b3f35a030a37bb4e5df3f" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When releasing the accelerator pedal, cruise is canceled below this speed.

- **Higher:** Raises the applicable speed or speed threshold.
- **Lower:** Lowers the speed or threshold.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change one item at a time and compare the cruise activation point and set speed under the same start, accelerator, and lead-vehicle conditions.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

This setting is interpreted in km/h or mph according to the device metric preference. Web display and entry use that same unit; existing saved values and profile numbers are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoGasCancelSpeed -->

<!-- CARROT:SETTING:END AutoGasCancelSpeed -->
