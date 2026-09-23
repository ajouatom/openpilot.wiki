<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CanfdStopRetry" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CANFD 停车重试（试验）

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CanfdStopRetry -->
<a id="CanfdStopRetry"></a>

## CANFD 停车重试（试验）

`CanfdStopRetry`

默认关闭。用于现代/起亚 CANFD 的 openpilot 纵向控制试验功能。开启后提前判断普通 ACC 的低速停车，发出停车请求时从上一加速度输出逐渐趋近 -0.50m/s²。软驻车先发送负加速度请求；若持续移动则减速并重试一次。尚未验证所有车型均能完全停车。行驶中更改约 0.5 秒内生效；关闭后恢复原有方式。

<!-- CARROT:AUTO:BEGIN CanfdStopRetry -->
<!-- CARROT:AUTO:SOURCE facts="30f937f87f0168abaefdbafc852f7b1614ed7bc76a5156bf3d967d5cb6978a2d" semantic="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CanfdStopRetry -->

<!-- CARROT:MANUAL:BEGIN CanfdStopRetry -->
<!-- CARROT:REVIEW reviewed-for="b790d5ccd5699a7dd7e5ab8215a520e16c220d973589d37a8c5c898e462227d3" reviewed-at="2026-09-23T01:13:13Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

适用于现代/起亚 CANFD 的 openpilot 纵向控制；关闭时保留原有方式。开启后提前判断普通 ACC 的低速停车，并在实际加速度达到 -0.50 m/s² 或以上时进入停车阶段。

静止软驻车先请求负 aReq，发送两帧 aReqValue 不高于 -0.50 m/s² 的报文后才开启 StopReq。踩住制动踏板时，仅在软驻车已准备好且所有速度输入均不超过 0.10 m/s 时允许准备。

StopReq 开启时，两个 aReq 字段从上一 aReqValue 输出开始，逐渐趋近 -0.50 m/s²。-0.30 会变得更负，-1.00 会变得较不负；起始值为正时先限制为零。

InfoDisplay 和 byte7 为零，Lower 使用固定试验值 0.20。若持续移动则减速并重试一次，仍从上一输出继续收敛；之后仍移动时保持负加速度请求，不反复切换。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

无需重启，行驶中更改也会在约 0.5 秒内生效。仅切换开关时重置重试状态；设置不变则保留正在进行的重试。

<!-- CARROT:NOTICE level="CAUTION" -->
> [!CAUTION]
> 尚未证实所有车型均能完全停车或防止碰撞。请仅在能够直接制动的受控场地验证。停车时切换也会改变请求方式；关闭后将在下一次设置刷新时恢复原有方式。
<!-- CARROT:NOTICE:END -->
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

普通 ACC 最多提前一秒判断计划停车，不改变加速度规划或混合模式的停车判断。收敛速度遵循车型的停车加速度变化率和 jerk 限制，不越过目标值。软驻车准备时间也受 jerk 限制影响。参阅[停车控制指南](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md)。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END CanfdStopRetry -->

<!-- CARROT:SETTING:END CanfdStopRetry -->
