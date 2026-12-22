<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_AUTOCRUISE" param="CruiseOnDist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 巡航开启距离(0cm)

**菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航

---

<!-- CARROT:SETTING:BEGIN CruiseOnDist -->
<a id="CruiseOnDist"></a>

## 巡航开启距离(0cm)

`CruiseOnDist`

设为正值时，松开踏板且前车进入设定距离后可开启巡航。自动巡航为1时，低速接近减速的前车可提前恢复巡航。

<!-- CARROT:AUTO:BEGIN CruiseOnDist -->
<!-- CARROT:AUTO:SOURCE facts="09faa8828688bd45587c0ede4783da79564f95781df15f52c1c41328443e2cd4" semantic="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0cm`
- **范围:** `0cm` ~ `2500cm`
- **步长:** `50`
- **显示单位:** `cm`
- **菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CruiseOnDist -->

<!-- CARROT:MANUAL:BEGIN CruiseOnDist -->
<!-- CARROT:REVIEW reviewed-for="d6377d0568395e386b2687b8e95221b9c58002cf3060ea29d839fe64703a30b8" reviewed-at="2026-12-22T00:49:08.326935+00:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 动作

数值越大，松开踏板后可开启巡航的距离越远。设为0会关闭此距离条件和低速提前恢复功能，其他自动开启条件仍然有效。

自动巡航为1、横向辅助已开启且两个踏板均已松开时，低速接近减速的前车可在设定距离以外提前恢复巡航。此功能要求由openpilot负责开启巡航。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭公制后，网页显示、数字输入和+/−使用ft。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CruiseOnDist -->

<!-- CARROT:SETTING:END CruiseOnDist -->
