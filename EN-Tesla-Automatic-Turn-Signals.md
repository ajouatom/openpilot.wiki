<!-- CARROT:GENERATED schema="1" locale="en" group="BASIC_START" param="TeslaAutoTurnSignals" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Tesla Automatic Turn Signals

**Menu:** Driving \> Start & Auto \> Engage

---

<!-- CARROT:SETTING:BEGIN TeslaAutoTurnSignals -->
<a id="TeslaAutoTurnSignals"></a>

## Tesla Automatic Turn Signals

`TeslaAutoTurnSignals`

Model 3/Y with vehicle CAN and a physical stalk: no turn pre-signalling; measured heading/wheel return complete turns. Only confirmed turns may wait at standstill under fresh permission. Lane-change preparation lamps remain. Driver priority and steering/departure permissions are unchanged. Default OFF; reboot required. Validate in a closed course before road use.

<!-- CARROT:AUTO:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:AUTO:SOURCE facts="fbd1e8cc2bfd851ecf9f6eb78bc1e444815bbd66c105ec11865fdebf41484ff7" semantic="8b6946fdb18666d41bbb517905b3d386b2941ffcbbf16b84ab7bf6f7eb3920a6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Driving \> Start & Auto \> Engage
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoTurnSignals -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoTurnSignals -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
Requests lamps through the existing maneuver; turns require started-turn and stable straightening evidence independently of the steering desire. Each repeat needs a new idle template and TX echo; missing templates or lost feedback ends the automatic session. Unknown/automatic lamps are not driver confirmation. Stalk input, hazards or an unexpected opposite lamp stops automatic output; cleanup cancellation waits for fresh idle stalk and stable actual OFF. Unconfirmed cancellation stops further automatic output for this onroad cycle.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
Default OFF; reboot after changing. Requires supported Model 3/Y, CAN1 extension detection shared with the speed wheel (`0x3DF`), fresh physical stalk input and matching Panda firmware. CAN1 stalk input is preferred once observed; stale or conflicting input blocks output. Lamp-specific templates and UI/physical feedback are still required. App requests last through the existing maneuver. `blocked:*` and `waiting:*` diagnostics identify blockers; they are not new on-screen alerts. It does not grant steering or departure permission. Validate both directions and failure/manual takeover on the exact vehicle in a closed course before road use. CAN or device power loss cannot guarantee lamp cancellation.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
Execution: `openpilot/selfdrive/car/tesla_turn_signals.py`. Intent: `openpilot/selfdrive/controls/lib/desire_helper.py`. Safety: `opendbc_repo/opendbc/safety/safety/safety_tesla_turn_signals.h`. See the Tesla user guide for diagnostics and limitations.
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END TeslaAutoTurnSignals -->

<!-- CARROT:SETTING:END TeslaAutoTurnSignals -->
