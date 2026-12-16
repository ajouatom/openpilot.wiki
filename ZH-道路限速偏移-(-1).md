<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_LIMIT" param="AutoRoadSpeedLimitOffset" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 道路限速偏移 (-1)

**菜单:** 驾驶控制 \> 速度与减速 \> 限速

---

<!-- CARROT:SETTING:BEGIN AutoRoadSpeedLimitOffset -->
<a id="AutoRoadSpeedLimitOffset"></a>

## 道路限速偏移 (-1)

`AutoRoadSpeedLimitOffset`

-1: 关闭 0 及以上: 在道路限速上加设定值

<!-- CARROT:AUTO:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:AUTO:SOURCE facts="646d508364efba9514bb62581c996567d5e4912b26160e72011e76afc1591b77" semantic="fad9e9c0c4ec5d230a18a4b6c806137bdd721167d55f0c74cd227d83d3ac7afc" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-1km/h`
- **范围:** `-1km/h` ~ `100km/h`
- **步长:** `1`
- **显示单位:** `km/h`
- **菜单:** 驾驶控制 \> 速度与减速 \> 限速
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:MANUAL:BEGIN AutoRoadSpeedLimitOffset -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭公制后，网页显示、数字输入和+/−使用mph。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoRoadSpeedLimitOffset -->

<!-- CARROT:SETTING:END AutoRoadSpeedLimitOffset -->
