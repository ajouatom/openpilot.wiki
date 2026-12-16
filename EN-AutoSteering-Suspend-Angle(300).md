<!-- CARROT:GENERATED schema="1" locale="en" group="STEER_FEEL" param="LatSuspendAngleDeg" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# AutoSteering Suspend Angle(300)

**Menu:** Driving \> Steering \> Steering Feel

---

<!-- CARROT:SETTING:BEGIN LatSuspendAngleDeg -->
<a id="LatSuspendAngleDeg"></a>

## AutoSteering Suspend Angle(300)

`LatSuspendAngleDeg`

Pause steering at this angle. Resume within 15° of center.

<!-- CARROT:AUTO:BEGIN LatSuspendAngleDeg -->
<!-- CARROT:AUTO:SOURCE facts="96f2a55c46c48e7e45434c5fa449a8fc6e84b72086ce02e8595bfa9f6fd10419" semantic="2a60bcf23bddd25e2b2397d67adf3e7b8ae93e9272da71351f603d8a125f7b0e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `300`
- **Range:** `45` ~ `300`
- **Step:** `10`
- **Menu:** Driving \> Steering \> Steering Feel
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LatSuspendAngleDeg -->

<!-- CARROT:MANUAL:BEGIN LatSuspendAngleDeg -->
<!-- CARROT:REVIEW reviewed-for="6a5eddcf99410a800bf67cddd5eed9ce00f5be22d98b8e33bcfaec45e132a42b" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Auto steering pauses at large steering angles and resumes when it returns within 15.

- **Higher:** Starts driver-steering suspension at a larger steering angle.
- **Lower:** Suspends earlier at a smaller angle.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Use small, one-at-a-time changes on the same straight and gentle curve, checking delay, oscillation, and recovery after driver input.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Incorrect values can reduce steering or longitudinal stability and comfort. Change one item in small steps and restore the default if behavior becomes abnormal.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LatSuspendAngleDeg -->

<!-- CARROT:SETTING:END LatSuspendAngleDeg -->
