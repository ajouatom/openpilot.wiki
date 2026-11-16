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
<!-- CARROT:AUTO:SOURCE facts="76acbf0b3c5a5978439a6e06229cf7f1a393c9e704e0f5438a1550a7fcf5de35" semantic="ed7e95feae665e409cfd5c7a3f0063916a94420be1b03125d4272613290ecf20" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Output Device
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On supported camera-SCC CAN-FD IONIQ 5 PE, IONIQ 9 and Grandeur GN7 vehicles, this lights the indicator for manual lane crossings and selected model lane changes. Enabling it suspends USB2CAN and BT2CAN output on every car, and Kick waits for exclusive ownership and expiration of external commands.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Apply updated Panda firmware and start a new onroad session to enable native output. Switching off applies immediately. Automatic lamp feedback remains isolated for at least 12 s after its last record and until both lamps stay off for 1 s. After external output ends and Kick holds exclusive ownership, a verified new physical lever operation immediately reaches normal lane-change admission during this interval and stops Kick output. Lane, blind-spot, speed and steering-confirmation checks still apply. Missing or stale lever data keeps lamp-only feedback isolated during this interval.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
