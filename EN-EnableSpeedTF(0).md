<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="EnableSpeedTF" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# EnableSpeedTF(0)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN EnableSpeedTF -->
<a id="EnableSpeedTF"></a>

## EnableSpeedTF(0)

`EnableSpeedTF`

-1:0/30/60/90km/h steps -2:0/40/80/120km/h steps -3:0/50/100/150km/h steps 1~50%:Reduce TF below 100km/h

<!-- CARROT:AUTO:BEGIN EnableSpeedTF -->
<!-- CARROT:AUTO:SOURCE facts="2992079f87943cec42788dd15e868d911b5ede6003a0101421c6c71de503af2b" semantic="936afeb6e20410a85a46cb8123acf46ac36cd72c93952ac44c98fa4387392713" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `-3` ~ `50`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END EnableSpeedTF -->

<!-- CARROT:MANUAL:BEGIN EnableSpeedTF -->
<!-- CARROT:REVIEW reviewed-for="936afeb6e20410a85a46cb8123acf46ac36cd72c93952ac44c98fa4387392713" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `-1` — 0/30/60/90km/h steps
- `-2` — 0/40/80/120km/h steps
- `-3` — 0/50/100/150km/h steps / 1~50%:Reduce TF below 100km/h
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

At the same speed and lead-vehicle condition, compare the displayed gap level with the maintained following interval.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END EnableSpeedTF -->

<!-- CARROT:SETTING:END EnableSpeedTF -->
