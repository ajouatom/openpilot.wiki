<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle-received Speed Camera Deceleration(Always apply)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## Vehicle-received Speed Camera Deceleration(Always apply)

`VehicleSpeedCameraControlMode`

Select how speed-camera enforcement speeds received over vehicle CAN are used for automatic deceleration. This does not affect speed-camera information received from Carrot Navi. 0: Disabled 1: Always apply regardless of accelerator input 2: Keep the speed reached with the accelerator as the lower bound 3: Suspend vehicle-received speed-camera deceleration while the accelerator is pressed

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="fc042e1741262c3780bf200759debec7ea3b7fc30acf1dafa9f714853ad0994c" semantic="cd3d756ab59ef65e998f3d9e6872744dbf40126e1021f7062926763fac41997d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Always apply (`1`)
- **Range:** Disabled (`0`) ~ Suspend while accelerating (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always apply, `2` Accelerator speed floor, `3` Suspend while accelerating
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->
