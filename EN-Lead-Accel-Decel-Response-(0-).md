<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="DynamicTFollow" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lead Accel/Decel Response (0%)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN DynamicTFollow -->
<a id="DynamicTFollow"></a>

## Lead Accel/Decel Response (0%)

`DynamicTFollow`

Increases the target gap when the lead slows and reduces it when the lead accelerates. 0% disables it; higher values respond faster but may feel less smooth.

<!-- CARROT:AUTO:BEGIN DynamicTFollow -->
<!-- CARROT:AUTO:SOURCE facts="4d2fbabfdf3dcdf072e57154d880ef7531acd96c282862adb3f0a1726bab3c7b" semantic="68c671e1c641525273d20892ae9d9f2237c3e29e6be32eb834fa850ac25d5553" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `100%`
- **Step:** `1`
- **Display unit:** `%`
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
