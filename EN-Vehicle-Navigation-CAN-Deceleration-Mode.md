<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Vehicle Navigation CAN Deceleration Mode

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## Vehicle Navigation CAN Deceleration Mode

`VehicleNaviCanControl`

Use stock navigation distances only when external navigation is disconnected. 0: Off 1: All cameras and bumps 2: All cameras, bumps on the calculated route only 3: Both on the calculated route only Use only on verified vehicles.

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="046de522a0b7f015c52538339366c013e5228551a5f0149f7b8896d0f8618d56" semantic="ab0053024f8489c67734cce1b51faebf2afdf9f00a84f1e2d17df9ca097ac441" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Disabled (`0`)
- **Range:** Disabled (`0`) ~ Camera & bump on route (`3`)
- **Step:** `1`
- **Options:** `0` Disabled, `1` Always camera & bump, `2` Camera always, bump on route, `3` Camera & bump on route
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="46e04cbdffbabf1736dc81abe725d729e44ac49079375472dd29d8b6f632238a" reviewed-at="2026-11-20T03:56:50.846096+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

While external navigation is connected, it is used exclusively even without a current guidance item. After disconnection or receive timeout is detected, stock navigation resumes according to its settings.

Without external navigation, 0 disables this control; 1 uses cameras and bumps regardless of route guidance; 2 always uses cameras and requires a route match for bumps; 3 requires a route match for both. Directly confirmed current camera states follow the vehicle-received camera control setting.
A current camera warning is associated only with a nearby distance with the same limit. If only a distant same-speed camera exists, the current warning uses its own virtual distance while the distant camera remains queued for a later approach.
The Kia EV4 uses stock-navigation camera and speed-bump distances and route information. Section average-speed integration is undergoing validation. Route-dependent modes require valid current-route information, and empty route messages do not extend its freshness period.

Hyundai/Kia/Genesis CAN-FD vehicles receiving the same stock-navigation distance format use this support regardless of model name. The alternate address confirmed on the GV80 shares the existing policy, including route requirements and the PV5 current-warning requirement.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the external-navigation connection together with the displayed event type and remaining distance.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
