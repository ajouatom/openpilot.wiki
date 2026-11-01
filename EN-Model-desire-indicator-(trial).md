<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="ModelDesireIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Model desire indicator (trial)

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN ModelDesireIndicator -->
<a id="ModelDesireIndicator"></a>

## Model desire indicator (trial)

`ModelDesireIndicator`

Indicates repeated dominant model turn/lane-change predictions of at least 50%. Starts with lateral control active, at 10km/h for turns or 30km/h for lane changes. Does not add an automatic steering request. Default OFF; Ioniq 5 PE with Jetson USB2CAN and AutoBlinkerControl 1 or 2. Physical lamp and road validation remain separate.

<!-- CARROT:AUTO:BEGIN ModelDesireIndicator -->
<!-- CARROT:AUTO:SOURCE facts="b81fb159e2b2aa1ab0247e73579fa23cbaec0b0a342cb776c095a7043c9c9c34" semantic="d2564c08996092d2dc40a95249656536f914993f25e9a86b8e2b09d8a84f5e0f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelDesireIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelDesireIndicator -->
<!-- CARROT:REVIEW reviewed-for="d2564c08996092d2dc40a95249656536f914993f25e9a86b8e2b09d8a84f5e0f" reviewed-at="2026-11-01T02:30:35.278765+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Indicates repeated dominant model turn or lane-change predictions while lateral control is active. It neither changes existing ATC admission nor adds a steering request.

Another same-direction origin shares the continuing signal without another tap. Physical illumination and detection rates require separate verification.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ModelDesireIndicator -->

<!-- CARROT:SETTING:END ModelDesireIndicator -->
