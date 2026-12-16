<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_AUTOCRUISE" param="AutoGasCancelSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Auto Cruise: Gas Release Cancel Speed

**Menu:** Driving \> Start & Auto \> Auto Cruise

---

<!-- CARROT:SETTING:BEGIN AutoGasCancelSpeed -->
<a id="AutoGasCancelSpeed"></a>

## Auto Cruise: Gas Release Cancel Speed

`AutoGasCancelSpeed`

Cancel cruise below this speed when the accelerator is released.

<!-- CARROT:AUTO:BEGIN AutoGasCancelSpeed -->
<!-- CARROT:AUTO:SOURCE facts="e58104e3ebd2248337a6d97a782acf060e2f1cdd677f1b8c407eb481bc2e37e0" semantic="a0fb5096516fa2ac288485a05f75099803a220a250dd6492fdaf9c6361627b63" review="needs_review" -->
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
