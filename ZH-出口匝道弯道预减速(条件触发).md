<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviRampCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 出口匝道弯道预减速（条件触发）

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRampCurveControl -->
<a id="VehicleNaviRampCurveControl"></a>

## 出口匝道弯道预减速（条件触发）

`VehicleNaviRampCurveControl`

开启原车导航弯道减速后，仅在确认附近出口及方向且只开启对应转向灯时允许出口匝道减速。方向不明、双闪或无关分支路径不使用。

<!-- CARROT:AUTO:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="3c5392e7dd9359da8c36f328e1208755bc5a4190ad4db7b42e3720b498789236" semantic="ee2a52acd5305f6b3c38ac12c5f133dd2085dc76feb7bc0a29224bb86753cf1a" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `1`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRampCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:REVIEW reviewed-for="ee2a52acd5305f6b3c38ac12c5f133dd2085dc76feb7bc0a29224bb86753cf1a" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启时，在附近出口方向与单侧转向灯一致的情况下使用支持的匝道弯道。关闭时排除匝道分支弯道。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

须先开启原车导航弯道减速控制。方向不明或开启双闪时不应用。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

不使用无关分支路径；仅有转向灯不能补足缺失的匝道信息。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviRampCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviRampCurveControl -->
