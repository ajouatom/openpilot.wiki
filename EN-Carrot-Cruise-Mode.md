<!-- CARROT:GENERATED schema="1" locale="en" group="CRUISE_CARROT" param="CarrotCruiseMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot Cruise Mode

**Menu:** Driving \> Cruise & Gap \> Carrot Cruise

---

<!-- CARROT:SETTING:BEGIN CarrotCruiseMode -->
<a id="CarrotCruiseMode"></a>

## Carrot Cruise Mode

`CarrotCruiseMode`

When to use Parallax 0: Standard control 1: Speed only 2: Speed and steering 3: Automatic selection, off at startup During a lane change or detected driver steering, standard steering takes over. For mode 3, set LFA Button Mode to 2. Tap and release LFA to arm or disarm. Engage regular cruise separately. On comma four, gray Carrot means standby and green means active. CarrotPilot must control speed and a condition such as a signal stop, intersection crossing or guided turn must apply. Modes 1–3 require Jetson Springbock or NOO v8. Connect to the internet and restart both devices after setup. Microphone features travel over USB when available. Experimental.

<!-- CARROT:AUTO:BEGIN CarrotCruiseMode -->
<!-- CARROT:AUTO:SOURCE facts="1342895698fcf5f88296c0f6aaa4fa8b0edfac7959744c2f02e215b3b14d2db2" semantic="967d834c29b96569042ca04a1176d9359e45379b967597d64896c0bb55f63ca4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Segmented choice
- **Default:** `0`
- **Range:** `0` ~ `3`
- **Step:** `1`
- **Menu:** Driving \> Cruise & Gap \> Carrot Cruise
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotCruiseMode -->

<!-- CARROT:MANUAL:BEGIN CarrotCruiseMode -->
<!-- CARROT:REVIEW reviewed-for="8846b8223ad8c3fc08625477d86e580ff1de7b13c89352b4ee5f624f0dbf2e00" reviewed-at="2026-12-21T15:30:46+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

Mode 0 keeps standard control. Mode 1 assists with speed and mode 2 adds steering. Mode 3 assists only in qualifying sections during regular cruise.

In modes 2 and 3, standard steering takes over during an active lane change or detected driver input and for about 0.75 seconds afterward. It also takes over if Parallax requests another sharp correction into a recent turn while the normal path straightens or bends the other way. Small steering changes are smoothed on high-speed straights. A green label can indicate speed assistance alone.
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

In mode 3, set LFA Button Mode to 2, then tap and release LFA. On comma four, gray **Carrot** above the speed means standby. Green means active assistance. Tap again to hide the label and disarm.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### Reference

LFA does not engage regular cruise. CarrotPilot must control speed and conditions must qualify, such as stopping for a light or approaching a guided turn. Brake hold and soft hold take display priority.

[Related user guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotCruiseMode -->

<!-- CARROT:SETTING:END CarrotCruiseMode -->
