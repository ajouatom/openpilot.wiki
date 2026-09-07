<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Navigation CAN Camera & Bump Control

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## Vehicle Navigation CAN Camera & Bump Control

`VehicleNaviCanControl`

Use exact stock-navigation CAN camera and bump distances for deceleration. The PV5 also holds the section speed limit after a section alert and releases it when navigation enforcement ends, on exit, or on signal loss. Average speed and remaining distance are not calculated. A new section alert is required after restart, signal loss, or re-enabling the setting. Experimental; use only on a validated vehicle.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="59296e5a964aa23ddfe496e39cf4be0979373f399a4a7405c8e2076a45064b27" semantic="db6c3238d27ed493c4b75c79fbe96076d641e8844cdfa5fee55d4c327996b244" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
