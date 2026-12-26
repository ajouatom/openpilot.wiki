<!-- CARROT:GENERATED schema="1" locale="zh" group="BUTTON_MODE" param="ModeLimiterSync" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# MODE 限速器同步(0)

**菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式

---

<!-- CARROT:SETTING:BEGIN ModeLimiterSync -->
<a id="ModeLimiterSync"></a>

## MODE 限速器同步(0)

`ModeLimiterSync`

在使用 openpilot 纵向控制的传统 CAN 现代·起亚车辆上，用 MODE 选择原车限速器时同时关闭巡航主开关。转向辅助也可能退出。更改后需重启。

<!-- CARROT:AUTO:BEGIN ModeLimiterSync -->
<!-- CARROT:AUTO:SOURCE facts="b7f5dbdc288978597c6a8d7892822e7b7d993b3720bcd11b0b280a4f4e6ca762" semantic="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 按钮·预设 \> 按钮模式
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ModeLimiterSync -->

<!-- CARROT:MANUAL:BEGIN ModeLimiterSync -->
<!-- CARROT:REVIEW reviewed-for="e7c4830e65bb44f3544bc164e1d78f68b7e4250ad7399067404d7f7c981fa305" reviewed-at="2026-12-26T05:26:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

适用于使用 openpilot 纵向控制的传统 CAN 现代和起亚车辆。开启后，按下原车限速按钮会关闭巡航主开关。关闭后仅响应原有的巡航主开关。

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 切换到限速模式会退出已启用的巡航。若未开启常开横向控制，转向辅助也会退出。
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

如果第一代科纳电动版等车型用 MODE 切换后无法退出限速模式，可使用此设置。更改后重启，并在停车时确认 MODE 能按巡航、限速、关闭、巡航的顺序切换。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

不适用于 CAN-FD 或使用独立 CRUISE_BUTTON_ALT 信号的车辆。同时按下两个按钮时，巡航主开关优先。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END ModeLimiterSync -->

<!-- CARROT:SETTING:END ModeLimiterSync -->
