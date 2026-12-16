<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_GAP" param="TFollowGap1" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# TF(1): TimeFollow1x0.01s(110)

**Menu:** Driving \> Cruise & Gap \> Follow Gap

---

<!-- CARROT:SETTING:BEGIN TFollowGap1 -->
<a id="TFollowGap1"></a>

## TF(1): TimeFollow1x0.01s(110)

`TFollowGap1`

Base time gap for level 1. A value of 50 means 0.50 s.

<!-- CARROT:AUTO:BEGIN TFollowGap1 -->
<!-- CARROT:AUTO:SOURCE facts="dce68c3a93d1d1b1370a3393335258ebbd00ca3daa6df2300b1e2f3c84f40f9b" semantic="c373981b848288a08ad3aacd324bf59aa033e821b12a96f5faf49d4dc704f8ed" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `110`
- **Range:** `40` ~ `300`
- **Step:** `5`
- **Menu:** Driving \> Cruise & Gap \> Follow Gap
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowGap1 -->

<!-- CARROT:MANUAL:BEGIN TFollowGap1 -->
<!-- CARROT:REVIEW reviewed-for="ed3db450ac23993e30fe62a41b6390389aef7f0343a5afe4ff667f18b0fc589a" reviewed-at="2026-09-13T08:45:37.358542+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Base following time for cruise gap 1. Higher values increase the base gap; lower values reduce it. Speed TF and driving/deceleration adjustments apply.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

Stored value 50 means 0.50 s. Gaps may share the same base TF with different lead responses. The path marker and metre label show the dynamically adjusted following target.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END TFollowGap1 -->

<!-- CARROT:SETTING:END TFollowGap1 -->
