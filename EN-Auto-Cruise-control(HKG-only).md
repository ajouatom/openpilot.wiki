<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_AUTOCRUISE" param="AutoCruiseControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Auto Cruise control(HKG only)

**Menu:** Driving \> Start & Auto \> Auto Cruise

---

<!-- CARROT:SETTING:BEGIN AutoCruiseControl -->
<a id="AutoCruiseControl"></a>

## Auto Cruise control(HKG only)

`AutoCruiseControl`

0: Off 1: Auto cruise with Soft Hold 2–3: Vehicles with Soft Hold errors

<!-- CARROT:AUTO:BEGIN AutoCruiseControl -->
<!-- CARROT:AUTO:SOURCE facts="d08461bb2741c2d6a7cfd6e77c6802bf00049dbd025a94898ea6ec6c809da51c" semantic="9a7c4416d8e7d38c440b471034fd17d6908dbc97616d8a147a8291f2a22a2df2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Driving \> Start & Auto \> Auto Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoCruiseControl -->

<!-- CARROT:MANUAL:BEGIN AutoCruiseControl -->
<!-- CARROT:REVIEW reviewed-for="686814b2afc5769591dcd6e77c8b4ea3b65cc4c23c4b4437b0e289a38f9273d5" reviewed-at="2026-08-23T10:46:56+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

This setting automatically activates cruise acceleration and braking when its conditions are met. It does not directly enable lateral control or limit steering torque.

- `0` — Disables automatic cruise and soft hold. Manual cruise and Always Lateral remain available.
- `1` — Enables automatic cruise with the standard soft-hold behavior.
- `2` — Enables automatic cruise with the soft-hold behavior intended for vehicles that report an error with the standard mode.
- `3` — The current control path uses the same automatic-cruise and soft-hold behavior as `2`.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use `0` when automatic cruise is not wanted and `1` for normal automatic-cruise operation. Use `2` only when the vehicle reports a soft-hold error with `1`, then compare the activation point under the same start, accelerator, and lead-vehicle conditions.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="NOTE" -->
> [!NOTE]
> With `AlwaysLateral=1`, steering continues while lateral control is enabled even when automatic cruise is off. With `AlwaysLateral=0`, steering uses the same active driving state as cruise, so steering can appear to switch with automatic cruise.
<!-- CARROT:NOTICE:END -->

This setting is for Hyundai and Kia vehicles; actual availability depends on the vehicle's longitudinal-control configuration.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoCruiseControl -->

<!-- CARROT:SETTING:END AutoCruiseControl -->
