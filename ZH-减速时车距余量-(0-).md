<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="TFollowDecelBoost" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 减速时车距余量 (0%)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN TFollowDecelBoost -->
<a id="TFollowDecelBoost"></a>

## 减速时车距余量 (0%)

`TFollowDecelBoost`

跟随前车减速时临时增大目标车距。数值越大，减速过程中与前车保留的空间越充足。0%关闭额外车距余量，但减速时仍暂停缩短目标车距。

<!-- CARROT:AUTO:BEGIN TFollowDecelBoost -->
<!-- CARROT:AUTO:SOURCE facts="216f3926f027b7bc559d652c891c3b28c3d34908910cc7e8a1ece820a1256681" semantic="2bd244a5d31a617023280cebe73ed76e6707504c1aa55fb88a54a1ce79844121" review="needs_review" -->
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
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END TFollowDecelBoost -->

<!-- CARROT:SETTING:END TFollowDecelBoost -->
