<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANEMODE" param="UseLaneLineCurveSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Laneline: Curve Speed(0)

**Menu:** Driving \> Steering \> Lane Mode

---

<!-- CARROT:SETTING:BEGIN UseLaneLineCurveSpeed -->
<a id="UseLaneLineCurveSpeed"></a>

## Laneline: Curve Speed(0)

`UseLaneLineCurveSpeed`

Disable lane mode at or below this curve speed.

<!-- CARROT:AUTO:BEGIN UseLaneLineCurveSpeed -->
<!-- CARROT:AUTO:SOURCE facts="3c9790103ece7bec9bbb4ef361b7eb5d598d80b7f88a9e72d18a7551a77e3b43" semantic="24d897c5c14d954e75af75fdbbcf0f1de3906b533e0e1effa4e6966059a9dab5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0km/h`
- **Range:** `0km/h` ~ `200km/h`
- **Step:** `10`
- **Display unit:** `km/h`
- **Menu:** Driving \> Steering \> Lane Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseLaneLineCurveSpeed -->

<!-- CARROT:MANUAL:BEGIN UseLaneLineCurveSpeed -->
<!-- CARROT:REVIEW reviewed-for="ba0eea8757a1b91d43653961d6c80ce6c8384ba9524d5ee91a71df24e30beb5e" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

LaneMode is not used below the set speed.

- **Higher:** Raises the applicable speed or speed threshold.
- **Lower:** Lowers the speed or threshold.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Repeat the same lane and curve while adjusting one item at a time, comparing path tracking, steering response, and smoothness together.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->

With metric mode off, web display, numeric entry and +/− use mph. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END UseLaneLineCurveSpeed -->

<!-- CARROT:SETTING:END UseLaneLineCurveSpeed -->
