<!-- CARROT:GENERATED schema="1" locale="en" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Automatic Speed Wheel

**Menu:** Driving \> Tesla \> Tesla Features

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## Tesla Automatic Speed Wheel

`TeslaAutoSpeedLimit`

Adjust cruise one step at a time to the vehicle speed limit. Manual wheel input pauses adjustment. Requires extra CAN and alpha longitudinal control. Full restart required. Unverified on vehicle.

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="754e3ae1d018aae934ab1b451e640eae9728692b0d13704d937bd4bbad399a6b" semantic="83e3a059d8559b6c78cd8686c0aa2105a4c8f47ed43f0380812d8cc837edbadb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Tesla \> Tesla Features
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" -->
The cruise set speed continues to follow the vehicle DAS limit during navigation slowdowns. The displayed set speed may exceed the navigation target, while existing navigation limits still constrain the actual driving target. Starting or ending navigation neither clears a manual wheel pause nor resets the wait for vehicle speed-change feedback.

The default remains OFF. Additional vehicle CAN and alpha longitudinal control are still required; restart the device after changing this setting.
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
