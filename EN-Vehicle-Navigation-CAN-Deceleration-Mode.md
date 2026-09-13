<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Navigation CAN Deceleration Mode

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## Vehicle Navigation CAN Deceleration Mode

`VehicleNaviCanControl`

Applies only when external navigation is disconnected. While external navigation is connected, stock navigation is excluded even without a current guidance item. Select when exact stock-navigation CAN camera and bump distances are used for deceleration. Route match means the vNAVI future event matches the currently calculated route and path. 0: Disabled 1: Always use cameras and bumps 2: Always use cameras; use bumps only on the calculated route 3: Use cameras and bumps only on the calculated route Route data older than two seconds is treated as no route. Current camera states confirmed directly by the vehicle are controlled separately by VehicleSpeedCameraControlMode. A directly confirmed PV5 section remains active in modes 1–3. Experimental; use only on a validated vehicle.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="34d55b10bc62799b2408b3a891bd59695da625794ccb0c77c7dd490ddc6d0609" semantic="c03102c94c321422d519362b593e56c9c457c4de0b6d4cc4974d7beec94d42c1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ Camera & bump on route (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always camera & bump, `2` Camera always, bump on route, `3` Camera & bump on route
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="c03102c94c321422d519362b593e56c9c457c4de0b6d4cc4974d7beec94d42c1" reviewed-at="2026-09-13T07:52:39.936002+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

While external navigation is connected, it is used exclusively even without a current guidance item. After disconnection or receive timeout is detected, stock navigation resumes according to its settings.

Without external navigation, 0 disables this control; 1 uses cameras and bumps regardless of route guidance; 2 always uses cameras and requires a route match for bumps; 3 requires a route match for both. Directly confirmed current camera states follow the vehicle-received camera control setting.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the external-navigation connection together with the displayed event type and remaining distance.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
