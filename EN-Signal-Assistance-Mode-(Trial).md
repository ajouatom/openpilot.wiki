<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Signal Assistance Mode (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## Signal Assistance Mode (Trial)

`SignalAssistMode`

0: Off 1: Display, alerts and red-light hold at a stop 2: Mode 1 plus gradual slowing for red lights On comma 3 and 3X (1928×1208), both modes display signal colors only. May miss or misread lights. Assisted slowing alone will not stop the car.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="feb78dc1af14f23ce8fd75f8792fb166bb6fb7eff634cb4498467c7cb546b4dc" semantic="6bb04759f9ab8af0036b1b38d9bcafc7f8e1886adf8fa7664707bfd6420e5985" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The stopped-red veto keeps its memory during stopping and creeping, then clears it above 5km/h. Losing a lead after departure cannot reactivate that old stop; normal model and lead control and explicit driver holds remain active.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->
