<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="ModelTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ModelTurnSpeed time(0)x0.1sec

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN ModelTurnSpeedFactor -->
<a id="ModelTurnSpeedFactor"></a>

## ModelTurnSpeed time(0)x0.1sec

`ModelTurnSpeedFactor`

future model speed

<!-- CARROT:AUTO:BEGIN ModelTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="7fb86a4cf05c14b4477e8110816433e0cfec39b5148447d77f9847bf9e3f243c" semantic="d71659e0483181560c8151ee3511ef6e7ec3022976683300e9537705f4caafeb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0`
- **Range:** `0` ~ `80`
- **Step:** `10`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelTurnSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN ModelTurnSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="d71659e0483181560c8151ee3511ef6e7ec3022976683300e9537705f4caafeb" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

future model speed.

- **Higher:** Uses model speed farther into the predicted future.
- **Lower:** Uses prediction closer to the present.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust one item at a time on the same curve and route-guidance condition, comparing the target before entry and the speed through the curve.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModelTurnSpeedFactor -->

<!-- CARROT:SETTING:END ModelTurnSpeedFactor -->
