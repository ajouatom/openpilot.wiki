<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviDecelCancel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Stock Navigation Deceleration Cancel Request

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancel -->
<a id="VehicleNaviDecelCancel"></a>

## Stock Navigation Deceleration Cancel Request

`VehicleNaviDecelCancel`

During stock navigation slowing, press + or tap the accelerator to cancel only the current event. Requires no external navigation and about 18 km/h or more. Choose types in details. Excludes signal, rear and average-speed cameras.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:AUTO:SOURCE facts="f90f2ee70cbaa8ed717ab659451d924e2006392729cf745cc51517ffaa1e390b" semantic="ba510fdaa5c8cb8083045a8b57dd9d2e32a0f7e283988ebc4efd809e50b8cdbb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancel -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancel -->
<!-- CARROT:REVIEW reviewed-for="b4932756ef27f4ad90176e3da43004bb00e3808dc92ffd2bff98e1c48d5fe10f" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, cruise + or a gas tap can cancel selected kinds of supported stock-navigation deceleration. When disabled, this cancellation input is unused. Fixed, signal and rear enforcement remain excluded.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select eligible kinds in the child settings. An input consumed by cancellation does not also increase set speed.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancel -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancel -->
