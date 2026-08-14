<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleSpeedCameraControlMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆接收测速摄像头减速（始终应用）

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraControlMode -->
<a id="VehicleSpeedCameraControlMode"></a>

## 车辆接收测速摄像头减速（始终应用）

`VehicleSpeedCameraControlMode`

选择如何将通过车辆 CAN 接收的测速摄像头执法速度用于自动减速。此设置不影响从 Carrot Navi 接收的测速摄像头信息。 0：禁用 1：无论加速踏板输入如何都始终应用 2：将踩加速踏板后达到的速度保持为减速目标下限 3：踩下加速踏板期间暂停车辆接收的测速摄像头减速

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:AUTO:SOURCE facts="43d0e17f913db46da91d477a55d4ab16e10e98cdcd5b8bded7754c2e27bf2f59" semantic="cd3d756ab59ef65e998f3d9e6872744dbf40126e1021f7062926763fac41997d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 始终应用 (`1`)
- **范围:** 禁用 (`0`) ~ 加速时暂停 (`3`)
- **步长:** `1`
- **选项:** `0` 禁用, `1` 始终应用, `2` 加速踏板速度下限, `3` 加速时暂停
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraControlMode -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraControlMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraControlMode -->

<!-- CARROT:SETTING:END VehicleSpeedCameraControlMode -->
