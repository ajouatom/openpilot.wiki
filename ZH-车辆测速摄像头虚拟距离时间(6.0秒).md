<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆测速摄像头虚拟距离时间（6.0秒）

**菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 车辆测速摄像头虚拟距离时间（6.0秒）

`VehicleSpeedCameraDistanceTime`

仅在外部导航未连接时应用。外部导航连接期间，即使没有当前引导项目也不使用原车导航。 当车辆仅发送测速摄像头执法速度而没有距离时，创建虚拟减速距离。保存值以0.1秒为单位：60表示6.0秒，62表示6.2秒。虚拟距离（米）= 执法速度（km/h）× 设置时间（秒），因此在50 km/h时，62会生成310米。设置值越小，虚拟距离越短，因此可能会更早或更强地开始减速。更改后的值会在行驶中约1秒内生效。

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="33f1106f5faf5b986abaae62e027f0a39da2b14c746ea08320891addd017867c" semantic="1d51c0c1d500f3dc5cdd944e62e4cedb28b420258382883f5bb31e5e83d93121" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `60`
- **范围:** `10` ~ `200`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 测速摄像头
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="1d51c0c1d500f3dc5cdd944e62e4cedb28b420258382883f5bb31e5e83d93121" reviewed-at="2026-09-13T07:52:41.730603+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

外部导航连接期间仅使用外部导航，即使没有当前引导项目也不使用原车导航。确认断开连接或接收超时后，按各项设置恢复使用原车导航。

当车辆只提供执法速度而不提供距离时计算虚拟距离。增大数值会延长虚拟距离，减小数值会缩短距离，可能更早或更强地减速。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

同时检查外部导航连接状态以及显示的事件类型和剩余距离。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
