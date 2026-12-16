<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CruiseCoastingPercent" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Cruise Coasting Margin

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CruiseCoastingPercent -->
<a id="CruiseCoastingPercent"></a>

## Cruise Coasting Margin

`CruiseCoastingPercent`

0%: Standard control Ease deceleration above set speed until near the margin. Excludes following, stops and external speed control.

<!-- CARROT:AUTO:BEGIN CruiseCoastingPercent -->
<!-- CARROT:AUTO:SOURCE facts="4d9c89fc563f79370ff4c5ebd1fcc0c283530b697e1631be5e7968df5a2e368d" semantic="08b8e385c570cbad2dc6ed19c017a0d1d45ac7d8d9950310b4e4ac7449a0a8a7" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `0%`
- **Range:** `0%` ~ `10%`
- **Step:** `1`
- **Display unit:** `%`
- **Menu:** Driving \> Cruise & Gap \> Carrot Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseCoastingPercent -->

<!-- CARROT:MANUAL:BEGIN CruiseCoastingPercent -->
<!-- CARROT:REVIEW reviewed-for="9e7ec0cc19d4be87699aad493790df42abd5125510f4ee68a4722b620c403b7a" reviewed-at="2026-09-25T08:35:39+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Relaxes only braking commands during ordinary cruise above the set speed. Increasing the value widens the overspeed band; decreasing it restores normal braking sooner.

- Relief increases over the first 10% of the band, and braking returns over its final 40%. Neither the set speed nor MPC target is raised, and SCC remains enabled.
- Requires a reference above 10km/h and the set speed, margin setting and eligibility unchanged for one second. The converted speed reference is fixed at entry; later conversion-ratio changes do not restart the wait or move the reference.
- Leads, cut-in candidates, stopping, curve limiting, external speed control, lane changes, and Experimental Mode prevent relief. A changed set speed or margin, or loss of eligibility, requires a new reference and another one-second wait.
- Does not apply during economy-control target increases or the existing CarrotCruise acceleration-limiting mode. Navigation caps at or below the coasting ceiling also prevent relief.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Changes are read approximately once per second while running. Select the disabled value to restore existing cruise braking.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

For a 100km/h set speed with a 5% margin, normal braking returns between 103 and 105km/h. This neither accelerates to 105km/h nor guarantees that actual speed stays below the ceiling.

A zero SCC acceleration request may still produce regeneration depending on the vehicle. Driving validation has not yet been completed.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseCoastingPercent -->

<!-- CARROT:SETTING:END CruiseCoastingPercent -->
