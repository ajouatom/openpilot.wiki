<!-- CARROT:GENERATED schema="1" locale="en" group="SPEED_TRAFFIC" param="SignalAssistMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Signal Assistance Mode (Trial)

**Menu:** Driving \> Speed & Decel \> Traffic Light

---

<!-- CARROT:SETTING:BEGIN SignalAssistMode -->
<a id="SignalAssistMode"></a>

## Signal Assistance Mode (Trial)

`SignalAssistMode`

0: Assistance off. 1: Recognition, display, alerts and stopped-red departure veto. 2: Mode 1 plus red stop preparation, gradually requesting about -0.5m/s² with valid red evidence and no lead. At night, at least two aligned red lamps and road-direction support are required; this does not supply a stopping distance. Missing red evidence or conflicting green releases preparation. Changes apply in about one second; observer restart may take longer. Separate from driving-model signal detection. Experimental: false and missed detections remain possible.

<!-- CARROT:AUTO:BEGIN SignalAssistMode -->
<!-- CARROT:AUTO:SOURCE facts="e0ba32afb5f053b317ddb210ed63306b235052351cc768cd9d40e6ea8b4ffbc3" semantic="fbcb1c3cd7ab45645c0510d2c7f8b4a872d317dfdf2e1a347f5b64de5a9a3439" review="needs_review" -->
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
