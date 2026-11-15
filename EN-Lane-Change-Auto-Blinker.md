<!-- CARROT:GENERATED schema="1" locale="en" group="VEH_CANFD" param="CanfdBlinkerKick" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Lane Change Auto Blinker

**Menu:** Vehicle & Hardware \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdBlinkerKick -->
<a id="CanfdBlinkerKick"></a>

## Lane Change Auto Blinker

`CanfdBlinkerKick`

0: Off (default), 1: On. Flashes the blinker for about 1 s (about two flashes) toward the side the driver starts steering across a lane line without signalling. - Cars: IONIQ 5 PE, IONIQ 9 and Azera / Grandeur GN7 on CAN-FD with camera SCC (HyundaiCameraSCC 1-3) only. Native transmission requires this configuration. - Detection: model lane lines. Both lines seen within the last 3 s, the car moving toward one of them, and driver steering torque toward it within the last 1 s. Works in D at any speed, engaged or not. - Not lit: a yellow line seen on that side within 2 s, the road edge right past the line, during a model lane change, or with a blinker already on. - How: asks the parking ECU (0x7B1) to pause, sends the blinker command on SPAS2 (0x16A), then returns the ECU to its default session. The send method follows Lane Change Auto Blinker Send Mode. - Applies: switching on takes effect at the next onroad start, switching off at once, also while driving. Needs the updated panda firmware that allows these frames. - Uses the same message as CAN-FD SPAS indicators (CanfdBlinkerControl). While this is on, that setting is switched off at the next onroad start. - For model lane changes (remote, navigation, ...) see Blinker for Model Lane Changes. Enabling this setting immediately suspends USB2CAN and BT2CAN indicator output on every car. Kick waits for exclusive ownership and expiration of outstanding external commands. Automatic lamp feedback remains isolated for at least 12 s after its last record and until both lamps stay off for 1 s. While Kick has exclusive ownership after external output ends, a verified new physical lever operation immediately reaches normal lane-change admission, including during this interval. Driver operation stops Kick output and retains lane, blind-spot, speed and steering-confirmation checks. Missing or stale lever data keeps lamp-only feedback isolated during this interval.

<!-- CARROT:AUTO:BEGIN CanfdBlinkerKick -->
<!-- CARROT:AUTO:SOURCE facts="e8bce25da449ba0d4459d5fe6967bf3810af5b18c9e13e8d39e9212c85604f2f" semantic="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Toggle
- **Default:** `0`
- **Range:** `0` ~ `1`
- **Menu:** Vehicle & Hardware \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdBlinkerKick -->

<!-- CARROT:MANUAL:BEGIN CanfdBlinkerKick -->
<!-- CARROT:REVIEW reviewed-for="c70ceaa518d79284ca71d10831390b0121cafb55162d59b5490e3b78a11a2ef5" reviewed-at="2026-11-16T08:40:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### Behavior

On supported camera-SCC CAN-FD IONIQ 5 PE, IONIQ 9 and Grandeur GN7 vehicles, this lights the indicator for manual lane crossings and selected model lane changes. Enabling it suspends USB2CAN and BT2CAN output on every car, and Kick waits for exclusive ownership and expiration of external commands.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### Usage

Apply updated Panda firmware and start a new onroad session to enable native output. Switching off applies immediately. Automatic lamp feedback remains isolated for at least 12 s after its last record and until both lamps stay off for 1 s. After external output ends and Kick holds exclusive ownership, a verified new physical lever operation immediately reaches normal lane-change admission during this interval and stops Kick output. Lane, blind-spot, speed and steering-confirmation checks still apply. Missing or stale lever data keeps lamp-only feedback isolated during this interval.
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CanfdBlinkerKick -->

<!-- CARROT:SETTING:END CanfdBlinkerKick -->
