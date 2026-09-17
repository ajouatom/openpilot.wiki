<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD Stop Retry (Experimental)

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD Stop Retry (Experimental)

`CanfdStopRetry`

Default OFF. Experimental stopping for Hyundai/Kia CANFD with openpilot longitudinal control. OFF retains existing stopping; ON sends stock-like stop requests and retries with deceleration if motion persists. Complete stopping is not validated across vehicles. Reboot the device after changing.

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="83ddd35a54445a88f1e4f0d4e42a6b2e9ec74dd594c04e8efadc63603cd2bb11" semantic="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
