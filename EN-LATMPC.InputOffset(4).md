<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_LANEMODE" param="LatMpcInputOffset" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# \*LATMPC.InputOffset(4)

**Menu:** Driving \> Steering \> Lane Mode

---

<!-- CARROT:SETTING:BEGIN LatMpcInputOffset -->
<a id="LatMpcInputOffset"></a>

## \*LATMPC.InputOffset(4)

`LatMpcInputOffset`

Higher values start turns earlier in lane mode.

<!-- CARROT:AUTO:BEGIN LatMpcInputOffset -->
<!-- CARROT:AUTO:SOURCE facts="2168e16403d0085f50af0639098d22676faafb0a16e5af421cda70699066afe3" semantic="76d9f695ad6e857d949852ec687c61fecdf378afbca141c5109de4dcf937d521" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `4`
- **Range:** `0` ~ `20`
- **Step:** `1`
- **Menu:** Driving \> Steering \> Lane Mode
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LatMpcInputOffset -->

<!-- CARROT:MANUAL:BEGIN LatMpcInputOffset -->
<!-- CARROT:REVIEW reviewed-for="efc63caea6708ae570390d3c639d780d27edaa7d333175c03cd31e82d16b81cf" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

(LaneMode) MPC Input Compensation — Higher values enter curves earlier.

- **Higher:** Advances MPC input and responds to curves earlier.
- **Lower:** Delays curve response.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Repeat the same lane and curve while adjusting one item at a time, comparing path tracking, steering response, and smoothness together.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LatMpcInputOffset -->

<!-- CARROT:SETTING:END LatMpcInputOffset -->
