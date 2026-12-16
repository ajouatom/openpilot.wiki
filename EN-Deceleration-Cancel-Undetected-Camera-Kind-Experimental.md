<!-- CARROT:GENERATED schema="1" locale="en" group="VNAVI_CAMERA" param="VehicleNaviDecelCancelUnknown" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Deceleration Cancel: Undetected Camera Kind \[Experimental\]

**Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone

---

<!-- CARROT:SETTING:BEGIN VehicleNaviDecelCancelUnknown -->
<a id="VehicleNaviDecelCancelUnknown"></a>

## Deceleration Cancel: Undetected Camera Kind \[Experimental\]

`VehicleNaviDecelCancelUnknown`

Allow cancellation for unidentified cameras. These may include traffic lights or speed cameras. Excludes limits of 30 km/h or less and average-speed zones.

<!-- CARROT:AUTO:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:AUTO:SOURCE facts="d4f11edae50e2fa0f9a180cce855055fdb9132478afded5f2f2bd1409a307030" semantic="132817d0e31174d5c98d11777bcff6e0726943515c2ff1edb2fc73694a3d43fc" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Stock Navi (vNAVI) \> Camera, Section & School Zone
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviDecelCancelUnknown -->
<!-- CARROT:REVIEW reviewed-for="bc790dfd91a22232bbc47f0077d136baa937beae69d660870e3b370ffa0052a7" reviewed-at="2026-10-14T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

With the master cancellation setting enabled, enabling this item lets + or a gas tap cancel deceleration for enforcement warnings with missing or unrecognized kind previews. Disabling does not permit cancellation for this kind.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Unknown kinds can include real enforcement cameras. This experimental option excludes warnings at 30 km/h or below and section enforcement.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviDecelCancelUnknown -->

<!-- CARROT:SETTING:END VehicleNaviDecelCancelUnknown -->
