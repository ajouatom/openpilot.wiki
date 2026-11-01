<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Manual lane-change indicator (trial)

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## Manual lane-change indicator (trial)

`ManualLaneChangeIndicator`

At 30km/h or above, same-direction steering is confirmed for 0.15s. Release or brief countersteer does not erase continued boundary approach: recent intent is retained for up to 1.5s. Approach stopping for over 0.3s, retreat exceeding 0.15m or a four-second episode limit cancels tracking. On the left, fresh OEM white-line classification excludes centre lines; yellow, unknown or stale classifications block requests. On the right, road-edge clearance beyond the approached boundary must be at least 2.5m both nearby and ahead. Outer-line probability, adjacent lane width and road-edge standard deviation are not admission conditions. A wide shoulder can also pass the distance condition. Independent of ATC and the 250m option; never requests automatic steering. Default OFF; Ioniq 5 PE with Jetson USB2CAN and AutoBlinkerControl 1 or 2 only. New requests need three seconds and one second of lamp extinction; steering-feedback isolation remains at least 12 seconds. Detection does not guarantee a real lane or safe gap. Revised behavior needs physical validation.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="46bfa06bb324494912cad09fb3a771f919b1efa8a33aeaa0e46b30bb7dc40011" semantic="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="bb3f25d651a76c2b209a2a4982885284e464f0ec134def6f69c11a469a237227" reviewed-at="2026-11-01T00:32:36.730780+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

After 0.15s of same-direction driver steering, release or brief countersteer retains recent intent for up to 1.5s while boundary approach continues. Stopped approach, retreat or invalid inputs cancel it. On the left, fresh OEM white-line classification excludes centre lines; yellow, unknown or stale classifications block requests. On the right, road-edge clearance beyond the approached boundary must be at least 2.5m both nearby and ahead. Outer-line probability, adjacent lane width and road-edge standard deviation are not admission conditions. A wide shoulder can also pass the distance condition.

Independent of ATC and the 250m option; never requests automatic steering. Existing vehicle/hardware support is unchanged. Off stops new requests.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

The driver steers the maneuver. This indicator does not request automatic lane-change steering. Matching lamp feedback and synthesized stalk counts remain excluded for at least 12 seconds and until lamp extinction is confirmed.
A new request requires at least three seconds since the previous request, one continuous second of valid lamp extinction, and fresh driver steering/boundary approach conditions. It does not repeat every three seconds. A quick opposite request retains the previous direction’s automatic-steering feedback isolation.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Disabling may leave an already requested OEM one-touch sequence flashing. Physical lamps and real crossing detection are not yet validated. The feature does not assess rear traffic or a safe gap.

With this option enabled on supported vehicles, a separate observer logs recent steering, boundary approach, hypothetical indication, retreat and tracking failures at most once per second. The observer never requests lamps or steering; observer predictions do not replace the actual indication gates. Its 0.9 m half-width is a diagnostic assumption, not measured tire contact or confirmed lane-change intent.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
