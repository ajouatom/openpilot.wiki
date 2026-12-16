<!-- CARROT:GENERATED schema="1" locale="en" group="ATC_GENERAL" param="AutoTurnControlRightLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Right lane-change distance before a turn (m)

**Menu:** ATC · Auto Turn \> General ATC

---

<!-- CARROT:SETTING:BEGIN AutoTurnControlRightLaneChange -->
<a id="AutoTurnControlRightLaneChange"></a>

## Right lane-change distance before a turn (m)

`AutoTurnControlRightLaneChange`

0 m: Off ATC 1 or 2, before a right turn or right fork. Motorways and expressways: Set distance Other or unknown roads: Up to 500 m Lane changes require a start speed of at least 30 km/h and safety checks. Signals follow their own settings.

<!-- CARROT:AUTO:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="c770dd53b49c829814e313a44d35c44330c3689268690ae14f896807c418acee" semantic="3a3551b1dd35fcad6ebc49edb3446726db8eb12dd9172625658da4c778654e50" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0m`
- **Range:** `0m` ~ `2000m`
- **Step:** `50`
- **Display unit:** `m`
- **Menu:** ATC · Auto Turn \> General ATC
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControlRightLaneChange -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControlRightLaneChange -->
<!-- CARROT:REVIEW reviewed-for="c7837f43c48a0b5200b4346241f2335323cffcce3eff5cbf9e02db29380b7032" reviewed-at="2026-11-22T05:36:23.245048+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Zero metres disables the add-on. Higher values check conditions farther before a right turn or fork. Fresh navigation explicitly identifying a motorway or expressway uses the selected distance; local roads, unknown road class or expired information use the smaller of the setting and 500m.

At 10km/h or above, checks the right lane/edge, valid BSD and current/projected three-second front gaps. Signals started below 30km/h remain indication-only until they end. An admitted ATC request started at or above 30km/h also passes its physical lamp feedback through ordinary lane-change admission with native Kick. Display-only signals and remaining flashes after cancellation do not initiate automatic steering.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Select 2000m for 500m on local roads and 2000m on highways. Existing stored values are preserved, so a 400m setting remains 400m on both road types. The former ON value migrates to 250m at restart.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Lane count alone does not identify a highway. The existing four-second start wait remains; driver intervention or failed front-gap/BSD conditions cancel waiting, so no minimum flash count is guaranteed. Requires AutoBlinkerControl=2, LaneChangeNeedTorque=0 and a USB2CAN, BLE or Panda/SPAS setup with verified protocol and fresh reception.

With metric mode off, web display, numeric entry and +/− use mi. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoTurnControlRightLaneChange -->

<!-- CARROT:SETTING:END AutoTurnControlRightLaneChange -->
