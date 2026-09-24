<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# StoppingStartAccelx0.01(-50)

**Menu:** Driving \> Cruise & Gap \> Stop & Resume

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## StoppingStartAccelx0.01(-50)

`StoppingAccel`

Adjust the stop-entry acceleration threshold and stopping target. Only -100 to -50 is allowed; -50 means -0.50 m/s². More negative values request stronger deceleration. Existing stronger braking is retained, and soft hold uses the vehicle-specific hold acceleration. Changes apply within about one second, including while driving.

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="46d8f13736522d280c17dc3c106dd9f893d2c710aee4b2cffab3b3b319691c4c" semantic="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `-50`
- **Range:** `-100` ~ `-50`
- **Step:** `10`
- **Menu:** Driving \> Cruise & Gap \> Stop & Resume
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" reviewed-at="2026-09-24T23:56:47+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

**Raise it (less negative):** requests weaker deceleration and delays the ordinary acceleration-based handover to stopping.

**Lower it (more negative):** requests stronger deceleration and advances that handover, which can increase stopping impact. Existing stronger requests are retained; soft hold uses the vehicle-specific hold acceleration.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Changes apply within about one second, including while driving. Selecting a weaker target during an ongoing stop does not immediately reduce stronger output already reached.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

The stored value is multiplied by 0.01 to obtain m/s². Control also enforces the setting bounds. It does not directly apply to stock ACC longitudinal control; CANFD stop retry remains active without a separate setting. At low speed, time or distance alone does not trigger retry during deceleration; a sustained speed rebound or loss of deceleration is required. See the [stop and resume guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md#stop-resume).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->
