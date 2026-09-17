<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 停车重试（试验）

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 停车重试（试验）

`CanfdStopRetry`

默认关闭。用于现代/起亚 CANFD 的 openpilot 纵向控制试验功能。关闭时保留原有停车控制；开启后发送类似原厂的停车请求，若持续移动则减速并重试。尚未验证所有车型均能完全停车。行驶中更改也会在约 0.5 秒内生效，并切换停车请求方式。

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="830544781bf1b756a993af761d01007d5e1f24e53b5730a00e52c08fe6c6f163" semantic="77cf8f06b67cf9a1eafcc5931a60f58b46aa99ea881e20636fc89e2f5a6623e4" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="5b3d1cb7eec758f522b3c9ed4233f18c8454d9a4ec6f626851268864b55874a9" reviewed-at="2026-09-17T01:25:07.628728+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

适用于现代/起亚 CANFD 的 openpilot 纵向控制。关闭时保留原有停车控制；开启后，低速停车请求中的 aReq 为零，若持续移动则解除 StopReq、请求减速并重新请求一次。

重试后仍移动时，持续请求负加速度，不反复切换。开启时 InfoDisplay 和 byte7 为零，停车请求使用固定试验下限，不复制原厂 SCC 值。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

更改后请重启设备。该设置在控制器启动时生效，行驶中修改不会切换停车方式。

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 尚未证实所有车型均能完全停车或防止碰撞。请仅在能够直接制动的受控场地验证；关闭并重启可恢复原有方式。
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

固定停车加速度仍然有效；此设置更改 CAN 输出阶段的停车请求。参阅[停车控制指南](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
