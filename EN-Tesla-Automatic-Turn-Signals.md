<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_START" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Automatic Turn Signals

**Menu:** Driving \> Start & Auto \> Engage

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## Tesla Automatic Turn Signals

`TeslaAutoTurnSignals`

Control Model 3/Y turn signals for existing ATC turns and lane changes when vehicle CAN and valid physical stalk input are available. Driver input takes priority; steering and departure permissions are unchanged. Default OFF; reboot after changes. Closed-course validation is required before road use.

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="e6ea95fe0ada8c3717f317d17d0a50d2ce07bda649883363641a9e6036ea2bf9" semantic="0912f991df949c07965f756aeb9ad220d8f0c74259752c5a26e626eca1a077c8" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Start & Auto \> Engage
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->
