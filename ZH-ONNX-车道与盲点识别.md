<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="ShareData" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ONNX 车道与盲点识别

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN ShareData -->
<a id="ShareData"></a>

## ONNX 车道与盲点识别

`ShareData`

开启后在 comma 设备上识别实线、虚线和摄像头盲点。BSD 仅在车速 30–120 km/h、已指定变道方向且目标车道宽度至少 3 m 时检查该侧。关闭后停止视觉服务，保留车辆原有 BSD。mici 显示车道类型、处理耗时和 BSD 状态。

<!-- CARROT:AUTO:BEGIN ShareData -->
<!-- CARROT:AUTO:SOURCE facts="2c701f26dd1544d0d5ca4123c435aca4bf368259fddc15212e99a93543f6eac3" semantic="a67663a83cbf6b512d805363503b54993ba9ef957d82be9a436632fd3871df50" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ShareData -->

<!-- CARROT:MANUAL:BEGIN ShareData -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ShareData -->

<!-- CARROT:SETTING:END ShareData -->
