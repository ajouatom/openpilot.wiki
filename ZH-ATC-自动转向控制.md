<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: 自动转向控制

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: 自动转向控制

`AutoTurnControl`

0: 关闭，1: 变道/转弯，2: 变道/转弯+速度，3: 速度。右转前250米自动变道在详细设置中单独开启，仅在模式1或2下工作。

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="d68954848f1dee535b8ccfcb7376207d6a350015158f61371767f9f592d21c3c" semantic="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="58458e90d4761aa634870cc02797cd8fb5a9471568f5abcc919b09f281813461" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

0: 关闭。1: ATC变道/转弯。2: ATC变道/转弯及速度控制。3: 仅速度控制。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

在ATC详细设置中单独开启右转前250米自动变道。仅附加于模式1或2，保留原有ATC转弯和变道。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

重启时旧模式4转换为模式1并开启附加选项。如果附加选项已有设置则保留，不新增速度控制。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
