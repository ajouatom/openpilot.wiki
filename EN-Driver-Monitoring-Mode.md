<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driver Monitoring Mode

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## Driver Monitoring Mode

`DriverMonitoringMode`

0: Standard; 1: Experimental. Experimental mode may violate law; use only in controlled tests. Without a camera, base alerts are 15/30/45 seconds; experimental mode uses 30/60/90 on a verified empty straight road. Confirmed new moving traffic removes the extra multiplier for 20 seconds. Camera mode 0 retains comma behavior. Camera mode 1 uses 10/16/26 seconds, or 20/32/52 on an empty road, with 20% wider head-pose tolerance. Driver/BT input resets monitoring and defers camera warnings for 45 or 90 seconds before camera monitoring starts. This also delays sleep, eye-closure and phone warnings. Two seconds of confident forward attention resets camera monitoring. Input cannot clear terminal alerts or lockout. Camera faults automatically select interaction monitoring. Mode 0 is not legal certification. Reboot after changing.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="6d9d4912cc61821a51194f71c0bff303d02d7d36295d20034df175906a10875d" semantic="a9f54c80c1cb9bc04727cf9baf77493017991d73e48c7565060d5b525db579fe" review="needs_review" -->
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
