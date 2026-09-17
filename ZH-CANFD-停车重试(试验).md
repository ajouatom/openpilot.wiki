<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 停车重试（试验）

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 停车重试（试验）

`CanfdStopRetry`

默认关闭。用于现代/起亚 CANFD 的 openpilot 纵向控制试验功能。关闭时保留原有停车控制；开启后发送类似原厂的停车请求，若持续移动则减速并重试。尚未验证所有车型均能完全停车。更改后请重启设备。

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="3ad08d89036558bbcc283e4e3dc9c57e692d488ac330c14474d6cb8c8d79651d" semantic="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
