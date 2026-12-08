<!-- CARROT:GENERATED schema="1" locale="zh" group="SPEED_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航合流与分流驾驶辅助

**菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 原车导航合流与分流驾驶辅助

`VehicleNaviJunctionAssist`

外部导航未连接且原车导航确认的分流或合流点在300米以内时，车速超过36公里/小时则将最大加速度限制为0.8米/秒²。踩加速踏板解除，不增加换道或自动超车功能。

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="3e10ebb83b60fb93558c1dd394d22e832bacd03840f2a437cf6e1aec4ff5c35c" semantic="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 速度与减速 \> 弯道与转弯
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviJunctionAssist -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:REVIEW reviewed-for="af8d63142093f468ba2da5049bd36818d6ccbb3f8111c7ec479ab8db3f336aa5" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启时，在原车导航确认的附近合流或分流点降低加速度上限。关闭或踩加速踏板时解除限制。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

与弯道控制开关独立。外部导航连接或导航、道路信息无效时不应用。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

此设置不会发起或取消换道和自动超车。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviJunctionAssist -->

<!-- CARROT:SETTING:END VehicleNaviJunctionAssist -->
