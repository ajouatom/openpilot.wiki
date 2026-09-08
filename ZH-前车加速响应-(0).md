<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_GAP" param="LeadAccelResponse" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 前车加速响应 (0)

**菜单:** 驾驶控制 \> 巡航与车距 \> 车距

---

<!-- CARROT:SETTING:BEGIN LeadAccelResponse -->
<a id="LeadAccelResponse"></a>

## 前车加速响应 (0)

`LeadAccelResponse`

在所有跟车距离级别中，根据驾驶者偏好设置 MPC 对前车起步或加速的响应。以当前车距级别的 TF 为目标；响应强度 4～5 级在前车加速时优先采用该车距级别的 TFollowGap 设置。各级激活 aChangeCost 为 170/130/80/36/10，现有 jerk 代价的附加倍率为 95/80/60/35/15%。1～2 级较柔和，3 级适合日常轻快跟车，4 级为急迫跟车，5 级为最大测试跟车。稳定雷达前车存在时，3/4/5 级在 MPC 来源为 cruise 时也可工作。不会在 MPC 之后额外增加加速度，并继续遵守 CruiseMaxVals、弯道、插入预减速和危险距离限制；达到设定 TF 或前车停止加速时立即恢复默认 MPC 代价和减速控制。 变道开始和结束阶段禁用此加速响应增强及 4–5 级 TF 例外，保持正常基础车距。

<!-- CARROT:AUTO:BEGIN LeadAccelResponse -->
<!-- CARROT:AUTO:SOURCE facts="6bb83a8c48544cc9e0153185b787f63ca7cdac02c0c795f76a0489fb6016a7f1" semantic="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 关闭 (`0`)
- **范围:** 关闭 (`0`) ~ 5 最大跟随（测试） (`5`)
- **步长:** `1`
- **选项:** `0` 关闭, `1` 1 弱响应, `2` 2 平缓响应, `3` 3 轻快（推荐）, `4` 4 快速跟随, `5` 5 最大跟随（测试）
- **菜单:** 驾驶控制 \> 巡航与车距 \> 车距
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END LeadAccelResponse -->

<!-- CARROT:MANUAL:BEGIN LeadAccelResponse -->
<!-- CARROT:REVIEW reviewed-for="25482ccb4a27e4afd689397ead6f7cb8fbdc8fd67e0b6313e9acc12b57916f80" reviewed-at="2026-09-08T22:51:07.248310+00:00" -->
<!-- CARROT:MANUAL:END LeadAccelResponse -->

<!-- CARROT:SETTING:END LeadAccelResponse -->
