<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Speed Bump Early Release Distance (200 cm)

**Menu:** Driving \> Speed & Decel \> Speed Bump

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## Speed Bump Early Release Distance (200 cm)

`AutoNaviSpeedBumpEndDistance`

0: Maintain the limit until the bump Other values: Release this far before the bump Too large a value may cause acceleration before the bump.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="dd9e9e6a2cf7e9fcdff938ec2415e2bd3b0fdad262911c086f5cbb9a4e99e15b" semantic="9e1701dcaf109c70cb478f740f3ee43407e505d6e6ff17022eea901faa6fa4df" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `200cm`
- **Range:** `0cm` ~ `5000cm`
- **Step:** `10`
- **Display unit:** `cm`
- **Menu:** Driving \> Speed & Decel \> Speed Bump
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:MANUAL:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:REVIEW reviewed-for="1d2c29dce19e2a3851161d46ce76db89eb7be23e3f9b3b3c1be663a3e2b402c9" reviewed-at="2026-09-13T07:52:39.852612+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

While external navigation is connected, it is used exclusively even without a current guidance item. After disconnection or receive timeout is detected, stock navigation resumes according to its settings.

Increasing a positive value releases the bump cap with more distance remaining; decreasing it releases closer to the bump. Zero keeps the cap until no distance remains. While external navigation is connected, only its distance determines release. Release does not mean the original cruise speed is reached immediately.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Check the external-navigation connection together with the displayed event type and remaining distance.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

With metric mode off, web display, numeric entry and +/− use ft. Entries are rounded to existing storage precision and redisplayed. Description examples retain their explicitly stated units. Existing saved values and profiles are not migrated.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->
