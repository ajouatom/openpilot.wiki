<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD Stop Retry (Experimental)

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD Stop Retry (Experimental)

`CanfdStopRetry`

Default OFF. Experimental stopping for Hyundai/Kia CANFD with openpilot longitudinal control. ON anticipates low-speed stops in normal ACC and gradually moves the preceding acceleration output toward -0.50 m/s² when requesting a stop. Soft hold sends negative requests first; persistent motion triggers deceleration and one retry. Complete stopping is not validated across vehicles. Changes apply during driving within about 0.5 seconds; OFF retains the previous method.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="d460e81af16735c9d319ab1858e5942a3e59e8dc5610a9d0b21a5502f83bc2a6" semantic="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" reviewed-at="2026-09-23T01:13:13Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Applies to Hyundai/Kia CANFD with openpilot longitudinal control; OFF retains the previous method. ON anticipates low-speed stop intent in normal ACC and enters stopping when actual acceleration reaches -0.50 m/s² or above.

Stationary soft hold first requests negative aReq, then asserts StopReq after two transmitted frames with aReqValue at or below -0.50 m/s². Preparation while braking is allowed only for an armed soft hold with every speed input at or below 0.10 m/s.

When StopReq becomes active, both aReq fields start from the preceding aReqValue output and gradually approach -0.50 m/s². A -0.30 request becomes more negative; a -1.00 request becomes less negative. Positive starting requests are clamped to zero.

InfoDisplay and byte7 are zero and Lower uses the fixed experimental value 0.20. Persistent motion triggers deceleration and one retry, again continuing from the preceding output; further motion retains negative requests without repeated toggling.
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

Normal ACC anticipates planned stop intent by up to one second without changing the acceleration plan or blended-mode stop intent. Convergence follows the vehicle stopping rate and jerk limits without passing the target. Soft-hold preparation time also depends on jerk limiting. See the [stopping control guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md).
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
