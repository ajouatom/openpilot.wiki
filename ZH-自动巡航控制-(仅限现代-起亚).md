<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_AUTOCRUISE" param="AutoCruiseControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自动巡航控制 (仅限现代/起亚)

**菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航

---

<!-- CARROT:SETTING:BEGIN AutoCruiseControl -->
<a id="AutoCruiseControl"></a>

## 自动巡航控制 (仅限现代/起亚)

`AutoCruiseControl`

0: 关闭 1: 自动巡航和软驻车 2–3: 适用于软驻车报错的车辆

<!-- CARROT:AUTO:BEGIN AutoCruiseControl -->
<!-- CARROT:AUTO:SOURCE facts="012887afa68481e448931cd9afc4f05d721e15e4bdb39dec010628e211ece4d2" semantic="9a7c4416d8e7d38c440b471034fd17d6908dbc97616d8a147a8291f2a22a2df2" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 启动·自动 \> 自动巡航
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoCruiseControl -->

<!-- CARROT:MANUAL:BEGIN AutoCruiseControl -->
<!-- CARROT:REVIEW reviewed-for="9a7c4416d8e7d38c440b471034fd17d6908dbc97616d8a147a8291f2a22a2df2" reviewed-at="2026-12-22T00:49:08.326935+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 动作

- 0 关闭自动巡航和软驻车。
- 1 使用自动巡航和标准软驻车。巡航开启距离大于0时，低速接近减速的前车可提前恢复巡航。
- 2和3 使用适用于标准软驻车出现故障的车辆的模式。

中高速行驶时保持原有开启条件。由openpilot控制纵向加减速且雷达持续确认前车减速时，可在恢复巡航后短暂减少初始加速。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AutoCruiseControl -->

<!-- CARROT:SETTING:END AutoCruiseControl -->
