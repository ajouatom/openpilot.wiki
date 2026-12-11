<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS Indicator Output

**Menu:** Vehicle & Hardware \> Indicator Control \> Output Device

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS Indicator Output

`CanfdBlinkerKick`

Sends common indicator requests through Panda using vehicle SPAS messages. Default off. Supported on camera-SCC CAN-FD with ECAN SPAS 0x165 (24 bytes), 0x16A (32 bytes) and stalk 0x3C1 or 0x417 (8 bytes each), without a model-name restriction. Automatic indication follows Automatic turn signals, Manual Lane-change Indicator, Manual Turn Indicator and model observation settings. Start, hold and completion use the same policy as USB2CAN and BT2CAN. Auto Blinker 0 disables automatic requests and retains explicit Bluetooth indicator buttons as single taps in D. Enabling applies on the next onroad start; disabling applies immediately. Updated Panda firmware is required. Enabling suspends USB2CAN/BT2CAN output and waits for outstanding external commands and exclusive ownership. The legacy SPAS output and parked trials are removed. A legacy-only selection does not automatically switch to this output or USB2CAN/BT2CAN. On a supported vehicle, explicitly enable this output and restart to clear the retired selection. Physical lever operation ends automatic output. Automatic lamp feedback is isolated from steering requests, with verified physical lever input taking priority. Ending the common request stops SPAS output and restores the ECU default session. Residual lamp flashing depends on the vehicle. Existing saved output and common indication values are retained. The former model-only flash-count setting is retired. Select indication behavior through the common settings. For manual lane changes and turns, normal completion waits for a minimum of two seconds from the first Panda/SPAS transmission request. Physical lever input, cancellation and input or lane errors end the request immediately. Actual flash count depends on the vehicle. Before a new request, requires ten CRC-valid advancing stock SPAS frames and a fresh neutral stalk. Stalk reception remains required while the ECU is temporarily silenced. Matching CAN IDs alone does not establish compatibility. A valid explicit Bluetooth indicator tap enters ordinary lane-change admission once its matching physical lamp is on. Starting requires at least 30 km/h, active lateral control and the existing lane, blind-spot and steering-confirmation conditions. Model observation and automatic manual-turn indications do not become lane-change requests. Residual flashes after the request ends or the remote disconnects cannot start a new lane change. With Panda/SPAS, a BT tap normally ends after three observed lamp on/off cycles. A same-direction lane change started by that request keeps its indicator through starting and finishing; an early completion still finishes three flashes. Lever input, invalid inputs and remote disconnection take priority; losing lateral control, cancellation or opposite steering during the change ends the output immediately. Missing or stuck lamp phase is bounded to four seconds, and a continuing lane-change state to fifteen seconds. Extending indication does not create a new lane-change request. Panda/SPAS also supports the ECAN 0x417 (8-byte) lever input identified in Carnival logs. It selects one observed lever protocol at startup, preferring 0x3C1 when both are present. The selected input must have a valid checksum, fresh reception and an established neutral state; lamp status 0x413 is not a substitute for driver input. Restart after updating and verify physical indication on the vehicle.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="046c6cc3180cf677abb34048190fc921ddcfa05d9251a78f8b34658168620cd7" semantic="6fbcc4c38b9d02fecb3b6e2c15ebb78283907e078f3e6950febbcd4d281baaa6" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Output Device
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="6fbcc4c38b9d02fecb3b6e2c15ebb78283907e078f3e6950febbcd4d281baaa6" reviewed-at="2026-12-11T10:59:30.134522+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sends common indicator requests through Panda/SPAS on camera-SCC CAN-FD with verified SPAS and stalk protocols. Automatic indication, manual lane changes, manual turns and model observations follow the existing common settings, including hold and completion.

Panda/SPAS manual lane changes and turns delay normal completion until two seconds after the first transmission request. While transmission is preparing, normal completion can wait up to two seconds from observation start. Lever input, cancellation, disabling the feature, opposite lamps and input or lane errors end the request immediately. Actual flash count requires vehicle verification.

There is no model-name allowlist: USB, BLE and Panda/SPAS use the common policy when their protocol and fresh reception are verified. Matching IDs alone is insufficient; CANCEL and existing speed, lane and driver-priority conditions remain. Requires ECAN 0x165 (24 bytes), 0x16A (32 bytes) and stalk 0x3C1 or 0x417 (8 bytes each). Before a new request, requires ten CRC-valid advancing stock SPAS frames and a fresh neutral stalk; stalk reception remains required while the ECU is temporarily silenced.
A valid explicit Bluetooth indicator tap enters ordinary lane-change admission once its matching physical lamp is on. Starting requires at least 30 km/h, active lateral control and the existing lane, blind-spot and steering-confirmation conditions. Model observation and automatic manual-turn indications do not become lane-change requests. Residual flashes after the request ends or the remote disconnects cannot start a new lane change.

With Panda/SPAS, a BT tap normally ends after three observed lamp on/off cycles. A same-direction lane change started by that request keeps its indicator through starting and finishing; an early completion still finishes three flashes. Lever input, invalid inputs and remote disconnection take priority; losing lateral control, cancellation or opposite steering during the change ends the output immediately. Missing or stuck lamp phase is bounded to four seconds, and a continuing lane-change state to fifteen seconds. Extending indication does not create a new lane-change request.

Panda/SPAS also supports the ECAN 0x417 (8-byte) lever input identified in Carnival logs. It selects one observed lever protocol at startup, preferring 0x3C1 when both are present. The selected input must have a valid checksum, fresh reception and an established neutral state; lamp status 0x413 is not a substitute for driver input. Restart after updating and verify physical indication on the vehicle.

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select Automatic turn signals and the required observation features, then restart onroad. Saved settings are retained. Automatic indication stays off at mode 0. The independent model flash-count setting is retired.
The legacy SPAS output and parked-test menus are removed. A legacy-only selection does not automatically enable Panda/SPAS or fall back to USB2CAN/BT2CAN. On a supported vehicle, explicitly enable Panda/SPAS Indicator Output and restart to clear the retired selection. Existing Panda/SPAS output and send-mode values are retained.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Updated Panda firmware is required. Enabling suspends USB2CAN/BT2CAN transmission and waits for outstanding commands and exclusive ownership. Verified physical lever input also ends TBT turn holds. Residual physical flashing after request completion depends on the vehicle.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
