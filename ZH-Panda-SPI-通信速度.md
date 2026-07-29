<!-- CARROT:GENERATED schema="1" locale="zh" group="SYS_DEVICE" param="PandaSpiSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Panda SPI 通信速度

**菜单:** 系统 \> 设备通信

---

<!-- CARROT:SETTING:BEGIN PandaSpiSpeed -->
<a id="PandaSpiSpeed"></a>

## Panda SPI 通信速度

`PandaSpiSpeed`

默认值为 50MHz。仅当设备反复出现 Panda SPI NACK、校验和错误或通信中断时，依次尝试 40、30、25MHz。更改后请重启设备。

<!-- CARROT:AUTO:BEGIN PandaSpiSpeed -->
<!-- CARROT:AUTO:SOURCE facts="e58790ab6965ec029825a28667d0514b1f299e51ce944be9674bdc8b9280831d" semantic="84f1f0770af41abc2e80509a154be32f81e4b75c8b205e7103e25506c382926e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 50 MHz（默认） (`0`)
- **范围:** 50 MHz（默认） (`0`) ~ 25 MHz（稳定优先） (`3`)
- **步长:** `1`
- **选项:** `0` 50 MHz（默认）, `1` 40 MHz, `2` 30 MHz, `3` 25 MHz（稳定优先）
- **菜单:** 系统 \> 设备通信
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END PandaSpiSpeed -->

<!-- CARROT:MANUAL:BEGIN PandaSpiSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END PandaSpiSpeed -->

<!-- CARROT:SETTING:END PandaSpiSpeed -->
