<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_START" param="TeslaManualLaneSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Manual Lane Lamps

**Menu:** Driving \> Start & Auto \> Engage

---

<!-- CARROT:SETTING:BEGIN TeslaManualLaneSignals -->
<a id="TeslaManualLaneSignals"></a>

## Tesla Manual Lane Lamps

`TeslaManualLaneSignals`

Requires Tesla Automatic Turn Signals and Share Data. At 30 km/h or more, driver torque, sustained boundary approach, repeated ONNX dashed classification and adjacent-lane geometry request lamps only, even without cruise. Solid, unknown or stale results block new requests, never physical stalk operation. No colour or same-direction proof and no steering permission. Default OFF; reboot and closed-course validation required.

<!-- CARROT:AUTO:BEGIN TeslaManualLaneSignals -->
<!-- CARROT:AUTO:SOURCE facts="cef5057e173b03073358bf9bc2f899a61d40886ab8aef27181970f184429f5aa" semantic="669db437b176b1b2fdb9d4effef75f18f63f9ba24fa2385698d782ce9d784aec" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Start & Auto \> Engage
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaManualLaneSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaManualLaneSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TeslaManualLaneSignals -->

<!-- CARROT:SETTING:END TeslaManualLaneSignals -->
