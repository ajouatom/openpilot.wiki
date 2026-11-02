<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Automatic turn signals

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## Automatic turn signals

`AutoBlinkerControl`

0: Off (Bluetooth one-touch remains). 1: Hold Bluetooth signals started at or below 5 km/h until the turn completes; indicate from the ATC audioTurn cue through intersection stops until the vehicle turns and the steering returns near center. 2: Also indicate during actual ATC lane changes, excluding waiting. Same direction cancels a hold; opposite direction switches. Stock lever has priority. Requires a supported Jetson USB-CAN/B1 vehicle. ATC permits one retry after confirmed transmission without illumination. A confirmed straight passage using a valid TBT point and raw vehicle GPS cancels the indication. Uncertain location disables this location-based cancellation. TBT turns track the audioTurn distance and wheel-speed travel through 30m past the turn. After selected-side steering exceeds 30 degrees and heading rotates at least 20 degrees, wheel return within ±15 degrees at 1km/h or above immediately ends the hold. Pre-turn traffic-light waits remain held. A fresh next-turn cue is handed over at completion; after steering at least 30 degrees toward the turn, driver torque carrying the wheel across zero into the opposite direction cancels it. A TBT hold with confirmed transmission and illumination continues through a receiver driver\_override status. Immediate OEM lamp extinction is not guaranteed.

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="5b42804da7dc65f29fef2ef49e1ac175fe5cc7f4160d4c9288d97ca462f0d84a" semantic="cbcdd61f0c571ba3d3961fe742a7f71f426e36b40441d8422b5e61be50352bde" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="480ec37316b79acfbb759d2acb82d210bdfb7793769b866f678790c39d9c2ddd" reviewed-at="2026-11-02T13:17:25.956475+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Manages physical BT/ATC indicator requests and holds on supported vehicles. Existing mode meanings remain; model indication uses separate options.

TBT turns track the audioTurn distance and wheel-speed travel through 30m past the turn. After selected-side steering exceeds 30 degrees and heading rotates at least 20 degrees, wheel return within ±30 degrees at 1km/h or above immediately ends the hold. Pre-turn traffic-light waits remain held. A fresh next-turn cue is handed over at completion; opposite driver torque/angle with measured reverse rotation cancels. Immediate OEM lamp extinction is not guaranteed.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->
