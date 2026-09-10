<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_BUMP" param="AutoNaviSpeedBumpEndDistance" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Speed Bump Early Release Distance (200 cm)

**Menu:** Driving \> Speed & Decel \> Speed Bump

---

<!-- CARROT:SETTING:BEGIN AutoNaviSpeedBumpEndDistance -->
<a id="AutoNaviSpeedBumpEndDistance"></a>

## Speed Bump Early Release Distance (200 cm)

`AutoNaviSpeedBumpEndDistance`

Release the speed-bump deceleration limit when the remaining distance from stock navigation or Carrot Navi is at or below this value. The stored and displayed unit is cm; 0 keeps control until the received point. This compensates when the mapped bump lies behind the physical bump and speed recovery otherwise starts late. Setting it too high can allow acceleration before the actual bump.

<!-- CARROT:AUTO:BEGIN AutoNaviSpeedBumpEndDistance -->
<!-- CARROT:AUTO:SOURCE facts="35ecfa7ee26aca6929c19f069a53340ce4ad3f8172704f9389d8791499b3c6ca" semantic="6f19ea865948f3c3439908f41e40ef9d89efa9193114f71ca6de403d9ed4e4f6" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END AutoNaviSpeedBumpEndDistance -->

<!-- CARROT:SETTING:END AutoNaviSpeedBumpEndDistance -->
