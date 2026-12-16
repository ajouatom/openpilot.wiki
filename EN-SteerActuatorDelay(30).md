<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="SteerActuatorDelay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# SteerActuatorDelay(30)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN SteerActuatorDelay -->
<a id="SteerActuatorDelay"></a>

## SteerActuatorDelay(30)

`SteerActuatorDelay`

0: Learn automatically (LiveDelay) 30: 0.30 s Higher values start steering earlier.

<!-- CARROT:AUTO:BEGIN SteerActuatorDelay -->
<!-- CARROT:AUTO:SOURCE facts="828ced2dc2ce1efc2b7e4c8798605d0327ad82ed8caa3517e58206bfbd045882" semantic="eb767a3a4cba0618d9702938dbc4938c5271ee0297e1e2d046d948e7acac206f" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `30`
- **Range:** `0` ~ `300`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SteerActuatorDelay -->

<!-- CARROT:MANUAL:BEGIN SteerActuatorDelay -->
<!-- CARROT:REVIEW reviewed-for="d72d913592441b3ae02dcad9b3d9db17842df189841f5d0a1eabaeac094725c6" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Steering Delay Value — Higher values steer earlier. 0 means Live Delay.

- **Higher:** Assumes more steering delay and requests steering earlier.
- **Lower:** Reduces steering lead compensation.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use small, one-at-a-time changes on the same straight and gentle curve, checking delay, oscillation, and recovery after driver input.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> `0` uses the live estimated steering delay instead of a fixed value.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END SteerActuatorDelay -->

<!-- CARROT:SETTING:END SteerActuatorDelay -->
