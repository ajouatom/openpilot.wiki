<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 驾驶模式: 初始 (3)

**菜单:** 驾驶控制 \> 巡航与车距 \> 加速特性 \> 驾驶模式

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 驾驶模式: 初始 (3)

`MyDrivingMode`

1: 节能 - 最大加速度×0.9，时间车距×1.1，前车响应最高2。 2: 安全 - 最大加速度×0.8，时间车距×1.2，前车响应最高3，并保留提前平缓减速的余量。 3: 普通 - 基本加速和车距，使用所选响应。 4: 高速 - 最大加速度×1.2，保留所选响应，禁用红绿灯停车。 不再叠加模式专用的加加速度调整，模式车距余量逐渐释放。较低响应值和0不会提高。

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="5335778b6201df72ae3a866c83a16bd6c106449cf9fce68781431cc7179ddbaf" semantic="6405b6142b9c6696548a67a172fbe0c6fcae9520e0055bb628b5ca3647987b6e" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `3`
- **范围:** `1` ~ `4`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 加速特性 \> 驾驶模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END MyDrivingMode -->

<!-- CARROT:MANUAL:BEGIN MyDrivingMode -->
<!-- CARROT:REVIEW reviewed-for="6b811987830600e4279bfe1de3fd4cf67a607b151aad6be7949238a6f30ffd78" reviewed-at="2026-09-09T10:04:07.682570+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 运行方式

安全模式的4–5级保留原有起步响应和加速增强启动方式。仅当本车加速强于前车、即将追上目标车距时，逐步降低未来的正加速度上限。前车再次加速或车距充分拉开时取消额外限制。不增加新的车距余量，保留安全模式原有的加速上限、TF处理和制动限制。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END MyDrivingMode -->

<!-- CARROT:SETTING:END MyDrivingMode -->
