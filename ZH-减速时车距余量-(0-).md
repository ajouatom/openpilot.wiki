<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 减速时车距余量 (0%)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## 减速时车距余量 (0%)

`TFollowDecelBoost`

0%: 不增加间距 值越大，减速时增加的目标间距越大。减速减弱后逐渐恢复。

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="55373de37fc3489b804daf51301001a3c2dfdbb9c05527852eb63b40cc51af68" semantic="0e5c91bbc90e64f907cf172d3a0d38465fbe4cf7d9943ef7ff974df20129ce41" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0%`
- **范围:** `0%` ~ `100%`
- **步长:** `10`
- **显示单位:** `%`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowDecelBoost -->

<!-- CARROT:MANUAL:BEGIN TFollowDecelBoost -->
<!-- CARROT:REVIEW reviewed-for="a003496b606637110045bb4c8096e6fd7af91b9b8c2778f41be61772125c46ca" reviewed-at="2026-09-09T08:56:50.274086+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 工作方式

根据减速强度在基础目标车距上只增加一次余量，持续制动时不会重复累加。数值越高额外空间越大，数值越低越小。

减速减弱时逐渐释放额外余量，减速增强时及时更新。关闭设置后已施加的余量逐渐解除，但保留制动期间基础车距缩短暂停功能。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

用于调整减速时的车距余量，不改变基础跟车时间设置。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
