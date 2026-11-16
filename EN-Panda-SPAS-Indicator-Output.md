<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_OUTPUT" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda/SPAS Indicator Output

**Menu:** Vehicle & Hardware \> Indicator Control \> Output Device

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Panda/SPAS Indicator Output

`CanfdBlinkerKick`

Sends common indicator requests through Panda using vehicle SPAS messages. Default off. Supported on IONIQ 5 PE, IONIQ 9 and Azera / Grandeur GN7 with camera-SCC CAN-FD. Automatic indication follows Automatic turn signals, Manual Lane-change Indicator, Manual Turn Indicator and model observation settings. Start, hold and completion use the same policy as USB2CAN and BT2CAN. Auto Blinker 0 disables automatic requests and retains explicit Bluetooth indicator buttons as single taps in D. Enabling applies on the next onroad start; disabling applies immediately. Updated Panda firmware is required. Enabling suspends USB2CAN/BT2CAN output and waits for outstanding external commands and exclusive ownership. CanfdBlinkerControl is disabled on the next onroad start. Physical lever operation ends automatic output. Automatic lamp feedback is isolated from steering requests, with verified physical lever input taking priority. Ending the common request stops SPAS output and restores the ECU default session. Residual lamp flashing depends on the vehicle. Existing saved output and common indication values are retained. The former model-only flash-count setting is retired. Select indication behavior through the common settings.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="76acbf0b3c5a5978439a6e06229cf7f1a393c9e704e0f5438a1550a7fcf5de35" semantic="ed7e95feae665e409cfd5c7a3f0063916a94420be1b03125d4272613290ecf20" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Output Device
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="ed7e95feae665e409cfd5c7a3f0063916a94420be1b03125d4272613290ecf20" reviewed-at="2026-11-16T21:50:11+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sends common indicator requests through Panda/SPAS on IONIQ 5 PE, IONIQ 9 and Azera / Grandeur GN7 with camera-SCC CAN-FD. Automatic indication, manual lane changes, manual turns and model observations follow the existing common settings, including hold and completion.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select Automatic turn signals and the required observation features, then restart onroad. Saved settings are retained. Automatic indication stays off at mode 0. The independent model flash-count setting is retired.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Updated Panda firmware is required. Enabling suspends USB2CAN/BT2CAN transmission and waits for outstanding commands and exclusive ownership. Verified physical lever input also ends TBT turn holds. Residual physical flashing after request completion depends on the vehicle.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
