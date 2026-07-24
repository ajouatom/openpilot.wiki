<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_DRIVE_MODE" param="MyDrivingModeAuto" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# DrivingMode: Auto

**Menu:** Driving \> Cruise & Gap \> Accel Profile \> Drive Mode

---

<!-- CARROT:SETTING:BEGIN MyDrivingModeAuto -->
<a id="MyDrivingModeAuto"></a>

## DrivingMode: Auto

`MyDrivingModeAuto`

Safety mode in Congested Conditions; Normal mode when lead vehicle accelerates quickly or 20+km/h.

<!-- CARROT:AUTO:BEGIN MyDrivingModeAuto -->
<!-- CARROT:AUTO:SOURCE facts="6de5b70a1b1bdbae23d2f8b3233fc7e42dc65bd997196de3d5fa499269775300" semantic="ae52b80773856cf55a5fb17ec28e407ac05508f02b88f3d4fbdd7dc3f86a7693" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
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
