<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CAMERA" param="VehicleNaviCanControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车辆导航 CAN 减速应用模式

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCanControl -->
<a id="VehicleNaviCanControl"></a>

## 车辆导航 CAN 减速应用模式

`VehicleNaviCanControl`

外部导航未连接时，使用原车导航的实际距离。 0: 关闭 1: 所有摄像头和减速带 2: 所有摄像头，仅路线内的减速带 3: 两者均须匹配当前路线 仅限已验证车辆使用。

<!-- CARROT:AUTO:BEGIN VehicleNaviCanControl -->
<!-- CARROT:AUTO:SOURCE facts="1c059b0c39b7e65965bcb3a28e3fba76770a4ebd5a8267a351af7a4fce65ee15" semantic="ab0053024f8489c67734cce1b51faebf2afdf9f00a84f1e2d17df9ca097ac441" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 禁用 (`0`)
- **范围:** 禁用 (`0`) ~ 摄像头和减速带按路径 (`3`)
- **步长:** `1`
- **选项:** `0` 禁用, `1` 摄像头和减速带始终应用, `2` 摄像头始终、减速带按路径, `3` 摄像头和减速带按路径
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 测速·区间·学区
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCanControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCanControl -->
<!-- CARROT:REVIEW reviewed-for="46e04cbdffbabf1736dc81abe725d729e44ac49079375472dd29d8b6f632238a" reviewed-at="2026-11-20T03:56:51.279787+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

外部导航连接期间仅使用外部导航，即使没有当前引导项目也不使用原车导航。确认断开连接或接收超时后，按各项设置恢复使用原车导航。

未连接外部导航时，0禁用；1不论路线引导状态均使用摄像头和减速带；2始终使用摄像头，仅在路线匹配时使用减速带；3两者均要求路线匹配。车辆直接确认的当前摄像头状态遵循车辆接收摄像头减速设置。
当前摄像头警告仅关联限速相同且距离较近的候选。若只有同限速的远处摄像头，当前警告使用自身的虚拟距离，远处摄像头仍保留供后续接近时使用。
Kia EV4 支持原车导航的摄像头、减速带距离和路径信息。区间平均车速联动正在验证中。按路径应用的模式需要有效的当前路径信息，空白路径消息不会延长路径信息的有效期。

接收相同原车导航距离格式的 Hyundai/Kia/Genesis CAN-FD 车辆均可使用，不按车型名称限制。GV80 上确认的备用接收地址沿用现有判断，包括路径条件和 PV5 当前测速警告确认条件。

<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

同时检查外部导航连接状态以及显示的事件类型和剩余距离。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END VehicleNaviCanControl -->

<!-- CARROT:SETTING:END VehicleNaviCanControl -->
