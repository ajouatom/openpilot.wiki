<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdHDA2" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD HDA2(0)

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdHDA2 -->
<a id="CanfdHDA2"></a>

## CANFD HDA2(0)

`CanfdHDA2`

0: HDA1 1: HDA2 Match the vehicle and harness. Restart required.

<!-- CARROT:AUTO:BEGIN CanfdHDA2 -->
<!-- CARROT:AUTO:SOURCE facts="243b5c6d9dbe70e14c5540273452bb62e3ee6a22b9526415ca5949a6ac61e812" semantic="4d48ab935c4f73b1ab396d29bcaa69ab68418c16e4c07fbbdce9ac392b7b246c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdHDA2 -->

<!-- CARROT:MANUAL:BEGIN CanfdHDA2 -->
<!-- CARROT:REVIEW reviewed-for="6b24754cbac58c945701508b8f8fc96985d82ba760a595087dd33c95e6210b76" reviewed-at="2026-11-20T22:53:35+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

- `0` — Treats a Hyundai/Kia CAN FD vehicle as an HDA1 configuration.
- `1` — Uses the HDA2 CAN-bus configuration. With `HyundaiCameraSCC=0`, the stock HDA2 SCC connection takes precedence over the vehicle's HDA1 CameraSCC default. An explicit CameraSCC wiring setting retains its selected connection.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Confirm the selected vehicle and actual HDA/harness configuration, configure while parked, and restart. Check for CAN faults at the next onroad start.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="WARNING" -->
> [!WARNING]
> An unverified CAN FD configuration can cause vehicle warnings or CAN faults.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CanfdHDA2 -->

<!-- CARROT:SETTING:END CanfdHDA2 -->
