<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="MapTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MapTurnSpeedFactor

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN MapTurnSpeedFactor -->
<a id="MapTurnSpeedFactor"></a>

## MapTurnSpeedFactor

`MapTurnSpeedFactor`

Lower values reduce target speed for route turns. Slowing resumes when the accelerator is released.

<!-- CARROT:AUTO:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="db79bd6c126481757ca41a7309519cd438447b8b3579f81e79f2351174ae54a7" semantic="15ff10423f53d125148acd64b1ffcdbe6578820d7f59d4205c3fe2df099564a5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `300%`
- **Step:** `10`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MapTurnSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="d107261928a008ccfa3e4a8ef7efb675fe196295907e52b801514adcc389fdea" reviewed-at="2026-12-13T10:48:43+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The smaller the value, the more the speed will decrease along the route.

- **Higher:** Reduces route-turn deceleration.
- **Lower:** Increases route-based deceleration.
Route-turn braking uses the remaining distance and the difference between current and target speed. Large speed reductions allow up to two extra seconds beyond the original two seconds. This extra lead tapers near the bend to keep the low-speed hold from extending upstream. The allowance drops to zero at the target speed. It no longer copies a low speed from a fixed five-second lookahead, and there is no separate time setting. This calculation applies only to route-turn candidates, not camera, bump or stock CAN curve calculations.

Small isolated kinks are checked against heading changes over a wider route section, while sustained curves, S-bends and U-turns are distinguished separately. The speed table uses remaining distance and the navigation deceleration rate. Past curve limits are not retained on the following straight; without another constraint, the existing longitudinal controller can accelerate toward the set speed. This cannot identify every map error.

Compact sharp turns also use a shorter geometry window. For route turns, holding the accelerator overrides the limit; releasing it resumes the current route ceiling.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust one item at a time on the same curve and route-guidance condition, comparing the target before entry and the speed through the curve.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> This applies only when route-based turn information is connected.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END MapTurnSpeedFactor -->

<!-- CARROT:SETTING:END MapTurnSpeedFactor -->
