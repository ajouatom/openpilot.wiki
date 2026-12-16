<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_DM" param="DriverMonitoringMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Driver Monitoring Mode

**Menu:** Vehicle & Hardware \> Driver Monitor

---

<!-- CARROT:SETTING:BEGIN DriverMonitoringMode -->
<a id="DriverMonitoringMode"></a>

## Driver Monitoring Mode

`DriverMonitoringMode`

0: Standard monitoring 1: Experimental (may delay drowsiness and phone alerts) Mode 1 may violate local laws. Controlled testing only.

<!-- CARROT:AUTO:BEGIN DriverMonitoringMode -->
<!-- CARROT:AUTO:SOURCE facts="b8d7ada1ae07c18130bce70cf7dc99b2acfbada83c8c216b4c6bd601ddc1cad2" semantic="5de3ef60f6c891ab75c60bb70bb50ce220f4ce7766b4f81583f19a0caf8f79c4" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="71597058dbc3a5673ec5c3fa80f182b7386309654371ebfdfcbf577dd83a765d" reviewed-at="2026-09-28T23:46:27.802775+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Standard mode retains comma behavior with a healthy camera and uses separate interaction timing when camera monitoring is unavailable. Experimental mode extends timing on an observed empty road, defers camera warnings after driver/BT input, and resets monitoring with confident forward attention.

Original STEER_TOUCH_2AF wheel touch on Hyundai/Kia/Genesis CAN-FD, validated for layout, checksum, counter and freshness without a vehicle-name whitelist, maintains the interaction timer while held when camera monitoring is unavailable. With a healthy camera, experimental mode counts only new contact after a valid release; holding or reconnecting does not repeatedly renew grace. Healthy-camera standard mode stays stock, and touch cannot clear terminal warnings.
Camera absence, startup preparation or failure silently selects interaction monitoring; two continuous seconds of healthy required inputs restore camera monitoring. Driver-unresponsive warnings and monitoring-process and vehicle-communication fault detection remain active.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use experimental mode only in controlled tests. Mode changes apply live at roughly half-second intervals without rebooting, preserving accumulated monitoring time, warning counts and lockout. Previous interaction grace and the forward-attention streak end. Only moving traffic appearing after an absence starts 20 seconds of standard monitoring. Additional or continuously observed vehicles do not extend it; experimental monitoring then resumes, without the empty-road bonus while traffic remains. A healthy camera uses stock detection and input handling during the hold, suspending experimental grace and special forward-attention resets. Previous grace ends; all observations must clear beyond their two-second retention before another appearance can trigger a hold.

In both modes with or without a camera, one continuous second of valid Park, standstill and disengaged status resets accumulated warnings and lockout. This exception also applies to standard mode; zero speed or engagement OFF/ON alone cannot release it, and re-engagement is manual.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Interaction grace also delays sleep, eye-closure and phone warnings; it does not guarantee wakefulness or legal compliance. See [four-mode timing, grace, resets and terminal limits](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/driver-monitoring.md).
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END DriverMonitoringMode -->

<!-- CARROT:SETTING:END DriverMonitoringMode -->
