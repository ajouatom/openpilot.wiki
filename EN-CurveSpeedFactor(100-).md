<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CURVE" param="AutoCurveSpeedFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CurveSpeedFactor(100%)

**Menu:** Driving \> Speed & Decel \> Curve & Turn

---

<!-- CARROT:SETTING:BEGIN AutoCurveSpeedFactor -->
<a id="AutoCurveSpeedFactor"></a>

## CurveSpeedFactor(100%)

`AutoCurveSpeedFactor`

Higher values lower the lateral-acceleration budget and curve target speed. Slowing starts according to the distance to the curve.

<!-- CARROT:AUTO:BEGIN AutoCurveSpeedFactor -->
<!-- CARROT:AUTO:SOURCE facts="6a40e20d0d3b6186bff96606a8e0d429467a99c243be5724a78643dcd3b65016" semantic="93b019e883847557a9ef42b96bfac26369726ea7c3b0b3c5155e8e10658ac930" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100%`
- **Range:** `50%` ~ `300%`
- **Step:** `5`
- **Display unit:** `%`
- **Menu:** Driving \> Speed & Decel \> Curve & Turn
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoCurveSpeedFactor -->

<!-- CARROT:MANUAL:BEGIN AutoCurveSpeedFactor -->
<!-- CARROT:REVIEW reviewed-for="30f801b3dfeef255b922534ecdb158ea57b0924623b145540608834b1f519cfd" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Higher value: slow curve speed.

- **Higher:** Produces a lower calculated curve target speed.
- **Lower:** Reduces curve deceleration.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Adjust one item at a time on the same curve and route-guidance condition, comparing the target before entry and the speed through the curve.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoCurveSpeedFactor -->

<!-- CARROT:SETTING:END AutoCurveSpeedFactor -->
