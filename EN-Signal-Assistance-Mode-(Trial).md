<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Signal Assistance Mode (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## Signal Assistance Mode (Trial)

`SignalAssistMode`

0: Off 1: Display, alerts and red-light hold at a stop 2: Mode 1 plus gradual slowing for red lights May miss or misread lights. Assisted slowing alone will not stop the car.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="e3471d0f5f495f14bb54590e88e7983c7bf858fd0c7a95750f7416b5c495b17d" semantic="751367546a4df7e7d2a89f2639eba4c45e6ce153f7bb92e0208aaed1e76f9a27" review="needs_review" -->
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
