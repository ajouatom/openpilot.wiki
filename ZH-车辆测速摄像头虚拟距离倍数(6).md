<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceFactor" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆测速摄像头虚拟距离倍数（6）

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceFactor -->
<a id="VehicleSpeedCameraDistanceFactor"></a>

## 车辆测速摄像头虚拟距离倍数（6）

`VehicleSpeedCameraDistanceFactor`

当车辆仅发送测速摄像头执法速度而没有距离时，创建虚拟减速距离。虚拟距离（米）= 执法速度（km/h）× 设置值。例如 50 km/h 设为 6 时为 300 米。更改后请重新启动车辆或重启设备。

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:AUTO:SOURCE facts="186e3573973670c1a348133ed69a7464640cda9a157937aff86a10746faf27f1" semantic="cd5de85167a777b7ddd6fdd92c3c3a1be40f81b5b74a4de2fbf0c18d7c78e8e6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `6`
- **范围:** `1` ~ `20`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceFactor -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceFactor -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceFactor -->
