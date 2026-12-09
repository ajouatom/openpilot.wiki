<!-- CARROT:GENERATED schema="1" locale="zh" group="VNAVI_TBT" param="VehicleNaviAtcMapChange" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC 自动切换地图

**菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动

---

<!-- CARROT:SETTING:BEGIN VehicleNaviAtcMapChange -->
<a id="VehicleNaviAtcMapChange"></a>

## ATC 自动切换地图

`VehicleNaviAtcMapChange`

(APN) ATC 激活时开启地图

<!-- CARROT:AUTO:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:AUTO:SOURCE facts="07961607ddcd04216540af861c30ad12bc65b6ac4861e4f1a0cb837a001d03ff" semantic="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** ATC · 自动转向 \> 原车导航 ATC \> TBT · ATC 联动
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviAtcMapChange -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviAtcMapChange -->
<!-- CARROT:REVIEW reviewed-for="32820db617dd772645bc3efd3816db50b157350fd7a06db7d4aa3b38f4736e4e" reviewed-at="2026-12-08T00:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启时会在ATC引导期间请求切换地图显示。关闭时不自动切换；此项不启用转向或减速。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

启用vNAVI路线驾驶和原车专用设置后生效，否则采用共享Carrot ATC设置。更改后请核对导航提示及实际行为。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

实车CAN接收与实际驾驶验证仍需分别检查。 [参考](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/speed-deceleration.md).
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END VehicleNaviAtcMapChange -->

<!-- CARROT:SETTING:END VehicleNaviAtcMapChange -->
