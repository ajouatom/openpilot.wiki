<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="TrafficLightDetectMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TrafficLightDetectMode

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN TrafficLightDetectMode -->
<a id="TrafficLightDetectMode"></a>

## TrafficLightDetectMode

`TrafficLightDetectMode`

0: Off 1: Stop signals only 2: Stop and start signals

<!-- CARROT:AUTO:BEGIN TrafficLightDetectMode -->
<!-- CARROT:AUTO:SOURCE facts="968ff3f8d62c4dadf36dae833c5ce4f3a4303991669373573f4bbb9c33b2a4e3" semantic="1fd94d056486995f8163f87c420777c17d12f45647e2790b6d9c8596ecfbdee3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `2`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TrafficLightDetectMode -->

<!-- CARROT:MANUAL:BEGIN TrafficLightDetectMode -->
<!-- CARROT:REVIEW reviewed-for="fd5f942d148667ec255b07cf1ad246adcea8b41be25a134af644d9c7d0792e99" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

The selected value changes behavior as follows.

- `0` — None
- `1` — Stopping only
- `2` — Stop & Go
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

At the same clearly visible intersection, verify detection, stopping, restart timing, and stop position.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Traffic-light detection is an assistance feature; the driver must verify the actual signal and traffic situation.
<!-- CARROT:NOTICE:END -->

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TrafficLightDetectMode -->

<!-- CARROT:SETTING:END TrafficLightDetectMode -->
