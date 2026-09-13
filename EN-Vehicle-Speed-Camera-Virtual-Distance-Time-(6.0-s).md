<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Speed Camera Virtual Distance Time (6.0 s)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## Vehicle Speed Camera Virtual Distance Time (6.0 s)

`VehicleSpeedCameraDistanceTime`

Applies only when external navigation is disconnected. While external navigation is connected, stock navigation is excluded even without a current guidance item. Creates a virtual deceleration distance when the vehicle sends only a speed-camera enforcement speed without distance. The stored value uses 0.1-second units: 60 means 6.0 s and 62 means 6.2 s. Virtual distance (m) = enforcement speed (km/h) × configured time (s), so 62 produces 310 m at 50 km/h. A smaller value shortens the virtual distance, so deceleration may begin earlier or more strongly. Changes take effect within about one second while driving.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="1d539711832d2706cea0c53d932efdcdbf9e7d8466d0dfe49477972754e0df95" semantic="1d51c0c1d500f3dc5cdd944e62e4cedb28b420258382883f5bb31e5e83d93121" review="needs_review" -->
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
