<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_CURVE" param="VehicleNaviJunctionAssist" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 原车导航合流与分流驾驶辅助

**菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流

---

<!-- CARROT:SETTING:BEGIN VehicleNaviJunctionAssist -->
<a id="VehicleNaviJunctionAssist"></a>

## 原车导航合流与分流驾驶辅助

`VehicleNaviJunctionAssist`

仅使用原车导航时，距分岔或合流点 300 米内且车速超过 36 km/h，将加速度限制为 0.8 m/s²。 踩油门解除。

<!-- CARROT:AUTO:BEGIN VehicleNaviJunctionAssist -->
<!-- CARROT:AUTO:SOURCE facts="5b534fcd62557320895d8401ddad63d704c2c60d4e83745d1364269186057567" semantic="28948a6923ce5cbc5cec879d56916d9d44ab24cc438baa6e1fb468770579b110" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 原车导航 (vNAVI) \> 弯道·匝道·分流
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
