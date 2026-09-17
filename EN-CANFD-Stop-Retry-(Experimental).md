<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD Stop Retry (Experimental)

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD Stop Retry (Experimental)

`CanfdStopRetry`

Default OFF. Experimental stopping for Hyundai/Kia CANFD with openpilot longitudinal control. OFF retains existing stopping; ON sends stock-like stop requests and retries with deceleration if motion persists. Complete stopping is not validated across vehicles. Changes apply during driving within about 0.5 seconds, switching the stop-request method.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="7394f34b2a9068eda4fbd9efa956baa27c2ab1ac15d325769c69f2bd5ff74f0f" semantic="77cf8f06b67cf9a1eafcc5931a60f58b46aa99ea881e20636fc89e2f5a6623e4" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="77cf8f06b67cf9a1eafcc5931a60f58b46aa99ea881e20636fc89e2f5a6623e4" reviewed-at="2026-09-17T10:04:52.087822+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies to Hyundai/Kia CANFD with openpilot longitudinal control. OFF retains existing stopping; ON sends zero aReq during low-speed stop requests and, if motion persists, releases StopReq, requests deceleration, then reasserts once.

If motion persists after the retry, negative acceleration requests continue without repeated toggling. When enabled, InfoDisplay and byte7 are zero, and stop requests use a fixed experimental lower band rather than copying stock SCC.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Changes apply during driving within about 0.5 seconds without rebooting. Switching ON/OFF resets retry state; an unchanged setting preserves an ongoing retry.

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Complete stopping and collision prevention have not been established across vehicles. Validate in a controlled area where you can brake directly. Switching while stopped also changes the requests; switch OFF to restore the previous method at the next settings refresh.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Fixed stopping acceleration remains in use; this setting changes stop requests at the CAN output stage. See the [stopping control guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md).
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
