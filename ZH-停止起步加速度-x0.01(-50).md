<!-- CARROT:GENERATED schema="1" locale="zh" group="CRUISE_STOPGO" param="StoppingAccel" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 停止起步加速度 x0.01(-50)

**菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步

---

<!-- CARROT:SETTING:BEGIN StoppingAccel -->
<a id="StoppingAccel"></a>

## 停止起步加速度 x0.01(-50)

`StoppingAccel`

调整停止控制的加速度进入阈值和减速目标。仅可设置-100至-50；-50代表-0.50m/s²。数值越负，减速目标越强。已有更强的制动请求保持不变，软保持使用车型的停车保持加速度。修改约一秒内生效，行驶中也适用。

<!-- CARROT:AUTO:BEGIN StoppingAccel -->
<!-- CARROT:AUTO:SOURCE facts="f987c80917f47e1fc418a4492f75f3222c90096b6a748275e12c2776aa3ae1eb" semantic="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 数值
- **默认值:** `-50`
- **范围:** `-100` ~ `-50`
- **步长:** `10`
- **菜单:** 驾驶控制 \> 巡航与车距 \> 停车与再起步
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END StoppingAccel -->

<!-- CARROT:MANUAL:BEGIN StoppingAccel -->
<!-- CARROT:REVIEW reviewed-for="8cf920bceda9af4842b28a0d610b27791e27425bd798ac75bc1decc6eb97aa48" reviewed-at="2026-09-23T12:54:16+00:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

**调高（负值减小）：** 减弱减速目标，并延后通常以加速度为条件的停止控制切换。

**调低（负值增大）：** 增强减速目标并提前切换，可能增加停车冲击。已有更强的减速请求保持不变；软保持使用车型的停车保持加速度。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

修改约一秒内生效，行驶中也适用。停车过程中改为较弱目标，不会立即减弱已经达到的更强制动输出。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

存储值乘以0.01得到m/s²。控制代码也会限制设置范围。原车ACC纵向控制不直接使用此设置；CANFD停止重试无需单独开关，继续生效。参见[停车与再起步指南](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/cruise-gap.md#stop-resume)。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->
