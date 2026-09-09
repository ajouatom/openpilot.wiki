<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_DRIVE_MODE" param="MyDrivingMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 驾驶模式: 初始 (3)

**菜单:** 驾驶控制 \> 巡航与车距 \> 加速特性 \> 驾驶模式

---

<!-- CARROT:SETTING:BEGIN MyDrivingMode -->
<a id="MyDrivingMode"></a>

## 驾驶模式: 初始 (3)

`MyDrivingMode`

1: 经济 - 加速更平顺，并与前车保持稍大的距离。 2: 安全 - 降低基础加速度上限，并应用车距余量系数。 3: 普通 - 适合日常驾驶的均衡响应。 4: 高速 - 优先更快响应和更强加速，不使用交通信号灯自动停车。 安全模式的4–5级保留原有起步响应和加速增强启动方式。仅当本车加速强于前车、即将追上目标车距时，逐步降低未来的正加速度上限。前车再次加速或车距充分拉开时取消额外限制。不增加新的车距余量，保留安全模式原有的加速上限、TF处理和制动限制。

<!-- CARROT:AUTO:BEGIN MyDrivingMode -->
<!-- CARROT:AUTO:SOURCE facts="31a916cc3f2aefd9c0f101f488763b1f0b5af69c6aebaa354da100929c7b8f9c" semantic="6b811987830600e4279bfe1de3fd4cf67a607b151aad6be7949238a6f30ffd78" review="needs_review" -->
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
