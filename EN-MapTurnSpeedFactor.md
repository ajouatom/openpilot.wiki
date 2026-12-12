<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="MapTurnSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MapTurnSpeedFactor

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN MapTurnSpeedFactor -->
<a id="MapTurnSpeedFactor"></a>

## MapTurnSpeedFactor

`MapTurnSpeedFactor`

Lower values reduce the navigation route-turn target speed. Route turns preview lower limits about five seconds ahead at current speed while retaining the current curve limit. Small isolated kinks are checked against surrounding geometry, and past curve limits release on the following straight. Available valid route length bounds the preview. This lead does not apply to cameras, bumps or stock CAN curves.

<!-- CARROT:AUTO:BEGIN MapTurnSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="1d94e51ef6078fc35bdaf5b51b5c546fc26f1d835b39072944816a6f3d589271" semantic="67831044e3e49c1817569e516ed4f7aa5e09ba9ac01556d15d48ed63511a12d1" review="current" -->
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
<!-- CARROT:REVIEW reviewed-for="adae009838c1517539eba619be16631d70958a9c2e3685965c70b677c48994be" reviewed-at="2026-12-12T12:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The smaller the value, the more the speed will decrease along the route.

- **Higher:** Reduces route-turn deceleration.
- **Lower:** Increases route-based deceleration.
Route-turn braking uses the remaining distance and the difference between current and target speed. Larger speed reductions reserve up to two seconds for control response; that extra allowance vanishes when current speed reaches the target. It no longer copies a low speed from a fixed five-second lookahead, and there is no separate time setting. This calculation applies only to route-turn candidates, not camera, bump or stock CAN curve calculations.

Small isolated kinks are checked against heading changes over a wider route section, while sustained curves, S-bends and U-turns are distinguished separately. The speed table uses remaining distance and the navigation deceleration rate. Past curve limits are not retained on the following straight; without another constraint, the existing longitudinal controller can accelerate toward the set speed. This cannot identify every map error.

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
