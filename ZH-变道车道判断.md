<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="LaneLineCheck" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 变道车道判断

**菜单:** 驾驶控制 \> 转向 \> 变道

---

<!-- CARROT:SETTING:BEGIN LaneLineCheck -->
<a id="LaneLineCheck"></a>

## 变道车道判断

`LaneLineCheck`

0: 颜色+类型(黄线阻止), 1: 仅类型(虚线/实线), 2: 仅类型+实线扭矩override

<!-- CARROT:AUTO:BEGIN LaneLineCheck -->
<!-- CARROT:AUTO:SOURCE facts="57d34f5557fec502f525dac6f666167891478cae9f800d96c322bea3a3ac53b8" semantic="5977a88be710cace4de2e0c770c5dc27e274c2c55f3693f68730b76f98956e5e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LaneLineCheck -->

<!-- CARROT:MANUAL:BEGIN LaneLineCheck -->
<!-- CARROT:REVIEW reviewed-for="5977a88be710cace4de2e0c770c5dc27e274c2c55f3693f68730b76f98956e5e" reviewed-at="2026-12-16T21:25:56+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 工作方式

ATC 检测到实线后不再额外等待 1 秒。右侧出现新车道时，`0` 会阻止跨越黄线，但遇到白色实线或颜色未知的标线时，如果其他条件满足，仍可能自动开始变道。`1` 和 `2` 均禁止在实线处自动开始变道。标线变为虚线后，ATC 仍会持续约 0.2 秒确认标线和周围车辆等条件。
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
