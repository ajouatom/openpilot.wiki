<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_CAMERA" param="AutoNaviRearCameraHoldDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Rear Camera Post-pass Hold Distance (m)

**Menu:** Driving \> Speed & Decel \> Speed Camera

---

<!-- CARROT:SETTING:BEGIN AutoNaviRearCameraHoldDistance -->
<a id="AutoNaviRearCameraHoldDistance"></a>

## Rear Camera Post-pass Hold Distance (m)

`AutoNaviRearCameraHoldDistance`

Keep the speed limit for this distance after a rear-facing camera reported by external navigation. 0 m: No extra hold

<!-- CARROT:AUTO:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:AUTO:SOURCE facts="48873151f63de92239546baf12498111de2b36519b680d1927b95ef2d2219647" semantic="a2e579bbec3d9e22929aa84837e1318825372586d87c8aa322ce8ea956c9f881" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `100m`
- **Range:** `0m` ~ `300m`
- **Step:** `10`
- **Display unit:** `m`
- **Menu:** Driving \> Speed & Decel \> Speed Camera
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviRearCameraHoldDistance -->
<!-- CARROT:REVIEW reviewed-for="8b904f46c8e8a1e5c6c381366357034716287800c77b9036e8dc99eac2ec8689" reviewed-at="2026-09-13T09:14:58.799908+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

When external navigation reports a rear speed or rear signal-and-speed camera (TMAP 75/76), retain the target-speed cap after passing. Increasing the value holds farther beyond the camera; decreasing it releases sooner. Zero disables the extra hold.

The position is captured within the final 50 m and tracked by traveled distance. The hold survives guidance removal or a switch to the next item, and stopping does not consume distance. A lower speed required by another control still takes precedence.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Displayed and stored values are in meters. The countdown ends at the camera; rear-camera hold distance is displayed separately. External disconnection, off-route status, a new session, a traveled-distance reset, or disabling camera control clears the hold.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Stock CAN does not identify rear-camera types, so this extra distance does not apply to it. The configured distance does not guarantee that measurement by the actual camera has ended.

With metric mode off, web display, numeric entry and +/− use ft. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoNaviRearCameraHoldDistance -->

<!-- CARROT:SETTING:END AutoNaviRearCameraHoldDistance -->
