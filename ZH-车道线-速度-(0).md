<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANEMODE" param="UseLaneLineSpeed" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 车道线: 速度 (0)

**菜单:** 驾驶控制 \> 转向 \> 车道模式

---

<!-- CARROT:SETTING:BEGIN UseLaneLineSpeed -->
<a id="UseLaneLineSpeed"></a>

## 车道线: 速度 (0)

`UseLaneLineSpeed`

达到设定车速后启用车道模式。预测车速骤降时暂时切换至无车道线模式。

<!-- CARROT:AUTO:BEGIN UseLaneLineSpeed -->
<!-- CARROT:AUTO:SOURCE facts="56404929527ebfd9e251ccdd44f2d44e640cd7d24fa1d776801a2794443b1861" semantic="49badd7f3ba6a4f227590679d1f016ad4091854dd92900c6c5cf71983ae053d4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `0km/h / mph (IsMetric)`
- **范围:** `0km/h / mph (IsMetric)` ~ `200km/h / mph (IsMetric)`
- **步长:** `1`
- **显示单位:** `km/h / mph (IsMetric)`
- **菜单:** 驾驶控制 \> 转向 \> 车道模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END UseLaneLineSpeed -->

<!-- CARROT:MANUAL:BEGIN UseLaneLineSpeed -->
<!-- CARROT:REVIEW reviewed-for="" -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

此项根据设备单位选项按公里/小时或英里/小时解释。网页显示和输入使用同一单位，不迁移现有保存值或配置文件数值。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END UseLaneLineSpeed -->

<!-- CARROT:SETTING:END UseLaneLineSpeed -->
