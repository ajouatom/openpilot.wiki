<!-- CARROT:GENERATED schema="1" locale="en" group="INDICATOR_AUTO" param="ModelPathIndicator" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Model path indicator (trial)

**Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication

---

<!-- CARROT:SETTING:BEGIN ModelPathIndicator -->
<a id="ModelPathIndicator"></a>

## Model path indicator (trial)

`ModelPathIndicator`

Signal when the predicted path crosses a lane line in the steering direction at 30 km/h or more. Signals only. False activations possible.

<!-- CARROT:AUTO:BEGIN ModelPathIndicator -->
<!-- CARROT:AUTO:SOURCE facts="9c79eb622ccf7fa42eceb7750dcd5ab16ef8f3895553fb51b28b0805a7166b50" semantic="e7f3fe2bfd1e84872a0bb7ae8a09b4b88331bdff7043333a11396bafea9f5192" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> Indicator Control \> Automatic Indication
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModelPathIndicator -->

<!-- CARROT:MANUAL:BEGIN ModelPathIndicator -->
<!-- CARROT:REVIEW reviewed-for="105411b81dff89e278f6afa169b10277120a014e25f7acdff01a72283332cd68" reviewed-at="2026-11-17T22:19:50.769543+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Compares the model path with curved boundaries at identical forward positions to detect sustained crossing. Requires at least 10% target-line confidence, continuous geometry, repeated observations and agreeing control relative to road curvature.

Boundary relabeling alone does not create a request; generated signals cannot request steering. Wide shoulders and intersections remain limitations of boundary estimation.
Manual/model indication distinguishes its short one-touch echo only with matching request time, direction and stalk counters. Opposite input, a latched lever or receiver-detected driver intervention cancels. Lamp feedback preceding the completed-send response is remembered briefly; holding still requires the matching response. Same-direction physical input during the brief transmission interval cannot be uniquely distinguished from these fields alone.
Supported Panda/SPAS output uses this common setting for indication start, hold and completion. Select the output under Vehicle & Hardware > Indicator Control. A verified physical lever operation on Panda/SPAS ends automatic holds.

There is no model-name allowlist: USB, BLE and Panda/SPAS use the common policy when their protocol and fresh reception are verified. Matching IDs alone is insufficient; CANCEL and existing speed, lane and driver-priority conditions remain.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END ModelPathIndicator -->

<!-- CARROT:SETTING:END ModelPathIndicator -->
