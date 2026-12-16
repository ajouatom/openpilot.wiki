<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_ONNX" param="OnnxBsdSmoothingMs" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# BSD Hold Time

**Menu:** Driving \> Steering \> ONNX Lane & BSD

---

<!-- CARROT:SETTING:BEGIN OnnxBsdSmoothingMs -->
<a id="OnnxBsdSmoothingMs"></a>

## BSD Hold Time

`OnnxBsdSmoothingMs`

Smooth BSD confidence over this period. Clear the alert 15 percentage points below the trigger threshold.

<!-- CARROT:AUTO:BEGIN OnnxBsdSmoothingMs -->
<!-- CARROT:AUTO:SOURCE facts="a197adf9fa9403bd1bf97f9a947acdb6c5c0d4009752158229c841f22ee5d822" semantic="37da22c6a53b6b2ce4254c3a2638735ac077aff8361123271e1cd58ddaafb443" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `200ms`
- **Range:** `100ms` ~ `500ms`
- **Step:** `100`
- **Display unit:** `ms`
- **Menu:** Driving \> Steering \> ONNX Lane & BSD
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END OnnxBsdSmoothingMs -->

<!-- CARROT:MANUAL:BEGIN OnnxBsdSmoothingMs -->
<!-- CARROT:REVIEW reviewed-for="fbbb637458a2aa850365acb0eff1f4fa744b9934ed8dfd981401753968ba6375" reviewed-at="2026-10-08T00:00:00Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Raising this value smooths BSD confidence more slowly; lowering it responds faster to new results. The release threshold is 15 percentage points below activation, with a floor of zero.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END OnnxBsdSmoothingMs -->

<!-- CARROT:SETTING:END OnnxBsdSmoothingMs -->
