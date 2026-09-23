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
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END StoppingAccel -->

<!-- CARROT:SETTING:END StoppingAccel -->
