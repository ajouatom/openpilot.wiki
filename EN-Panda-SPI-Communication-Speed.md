<!-- CARROT:GENERATED schema="1" locale="en" group="SYS_DEVICE" param="PandaSpiSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda SPI Communication Speed

**Menu:** System \> Device Communication

---

<!-- CARROT:SETTING:BEGIN PandaSpiSpeed -->
<a id="PandaSpiSpeed"></a>

## Panda SPI Communication Speed

`PandaSpiSpeed`

The default is 50MHz. Only on devices with repeated Panda SPI NACKs, checksum errors, or communication loss, try 40, then 30, then 25MHz. Reboot the device after changing.

<!-- CARROT:AUTO:BEGIN PandaSpiSpeed -->
<!-- CARROT:AUTO:SOURCE facts="070926b24f1178b9ee2bc58eb89c7895ca7b9a6795c034a25ed7d8e873acdfe3" semantic="84f1f0770af41abc2e80509a154be32f81e4b75c8b205e7103e25506c382926e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **Type:** Select
- **Default:** 50 MHz (default) (`0`)
- **Range:** 50 MHz (default) (`0`) ~ 25 MHz (stability) (`3`)
- **Step:** `1`
- **Options:** `0` 50 MHz (default), `1` 40 MHz, `2` 30 MHz, `3` 25 MHz (stability)
- **Menu:** System \> Device Communication
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END PandaSpiSpeed -->

<!-- CARROT:MANUAL:BEGIN PandaSpiSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END PandaSpiSpeed -->

<!-- CARROT:SETTING:END PandaSpiSpeed -->
