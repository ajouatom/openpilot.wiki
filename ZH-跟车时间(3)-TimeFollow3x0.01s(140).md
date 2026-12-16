<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="TFollowGap3" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 跟车时间(3): TimeFollow3x0.01s(140)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN TFollowGap3 -->
<a id="TFollowGap3"></a>

## 跟车时间(3): TimeFollow3x0.01s(140)

`TFollowGap3`

第 3 档的基础跟车时距。50 表示 0.50 秒。

<!-- CARROT:AUTO:BEGIN TFollowGap3 -->
<!-- CARROT:AUTO:SOURCE facts="f53506c3f3751236910367d1f5de8856949288445020aad2ca3993bdffc5e7b9" semantic="996c243fa91debfe4f7c4c061dd20b2f0ce24f7fbdc97cd112788ed27376d8db" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `140`
- **范围:** `40` ~ `300`
- **步长:** `5`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TFollowGap3 -->

<!-- CARROT:MANUAL:BEGIN TFollowGap3 -->
<!-- CARROT:REVIEW reviewed-for="9716f07b3b27c698d4848f5f0616674737d977a27f883067bb593444a3008774" reviewed-at="2026-09-13T08:45:37.358542+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

巡航车距3级的基本跟车时间。增大则基本车距变长，减小则变短。应用速度TF倍率及驾驶、减速修正。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

保存值50表示0.50秒。不同车距级别可设置相同基本TF和不同前车响应。路径上的横条及米数表示动态修正后的跟车目标距离。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END TFollowGap3 -->

<!-- CARROT:SETTING:END TFollowGap3 -->
