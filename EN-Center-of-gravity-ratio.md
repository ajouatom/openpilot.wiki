<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="CenterToFrontRatio" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Center of gravity ratio

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN CenterToFrontRatio -->
<a id="CenterToFrontRatio"></a>

## Center of gravity ratio

`CenterToFrontRatio`

40%=wheelbase×0.40; one step=0.01. Restart to apply. Compare a small increase for late entry, or a decrease for cutting inside at entry. Effects depend on lane mode and vehicle. SAD compensates delay; this setting changes predicted motion. Keep SAD and SR unchanged while comparing. Wandering alone does not identify the direction. Revert if worse; disable the override to restore vehicle defaults.

<!-- CARROT:AUTO:BEGIN CenterToFrontRatio -->
<!-- CARROT:AUTO:SOURCE facts="4ac93272f8ce298f2840c71473c78af2d10122d9a1562ceeb5a512f64ccc709b" semantic="7824f84e064584ab26854f86c690f3abf38f091e63f17d3ece942333a1daeb88" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `40%`
- **Range:** `31%` ~ `69%`
- **Step:** `1`
- **Display unit:** `%`
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CenterToFrontRatio -->

<!-- CARROT:MANUAL:BEGIN CenterToFrontRatio -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CenterToFrontRatio -->

<!-- CARROT:SETTING:END CenterToFrontRatio -->
