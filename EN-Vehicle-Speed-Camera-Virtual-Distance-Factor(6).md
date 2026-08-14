<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Speed Camera Virtual Distance Factor(6)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceFactor -->
<a id="VehicleSpeedCameraDistanceFactor"></a>

## Vehicle Speed Camera Virtual Distance Factor(6)

`VehicleSpeedCameraDistanceFactor`

Creates a virtual deceleration distance when the vehicle sends only a speed-camera enforcement speed without distance. Virtual distance (m) = enforcement speed (km/h) × this value. For example, 50 km/h with 6 produces 300 m. Restart the vehicle or reboot the device after changing this setting.

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:AUTO:SOURCE facts="bbb2443b6a04c9c5a804cf04278d690a418de4f156c5008f3884e5d1a6db183e" semantic="cd5de85167a777b7ddd6fdd92c3c3a1be40f81b5b74a4de2fbf0c18d7c78e8e6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `6`
- **Range:** `1` ~ `20`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceFactor -->
