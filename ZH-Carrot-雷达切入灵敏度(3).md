<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_RADAR" param="CarrotRadarCutInSensitivity" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# Carrot 雷达切入灵敏度(3)

**菜单:** 车辆与硬件 \> 雷达

---

<!-- CARROT:SETTING:BEGIN CarrotRadarCutInSensitivity -->
<a id="CarrotRadarCutInSensitivity"></a>

## Carrot 雷达切入灵敏度(3)

`CarrotRadarCutInSensitivity`

仅用于 Carrot 雷达模式的切入灵敏度。0：禁用，1：迟钝，2：较迟钝，3：普通（当前标准），4：灵敏，5：非常灵敏。不会影响传统雷达模式或角雷达启用设置。更改后请结束当前行程，再重新启动车辆或重启设备才会生效。

<!-- CARROT:AUTO:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:AUTO:SOURCE facts="b209041a53f90cdb6f6055efe2139bd2d3d5552afedb2007c35622e24738ea1e" semantic="f7c4f208efca9f1e28b220a5d00c8f7524044c693ad04c8b95d0ef069db9ebaf" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 普通 (`3`)
- **范围:** 禁用 (`0`) ~ 非常灵敏 (`5`)
- **步长:** `1`
- **选项:** `0` 禁用, `1` 迟钝, `2` 较迟钝, `3` 普通, `4` 灵敏, `5` 非常灵敏
- **菜单:** 车辆与硬件 \> 雷达
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotRadarCutInSensitivity -->

<!-- CARROT:MANUAL:BEGIN CarrotRadarCutInSensitivity -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotRadarCutInSensitivity -->

<!-- CARROT:SETTING:END CarrotRadarCutInSensitivity -->
