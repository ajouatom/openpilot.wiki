<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Navigation CAN Camera & Bump Control

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## Vehicle Navigation CAN Camera & Bump Control

`VehicleNaviCanControl`

Use exact speed-camera and speed-bump distances received from the stock navigation CAN for automatic deceleration. On the PV5, regular cameras and speed bumps are supported, but average-speed zones are not yet supported. This has no effect on unsupported vehicles. This is experimental; enable it only on a validated vehicle.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="6d3779c46e9ecdbd20dccd0134625a6cadd55b5e0bfc3d2b4ef96a557c1d5024" semantic="716c2506fed55250084f5bfdf8181718c9c812faa3a7d1aa94bf14b09eae1619" review="needs_review" -->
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
