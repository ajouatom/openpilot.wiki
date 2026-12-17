<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="LaneLineCheck" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道车道判断

**菜单:** 驾驶控制 \> 转向 \> 变道

---

<!-- CARROT:SETTING:BEGIN LaneLineCheck -->
<a id="LaneLineCheck"></a>

## 变道车道判断

`LaneLineCheck`

0: 检查颜色和线型（禁止跨黄线） 1: 仅检查实线和虚线 2: 允许驾驶员施加转向力矩跨实线

<!-- CARROT:AUTO:BEGIN LaneLineCheck -->
<!-- CARROT:AUTO:SOURCE facts="9ddec0bb1c3fc471b79b5ffee48bc2d6fbf628aab801e4cc62a63d6aff656dc4" semantic="c969fb5e3b3dea8331deb5929d5333ed60be94fee2e28f77509e1a79f67921d2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneLineCheck -->

<!-- CARROT:MANUAL:BEGIN LaneLineCheck -->
<!-- CARROT:REVIEW reviewed-for="5977a88be710cace4de2e0c770c5dc27e274c2c55f3693f68730b76f98956e5e" reviewed-at="2026-12-17T10:00:31+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 工作方式

ATC 检测到实线后不再额外等待 1 秒。右侧出现新车道时，`0` 会阻止跨越黄线，但遇到白色实线或颜色未知的标线时，如果其他条件满足，仍可能自动开始变道。`1` 和 `2` 均禁止在实线处自动开始变道。标线变为虚线后，ATC 仍会持续约 0.2 秒确认标线和周围车辆等条件。

ATC 连续向右变道时，新出现的车道也遵循相同设置。系统须确认上一次已越过车道线并完成变道，重新识别到最右侧车道，在新车道出现时再次检查周围车辆和盲区。上一次变道时出现的车道即使仍然可见，也不会被当作新车道。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

按标线类型判断时请选择 `1`。`2` 允许驾驶员通过施加转向扭矩解除实线限制。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 注意

车辆可能误判标线。请以实际道路标线和当地交通规则为准。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END LaneLineCheck -->

<!-- CARROT:SETTING:END LaneLineCheck -->
