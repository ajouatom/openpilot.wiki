<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="VEgoStopping" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# VEgoStopping(50)x0.01

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN VEgoStopping -->
<a id="VEgoStopping"></a>

## VEgoStopping(50)x0.01

`VEgoStopping`

Lower values result in quicker starts; setting too low may increase collision risk. (5 recommended)

<!-- CARROT:AUTO:BEGIN VEgoStopping -->
<!-- CARROT:AUTO:SOURCE facts="5a94b508dad3de2560b0963209fd9c106e46df4cb826d9fbc200dae5f6eebde1" semantic="4be9bde0742c6f813fdabe8d1e3601ec5c6f4261702e7bc66dcb204106b33b90" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `50`
- **Range:** `1` ~ `100`
- **Step:** `5`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VEgoStopping -->

<!-- CARROT:MANUAL:BEGIN VEgoStopping -->
<!-- CARROT:REVIEW reviewed-for="4be9bde0742c6f813fdabe8d1e3601ec5c6f4261702e7bc66dcb204106b33b90" reviewed-at="2026-09-23T01:29:35Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Adjusts the low-speed threshold used to detect stopping and restart.

- **Higher:** Holds the stopped-state threshold longer and restarts later.
- **Lower:** Makes restart detection earlier.

In normal ACC on Hyundai/Kia CANFD with openpilot longitudinal control, a decelerating low-speed plan is checked for a stop up to one second earlier by default. This additional check uses the smaller of the setting and 0.05 m/s as its planned-speed threshold.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust one item at a time under the same lead-vehicle stop-and-go condition, checking final stop position and restart response.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> An excessively low value can make the vehicle respond before the lead vehicle has moved sufficiently.
<!-- CARROT:NOTICE:END -->

CANFD stop requests also move the preceding acceleration output toward -0.50 m/s² and permit one retry if motion persists. These operate without a separate toggle; see [CANFD stopping control](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md#canfd-stopping).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VEgoStopping -->

<!-- CARROT:SETTING:END VEgoStopping -->
