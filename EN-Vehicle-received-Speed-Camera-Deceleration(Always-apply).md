<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle-received Speed Camera Deceleration(Always apply)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## Vehicle-received Speed Camera Deceleration(Always apply)

`VehicleSpeedCameraControlMode`

Select how speed-camera enforcement speeds received over vehicle CAN are used for automatic deceleration. This does not affect speed-camera information received from Carrot Navi. 0: Disabled 1: Always apply regardless of accelerator input 2: Once vehicle-received camera deceleration has begun, a new accelerator press overrides the current event and keeps the highest speed reached during the override as its lower bound 3: Suspend vehicle-received speed-camera deceleration while the accelerator is pressed

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="f3846280246d9f2cfda1ef44ce443092f66471fe6015dc834ecf6c13485d45a2" semantic="5b82748ada45dc4b63170508f29f593dcfb871273e16864af77fc60bff51491c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Always apply (`1`)
- **Range:** Disabled (`0`) ~ Suspend while accelerating (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always apply, `2` Accelerator decel override, `3` Suspend while accelerating
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->
