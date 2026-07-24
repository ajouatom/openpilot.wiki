<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_START" param="AutoEngage" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Auto Engage on onroad

**Menu:** Driving \> Start & Auto \> Engage

---

<!-- CARROT:SETTING:BEGIN AutoEngage -->
<a id="AutoEngage"></a>

## Auto Engage on onroad

`AutoEngage`

1: Steering Only, 2: Steering ON + Cruise Standby

<!-- CARROT:AUTO:BEGIN AutoEngage -->
<!-- CARROT:AUTO:SOURCE facts="c26423c838844400959dc0b36f4341e20b568e603699154464a6e38facc73671" semantic="5d795f951b628b849d1157749c4b492dddea109419cdb315856d2246614b812e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Start & Auto \> Engage
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoEngage -->

<!-- CARROT:MANUAL:BEGIN AutoEngage -->
<!-- CARROT:REVIEW reviewed-for="5d795f951b628b849d1157749c4b492dddea109419cdb315856d2246614b812e" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Does not automatically enable lateral control at drive start.
- `1` — Enables lateral control.
- `2` — Enables lateral control and starts with cruise ready.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change this while safely parked, then confirm at the next drive start that the steering and cruise states switch as intended.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> This setting selects the initial lateral-control state at drive start. Cruise engagement and longitudinal control are evaluated separately.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoEngage -->

<!-- CARROT:SETTING:END AutoEngage -->
