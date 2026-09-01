<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_DRIVE_MODE" param="MyDrivingModeAuto" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# DrivingMode: Auto

**Menu:** Driving \> Cruise & Gap \> Accel Profile \> Drive Mode

---

<!-- CARROT:SETTING:BEGIN MyDrivingModeAuto -->
<a id="MyDrivingModeAuto"></a>

## DrivingMode: Auto

`MyDrivingModeAuto`

0: Manual 1: Normal↔Safe automatic switching 2: Eco↔Safe automatic switching

<!-- CARROT:AUTO:BEGIN MyDrivingModeAuto -->
<!-- CARROT:AUTO:SOURCE facts="7fe6b65f2b8244bed5ce48078aaa7712f3aecbdd381ae24bc94ec41d5306627c" semantic="05efc7b23ee5345abc72fbb884e5743e4e07aa0494b30a00a011fcae32642113" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Accel Profile \> Drive Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingModeAuto -->

<!-- CARROT:MANUAL:BEGIN MyDrivingModeAuto -->
<!-- CARROT:REVIEW reviewed-for="ae52b80773856cf55a5fb17ec28e407ac05508f02b88f3d4fbdd7dc3f86a7693" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- **On:** Automatically selects Safety mode in congestion and Normal mode when lead acceleration is high or speed exceeds 20 km/h.
- **Off:** Keeps the drive mode selected by the user.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Compare acceleration and deceleration response between modes at the same speed and lead-vehicle condition.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> Automatic switching moves between Safety and Normal according to current driving conditions and can differ from a manually fixed mode.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END MyDrivingModeAuto -->

<!-- CARROT:SETTING:END MyDrivingModeAuto -->
