<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Speed Camera Virtual Distance Time (6.0 s)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## Vehicle Speed Camera Virtual Distance Time (6.0 s)

`VehicleSpeedCameraDistanceTime`

Creates a virtual deceleration distance when the vehicle sends only a speed-camera enforcement speed without distance. The stored value uses 0.1-second units: 60 means 6.0 s and 62 means 6.2 s. Virtual distance (m) = enforcement speed (km/h) × configured time (s), so 62 produces 310 m at 50 km/h. Changes take effect within about one second while driving.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="dd77f926700429fc4a90b246f195810aa0758d32a3cc216bff8394d97b1b57d2" semantic="6d25fef66a5d786f4697f112cab4f722e4f23b477903196b47011b5f83c14889" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `60`
- **Range:** `10` ~ `200`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
