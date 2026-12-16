<!-- CARROT:GENERATED schema="1" locale="zh" group="TESLA_FEATURES" param="TeslaAutoSpeedLimit" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 特斯拉自动滚轮调速

**菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能

---

<!-- CARROT:SETTING:BEGIN TeslaAutoSpeedLimit -->
<a id="TeslaAutoSpeedLimit"></a>

## 特斯拉自动滚轮调速

`TeslaAutoSpeedLimit`

按车辆限速逐档调整巡航车速。手动滚轮操作时暂停。 需额外 CAN 和试验版纵向控制。需完全重启。未经实车验证。

<!-- CARROT:AUTO:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:AUTO:SOURCE facts="7a37a13a26d41a2ef9baca64c09d595a8fc87dfa2393bae5e4bdc5330ec5ae84" semantic="83e3a059d8559b6c78cd8686c0aa2105a4c8f47ed43f0380812d8cc837edbadb" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 特斯拉专用 \> 特斯拉功能
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END TeslaAutoSpeedLimit -->

<!-- CARROT:MANUAL:BEGIN TeslaAutoSpeedLimit -->
<!-- CARROT:REVIEW reviewed-for="7cf8d68622e7057fffed9a2c92aaa4cf80e187ea9e0f2dde2386de259b6ef2ef" -->
导航减速期间，巡航设定速度仍会跟随原车 DAS 限速。仪表设定速度可能高于导航目标，但实际行驶目标仍受现有导航减速限制约束。导航开始或结束不会解除手动滚轮暂停，也不会重置车辆速度变化反馈等待。

此功能仍默认关闭，仍需额外车辆 CAN 和 alpha 纵向控制；修改设置后需完整重启。
<!-- CARROT:MANUAL:END TeslaAutoSpeedLimit -->

<!-- CARROT:SETTING:END TeslaAutoSpeedLimit -->
