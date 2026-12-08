<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AtcPreLaneChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 分岔提前变道(0)

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AtcPreLaneChange -->
<a id="AtcPreLaneChange"></a>

## ATC 分岔提前变道(0)

`AtcPreLaneChange`

默认关闭。在高速公路分岔前2公里内逐条向目标方向变道。市区转弯准备限于500米内，且需已验证的当前及总车道信息（目前为EV4）。也启用左侧ATC自动变道。左右两侧均需新鲜车辆及车道数据、已知虚线、前方间距、后侧信息及持续确认；缺少信息则不开始。

<!-- CARROT:AUTO:BEGIN AtcPreLaneChange -->
<!-- CARROT:AUTO:SOURCE facts="9e29337ae39d6193076e444f4a2c4777ff711f8213b9078b8d7d2f6426563553" semantic="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AtcPreLaneChange -->

<!-- CARROT:MANUAL:BEGIN AtcPreLaneChange -->
<!-- CARROT:REVIEW reviewed-for="5ebc7ca25ca58ca6d2281fa9b329cf81453050f7ec8966df4bf8d4b047bdfb8b" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

在高速公路分岔前2公里内逐条向目标方向变道。市区转弯准备限于500米内，且需已验证的当前及总车道信息（目前为EV4）。也启用左侧ATC自动变道。左右两侧均需新鲜车辆及车道数据、已知虚线、前方间距、后侧信息及持续确认；缺少信息则不开始。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

用于Carrot ATC及未启用专用设置的vNAVI。关闭后不生成新的提前变道请求；输入信息不足时，即使开启也不会自动开始。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/lane-change.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AtcPreLaneChange -->

<!-- CARROT:SETTING:END AtcPreLaneChange -->
