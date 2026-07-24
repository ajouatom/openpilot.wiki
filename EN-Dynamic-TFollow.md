<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="DynamicTFollow" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Dynamic TFollow

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN DynamicTFollow -->
<a id="DynamicTFollow"></a>

## Dynamic TFollow

`DynamicTFollow`

Dynamically adjusts following distance based on changes in lead vehicle motion

<!-- CARROT:AUTO:BEGIN DynamicTFollow -->
<!-- CARROT:AUTO:SOURCE facts="7f7a39fec4fedbd7847b5b4304afb624f026fad83ff727c77a3ad0cacd5d0b31" semantic="9d9e2e225dfd7417577412b278c01c28a450f80f03b8f6858402d1702b70581c" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `100`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DynamicTFollow -->

<!-- CARROT:MANUAL:BEGIN DynamicTFollow -->
<!-- CARROT:REVIEW reviewed-for="9d9e2e225dfd7417577412b278c01c28a450f80f03b8f6858402d1702b70581c" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Dynamically adjusts following distance based on changes in lead vehicle motion.

- **Higher:** Increases dynamic gap adjustment from lead-vehicle motion.
- **Lower:** Reduces dynamic adjustment.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

At the same speed and lead-vehicle condition, compare the displayed gap level with the maintained following interval.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END DynamicTFollow -->

<!-- CARROT:SETTING:END DynamicTFollow -->
