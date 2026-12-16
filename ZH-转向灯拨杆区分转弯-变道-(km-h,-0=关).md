<!-- CARROT:GENERATED schema="1" locale="zh" group="INDICATOR_LEVER" param="BlinkerLatchedTurn" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 转向灯拨杆区分转弯/变道 (km/h, 0=关)

**菜单:** 车辆与硬件 \> 转向灯控制 \> 拨杆操作

---

<!-- CARROT:SETTING:BEGIN BlinkerLatchedTurn -->
<a id="BlinkerLatchedTurn"></a>

## 转向灯拨杆区分转弯/变道 (km/h, 0=关)

`BlinkerLatchedTurn`

0: 关闭 不超过设定车速时，轻拨闪两次后将拨杆推到底视为转弯。 其他情况视为变道。仅适用于支持的现代 CAN-FD 车辆。

<!-- CARROT:AUTO:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:AUTO:SOURCE facts="a3d1894b8bc959a0d203398137e03935b33ec3ccf24285e0afe8127d9ae932fe" semantic="deb60f74d520e0d4a00b8d3120d23d6918e9ed0d9e53ee22c1d8c04447846804" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h`
- **范围:** `0km/h` ~ `80km/h`
- **步长:** `5`
- **显示单位:** `km/h`
- **菜单:** 车辆与硬件 \> 转向灯控制 \> 拨杆操作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END BlinkerLatchedTurn -->

<!-- CARROT:MANUAL:BEGIN BlinkerLatchedTurn -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

关闭公制后，网页显示、数字输入和+/−使用mph。输入按原有存储精度取整后重新显示；说明中的示例仍按其明确标出的单位理解，不迁移现有保存值或配置文件。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END BlinkerLatchedTurn -->

<!-- CARROT:SETTING:END BlinkerLatchedTurn -->
