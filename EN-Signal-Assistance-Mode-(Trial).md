<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Signal Assistance Mode (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## Signal Assistance Mode (Trial)

`SignalAssistMode`

0: Assistance off. 1: Recognition, display, alerts and stopped-red departure veto. 2: Mode 1 plus red stop preparation, gradually requesting about -0.5m/s² with valid red evidence and no lead. Changes apply in about one second; observer restart may take longer. Separate from driving-model signal detection. Experimental: false and missed detections remain possible.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="03d1ef0409fe3065e5ad73cef1e7a2eedb68d60a035bc36b686ea826d7162158" semantic="bbe18a6c19840473a81e3aee6137acfb15029f4377994903ddef0cb9f16071c0" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `2`
- **Step:** `1`
- **Menu:** Driving \> Speed & Decel \> Traffic Light
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END SignalAssistMode -->

<!-- CARROT:MANUAL:BEGIN SignalAssistMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END SignalAssistMode -->

<!-- CARROT:SETTING:END SignalAssistMode -->
