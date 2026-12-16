<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_AUTO" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic turn signals

**Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## Automatic turn signals

`AutoBlinkerControl`

0: Off (Bluetooth one-touch still works) 1: Hold low-speed Bluetooth and ATC signals through turns 2: Mode 1 plus ATC lane changes Requires supported hardware. Stalk takes priority. CANCEL stops automatic requests.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="21e537befa83750246b36f4fd8ec749ad1ade0e8ee9f68b45355930b96eb2dbf" semantic="fb5870fc72c510c38b1463d92dfd928fba6075a1d53de05fb4047f997df271dd" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="e0ecb85fea532699add33a42e471543aa382c66610e9e449e5e3a74c0de08b3e" reviewed-at="2026-11-29T08:09:01.532886+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Manages physical BT/ATC indicator requests and holds on supported vehicles.

After confirmed turn entry, wheel return within ±20 degrees while moving completes the TBT turn. Travel beyond the turn point also supplies completion criteria. After steering at least 30 degrees toward the turn, opposite driver torque crossing zero into the opposite direction cancels it.

A TBT hold with confirmed transmission and illumination continues through receiver driver_override until completion. A missing initial transmission acknowledgement prevents hold activation. A fresh next-turn cue is handed over at completion.

Cruise CANCEL stops automatic indicator requests and releases an automatic hold. Parking maneuvers no longer trigger an indication until SET/RES or +/− clears the cruise cancel state. The stock lever and explicit Bluetooth indicator buttons remain available.

Enabling CanfdBlinkerKick suspends USB2CAN and BT2CAN indicator output. The saved automatic-control preference is retained, and external output becomes available after Kick is disabled and normal connection and ownership checks pass.
Supported Panda/SPAS output uses this common setting for indication start, hold and completion. Select the output under Vehicle & Hardware > Indicator Control. A verified physical lever operation on Panda/SPAS ends automatic holds.

There is no model-name allowlist: USB, BLE and Panda/SPAS use the common policy when their protocol and fresh reception are verified. Matching IDs alone is insufficient; CANCEL and existing speed, lane and driver-priority conditions remain.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->
