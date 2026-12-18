<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_AUTO" param="ManualLaneChangeIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Manual lane-change indicator (trial)

**Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication

---

<!-- CARROT:SETTING:BEGIN ManualLaneChangeIndicator -->
<a id="ManualLaneChangeIndicator"></a>

## Manual lane-change indicator (trial)

`ManualLaneChangeIndicator`

Signal only when steering toward a lane line at 5 km/h or more. May also trigger near the centerline or road edge.

<!-- CARROT:AUTO:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:AUTO:SOURCE facts="ad9ddea88b631d0d732eee8044330c87e3022cc71527c7090456d47c4770251b" semantic="d1a5cd600fad9a64d3fa5fc802517e9ca9fae2bee17119fe90500de940b36c25" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ManualLaneChangeIndicator -->

<!-- CARROT:MANUAL:BEGIN ManualLaneChangeIndicator -->
<!-- CARROT:REVIEW reviewed-for="f91b1cd9cd447f87149cf31b1981a8323638db8d66ec03e2465214525366d8cb" reviewed-at="2026-12-18T03:23:26.074304+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When enabled, observes driver steering and boundary approach to request an indicator. Disabling it stops this manual lane detector; manual turns and ATC keep their separate settings.

A right manual lane-change signal cannot start if any of three estimated gaps from the right lane line to the road edge is missing or below 2.5 m. The detector checks again during a continuing approach. This check does not end an active signal or apply to manual right turns. The 5km/h minimum, driver intent, measured boundary approach, valid lane width, continuity and recent target-line confidence remain required. It never requests automatic steering. After a boundary attempt ends within two seconds, an independently confirmed same-side manual turn can create a new request; a fresh opposite boundary approach can rearm after one continuous dark second. Driver lever, opposite lamps, invalid inputs and cancellation retain priority; steering-feedback isolation remains. Left signals can still activate at a centerline and right signals at a wide shoulder. Underestimated clearance may delay or suppress a signal even if a lane exists.
During an existing manual indication, a boundary observed within 0.5m in the last 0.25s can bridge up to 0.25s of retreat. A confirmed paired lane reassignment on Panda/SPAS uses the existing two-second minimum from first submission, with rearm measured from the confirmed crossing. Opposite driver steering, stalk intervention and invalid inputs still cancel immediately.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ManualLaneChangeIndicator -->

<!-- CARROT:SETTING:END ManualLaneChangeIndicator -->
