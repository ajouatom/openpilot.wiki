<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD Stop Retry (Experimental)

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD Stop Retry (Experimental)

`CanfdStopRetry`

Default OFF. Experimental stopping for Hyundai/Kia CANFD with openpilot longitudinal control. OFF retains existing stopping; ON sends stock-like stop requests and retries with deceleration if motion persists. Complete stopping is not validated across vehicles. Reboot the device after changing.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="83ddd35a54445a88f1e4f0d4e42a6b2e9ec74dd594c04e8efadc63603cd2bb11" semantic="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" reviewed-at="2026-09-17T01:25:07.628728+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies to Hyundai/Kia CANFD with openpilot longitudinal control. OFF retains existing stopping; ON sends zero aReq during low-speed stop requests and, if motion persists, releases StopReq, requests deceleration, then reasserts once.

If motion persists after the retry, negative acceleration requests continue without repeated toggling. When enabled, InfoDisplay and byte7 are zero, and stop requests use a fixed experimental lower band rather than copying stock SCC.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Reboot the device after changing this setting. It is applied at controller startup so editing it during a drive does not switch stopping methods.

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Complete stopping and collision prevention have not been established across vehicles. Validate in a controlled area where you can brake directly; switch OFF and reboot to restore the previous method.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Fixed stopping acceleration remains in use; this setting changes stop requests at the CAN output stage. See the [stopping control guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md).
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
