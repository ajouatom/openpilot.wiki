<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="LeadAccelResponseTF4" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF4 lead acceleration response

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponseTF4 -->
<a id="LeadAccelResponseTF4"></a>

## TF4 lead acceleration response

`LeadAccelResponseTF4`

Lead acceleration response at cruise gap 4. -1 uses the common setting; 0–5 overrides it for this gap. Gaps may share the same base TF with different responses. After resolving the common or gap-specific choice, Eco applies at most 2 and Safe at most 3. Normal and High retain the selected value. Lower values and 0 are never raised; stored settings are unchanged.

<!-- CARROT:AUTO:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:AUTO:SOURCE facts="06687cc4162069bee155bba9917e992d8867ebec8bcc8d9bdfb50c3ced20943c" semantic="0aea64c2038dff978c4d6ebe4f74c010869ca86c2de3a3b804c468e65419813e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** Use common (`-1`)
- **Range:** Use common (`-1`) ~ 5 Maximum follow (test) (`5`)
- **Step:** `1`
- **Options:** `-1` Use common, `0` 0 Relaxed recovery, `1` 1 Most gradual, `2` 2 Gentle follow, `3` 3 Balanced follow, `4` 4 Urgent follow, `5` 5 Maximum follow (test)
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponseTF4 -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponseTF4 -->
<!-- CARROT:REVIEW reviewed-for="0aea64c2038dff978c4d6ebe4f74c010869ca86c2de3a3b804c468e65419813e" reviewed-at="2026-09-13T10:16:28.802623+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Cruise gap 4 uses either the common response or its selected override. Higher levels follow faster; lower levels recover the gap more gradually.

After resolving the common or gap-specific response, Eco caps it at 2 and Safe at 3. Normal and High retain the selected value; lower choices and 0 are never raised, and stored values are unchanged.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Two gaps may use the same base TF with different responses. The selected response controls acceleration boost and extra-headroom recovery while retaining speed TF.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END LeadAccelResponseTF4 -->

<!-- CARROT:SETTING:END LeadAccelResponseTF4 -->
