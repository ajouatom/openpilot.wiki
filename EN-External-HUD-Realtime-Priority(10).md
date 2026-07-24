<!-- CARROT:GENERATED schema="1" locale="en" group="HUD_PERF" param="ClusterHudPriority" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# External HUD Realtime Priority(10)

**Menu:** Display \> External HUD \> Performance & Debug

---

<!-- CARROT:SETTING:BEGIN ClusterHudPriority -->
<a id="ClusterHudPriority"></a>

## External HUD Realtime Priority(10)

`ClusterHudPriority`

1-99 Default 10 Changing this restarts the cluster HUD process.

<!-- CARROT:AUTO:BEGIN ClusterHudPriority -->
<!-- CARROT:AUTO:SOURCE facts="c962e4af172cb4098f2b786828474d4ff363521ad70ebe6ba5541ebf97f0985f" semantic="5653e5e824369595046d118d32e44de76278173be127dd5611336dadfd504075" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Number
- **Default:** `10`
- **Range:** `1` ~ `99`
- **Step:** `1`
- **Menu:** Display \> External HUD \> Performance & Debug
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHudPriority -->

<!-- CARROT:MANUAL:BEGIN ClusterHudPriority -->
<!-- CARROT:REVIEW reviewed-for="5653e5e824369595046d118d32e44de76278173be127dd5611336dadfd504075" reviewed-at="2026-07-24T16:44:29+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Sets the external-HUD process real-time scheduling priority.

- **Higher:** Gives the external HUD higher priority for CPU time.
- **Lower:** Leaves more scheduling headroom for other processes.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Change one item at a time only for diagnosis and verify external-HUD frame stability and system load.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> Changing this restarts the cluster HUD process. Excessive real-time priority can reduce scheduling headroom for other driving processes.
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ClusterHudPriority -->

<!-- CARROT:SETTING:END ClusterHudPriority -->
