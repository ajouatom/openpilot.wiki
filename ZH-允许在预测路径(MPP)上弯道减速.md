<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviCurveMppControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 允许在预测路径(MPP)上弯道减速

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviCurveMppControl -->
<a id="VehicleNaviCurveMppControl"></a>

## 允许在预测路径(MPP)上弯道减速

`VehicleNaviCurveMppControl`

关闭: 仅导航路线 开启: 包含未设目的地的预测路线

<!-- CARROT:AUTO:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:AUTO:SOURCE facts="a00bf14079981520518dbf10d6275cad7f04e40f7eb3da087c5c9bc269131599" semantic="28898aac253a0b468498f2e73bd64d693173f6391a82ce20b5b0c610ed0230d6" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviCurveMppControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviCurveMppControl -->
<!-- CARROT:REVIEW reviewed-for="f2bc892c64eb962d067a221b6525848640d49c1862ae2671480f736fcd7770e8" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启时也允许未设目的地的预测路径。关闭时仅使用目的地引导路径的弯道。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

须先开启原车导航弯道减速控制；无法确认路径时均不减速。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

预测路径不代表驶出意图；匝道仍需满足独立的方向确认条件。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviCurveMppControl -->

<!-- CARROT:SETTING:END VehicleNaviCurveMppControl -->
