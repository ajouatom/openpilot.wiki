<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleSpeedCameraDistanceTime" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆测速摄像头虚拟距离时间（6.0秒）

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区

---

<!-- CARROT:SETTING:BEGIN VehicleSpeedCameraDistanceTime -->
<a id="VehicleSpeedCameraDistanceTime"></a>

## 车辆测速摄像头虚拟距离时间（6.0秒）

`VehicleSpeedCameraDistanceTime`

原车导航缺少摄像头距离时，估算距离（米）为限速（km/h）× 时间（秒）。 60: 6 秒

<!-- CARROT:AUTO:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:AUTO:SOURCE facts="7fe3740f78ea4539a16e88f364e5d3d3df85c34b1c8036ab938586fdf5bdd9ab" semantic="3c51de295b20b3cf0eebaa02e3e216f995e32d7e642afe37d3f6fb14a1ad16bf" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `60`
- **范围:** `10` ~ `200`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:MANUAL:BEGIN VehicleSpeedCameraDistanceTime -->
<!-- CARROT:REVIEW reviewed-for="b3ca6436f7051d2fd82ae24a9dc3974abf6b5ee32c633d085c3eb4bee630c364" reviewed-at="2026-09-13T09:14:59.940344+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

外部导航连接期间仅使用外部导航，即使没有当前引导项目也不使用原车导航。确认断开连接或接收超时后，按各项设置恢复使用原车导航。

当车辆只提供执法速度而不提供距离时计算虚拟距离。增大数值会延长虚拟距离，减小数值会缩短距离，可能更早或更强地减速。
支持的CAN-FD车辆在没有与当前警告匹配的近处距离时也使用此设置。新警告或限速变化会重新开始计算，并随行驶距离减少。距离耗尽后，只要警告仍有效就保持限速，不会反复延长虚拟距离。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

同时检查外部导航连接状态以及显示的事件类型和剩余距离。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleSpeedCameraDistanceTime -->

<!-- CARROT:SETTING:END VehicleSpeedCameraDistanceTime -->
