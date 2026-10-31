<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANECHANGE" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Manual lane-change indicator (trial)

**Menu:** Driving \> Steering \> Lane Change (Auto Turn)

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## Manual lane-change indicator (trial)

`ManualLaneChangeIndicator`

Requests a one-touch indicator when the driver steers toward a lane boundary. Its feedback is excluded from automatic lane-change requests. Requires at least 30km/h, same-direction driver steering and continuous boundary approach. Independent of ATC settings/preparation; tracks the crossed boundary for at most one second after its last confident observation. Does not overlap an executing automatic lane change or another indicator request. Default OFF. Ioniq 5 PE with Jetson USB2CAN and AutoBlinkerControl 1 or 2 only. Physical lamp validation is pending. A new request requires three seconds since the last request, one second of continuous lamp extinction and fresh steering/approach conditions. Feedback isolation from automatic steering remains at least 12 seconds.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="ade3ed98418719129571d2575d65487fcfca440e8fddd99474a23b64d57edae9" semantic="d55612c9bb6b541e4a40b8c68b7f7a69b822d85c55649674f9013d00b553118a" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Steering \> Lane Change (Auto Turn)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="d55612c9bb6b541e4a40b8c68b7f7a69b822d85c55649674f9013d00b553118a" reviewed-at="2026-10-31T02:32:43+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On requests one existing indicator tap when sustained driver steering and reliable movement of both lane boundaries indicate a manual crossing. It is limited to the Ioniq 5 PE Jetson USB2CAN path with AutoBlinkerControl 1 or 2; SPAS is excluded. ATC preparation does not block detection, while an executing automatic lane change or another indicator request takes precedence. Off prevents new requests.

This option is independent of ATC and the 250m option; it can be used with both disabled.
The crossed boundary must have been confidently observed within one second; continuous motion of both boundaries is still required. Gaps, boundary jumps and opposing steering discard the candidate.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

The driver steers the maneuver. This indicator does not request automatic lane-change steering. Matching lamp feedback and synthesized stalk counts remain excluded for at least 12 seconds and until lamp extinction is confirmed.
A new request requires at least three seconds since the previous request, one continuous second of valid lamp extinction, and fresh driver steering/boundary approach conditions. It does not repeat every three seconds. A quick opposite request retains the previous direction’s automatic-steering feedback isolation.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Disabling may leave an already requested OEM one-touch sequence flashing. Physical lamps and real crossing detection are not yet validated. The feature does not assess rear traffic or a safe gap.

With this option enabled on supported vehicles, a separate observer logs recent steering, boundary approach, hypothetical indication, retreat and tracking failures at most once per second. The observer never requests lamps or steering; existing indication remains unchanged. Its 0.9 m half-width is a diagnostic assumption, not measured tire contact or confirmed lane-change intent.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
