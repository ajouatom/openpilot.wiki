<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driver Monitoring Mode

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## Driver Monitoring Mode

`DriverMonitoringMode`

0: Standard; 1: Experimental. Experimental mode may violate applicable law. Use only for experiments in a controlled test environment; public-road legality and safety are not assured. With a camera, head-pose tolerance increases by 20%; sleep, eye closure and phone criteria remain unchanged. With a camera, new control or BT-button interactions restore up to two seconds of ordinary distraction allowance, and two seconds of confident forward attention gives 1.5x recovery. Strong alerts and sleep-related or phone distraction do not receive extra recovery. A missing, failed or stale camera automatically selects interaction monitoring with doubled response budgets, conditionally up to 2.4x. New moving vehicles trigger standard criteria for 10 seconds. Mode 0 is not worldwide certification. Reboot after changing.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="138fe9968ba689824df0c517742aba47c73c5af0b7a3f405aa1c69d7bd0ae3a9" semantic="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Standard (`0`)
- **Range:** Standard (`0`) ~ Experimental (testing only) (`1`)
- **Step:** `1`
- **Options:** `0` Standard, `1` Experimental (testing only)
- **Menu:** Vehicle & Hardware \> Driver Monitor
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END DriverMonitoringMode -->

<!-- CARROT:MANUAL:BEGIN DriverMonitoringMode -->
<!-- CARROT:REVIEW reviewed-for="dfcb5445fe3d3930a388df77024be45b50e453155576e072ecac6d2dd06b7039" reviewed-at="2026-09-28T07:45:02.969728+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Standard mode retains comma camera criteria and automatically uses interaction monitoring when camera monitoring is unavailable. Experimental mode conditionally relaxes head-pose and response criteria using control interactions and forward-attention evidence; a new moving vehicle selects standard criteria for ten seconds.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Experimental mode may violate applicable law; use only for experiments in a controlled test environment. Reboot the device after changing modes.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Pedal, steering, vehicle-button and Bluetooth-button activity is evidence of a response, not guaranteed wakefulness. Standard mode is not worldwide certification; see [timing, recovery conditions and limits](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/driver-monitoring.md).
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->
