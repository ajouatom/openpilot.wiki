<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic turn signals

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## Automatic turn signals

`AutoBlinkerControl`

0: Off (Bluetooth one-touch remains). 1: Hold Bluetooth signals started at or below 5 km/h until the turn completes; indicate from the ATC audioTurn cue through intersection stops until the vehicle turns and the steering returns near center. 2: Also indicate during actual ATC lane changes, excluding waiting. Same direction cancels a hold; opposite direction switches. Stock lever has priority. Requires a supported Jetson USB-CAN/B1 vehicle. ATC permits one retry after confirmed transmission without illumination. A confirmed straight passage using a valid TBT point and raw vehicle GPS cancels the indication. Uncertain location disables this location-based cancellation. TBT turns use the distance at audioTurn plus wheel-speed travel to hold through 30m past the turn. Consecutive same-direction turns can continue the hold. Opposite driver torque/angle plus measured reverse rotation cancels; steering angle crossing zero alone does not.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="e29f9a2eeb1a3985f8f6fe2d5c63e95f9a1bff09aeb27f5a57616f64387db2cc" semantic="baacce384e9f9b69d160e0f1a0ab2a0526806fd4565ff717a5cc40da9fcfe9fb" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="baacce384e9f9b69d160e0f1a0ab2a0526806fd4565ff717a5cc40da9fcfe9fb" reviewed-at="2026-11-01T02:30:35.280769+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Manages physical BT/ATC indicator requests and holds on supported vehicles. Existing mode meanings remain; model indication uses separate options.

TBT turns use the distance at audioTurn and subsequent travel to track through 30m past the turn. Opposite driver torque/angle with measured reverse heading cancels; crossing steering zero alone does not.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->
