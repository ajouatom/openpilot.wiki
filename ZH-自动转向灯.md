<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AutoBlinkerControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 自动转向灯

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AutoBlinkerControl -->
<a id="AutoBlinkerControl"></a>

## 自动转向灯

`AutoBlinkerControl`

0：关闭（保留蓝牙轻触）。1：低于5km/h蓝牙保持至转弯结束，从ATC audioTurn提示开始保持，路口停车时不熄灭，实际转弯后方向盘回正时解除。2：另含实际开始的ATC变道，等待时不亮。同方向取消保持，反方向切换。原车拨杆优先。需要支持的Jetson USB-CAN/B1车辆。 ATC在确认发送完成但未亮灯时最多重试一次。有效TBT坐标与车辆GPS确认直行通过后自动取消；位置不可靠时不使用该位置取消判断。

<!-- CARROT:AUTO:BEGIN AutoBlinkerControl -->
<!-- CARROT:AUTO:SOURCE facts="428982a64d96d3c8adb154598e264b9f484fd25fb06808f3a378918c9926552d" semantic="8d622e9c03e78b2dce7d0923d868fd7b3d5b15e53ec85de8637b771dbe489eb5" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `2`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoBlinkerControl -->

<!-- CARROT:MANUAL:BEGIN AutoBlinkerControl -->
<!-- CARROT:REVIEW reviewed-for="8d622e9c03e78b2dce7d0923d868fd7b3d5b15e53ec85de8637b771dbe489eb5" reviewed-at="2026-10-31T02:12:24+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 动作

0关闭自动控制但保留蓝牙单次请求；1保持低速蓝牙信号并从ATC转弯提示开始指示；2增加实际自动变道期间的指示。确认发送后双侧灯持续熄灭1.5秒，可在每次转弯中重试一次；驾驶员取消、发送未确认或通信错误不会重试。

有效TBT坐标与车辆GPS可辅助确认转弯完成，并在确认直行通过后取消。位置不可靠或弯曲接近路段不使用此位置取消判断；相反方向的新提示最多等待3秒，前一次实际转弯完成后才交接。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

仅支持既有Jetson USB-CAN/B1车辆配置。原车拨杆与蓝牙取消优先，保持原有转向与变道准入条件。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

每次请求有4秒亮灯确认限制，重试不延长原有5分钟总上限。同一地点、方向、会话在直行取消后抑制重复提示60秒。该功能不能提前预测驾驶员直行意图，实车验证仍待完成。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END AutoBlinkerControl -->

<!-- CARROT:SETTING:END AutoBlinkerControl -->
