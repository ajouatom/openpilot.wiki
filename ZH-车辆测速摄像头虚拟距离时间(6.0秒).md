<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆测速摄像头虚拟距离时间（6.0秒）

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 车辆测速摄像头虚拟距离时间（6.0秒）

`VehicleSpeedCameraDistanceTime`

当车辆仅发送测速摄像头执法速度而没有距离时，创建虚拟减速距离。保存值以0.1秒为单位：60表示6.0秒，62表示6.2秒。虚拟距离（米）= 执法速度（km/h）× 设置时间（秒），因此在50 km/h时，62会生成310米。设置值越小，虚拟距离越短，因此可能会更早或更强地开始减速。更改后的值会在行驶中约1秒内生效。

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="3fee6f8aae93d673c74f09847c91e3a2bf31a00a82f508f08f10e606cb98c7c5" semantic="b37b9b22e557b8f095cf5fee3875831c94a0b723ea57c692a246699b9497ab1d" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `60`
- **范围:** `10` ~ `200`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
