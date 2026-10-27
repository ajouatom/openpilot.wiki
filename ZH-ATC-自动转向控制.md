<!-- CARROT:GENERATED schema="1" locale="zh" group="STEER_LANECHANGE" param="AutoTurnControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# ATC: 自动转向控制

**菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)

---

<!-- CARROT:SETTING:BEGIN AutoTurnControl -->
<a id="AutoTurnControl"></a>

## ATC: 自动转向控制

`AutoTurnControl`

0: 不使用, 1: 变道, 2: 变道+速度, 3: 速度, 4: TBT右转指示灯触发。满足变道速度条件且距离右转250米以内，在开始转弯前检查。需要AutoBlinkerControl=2且无需扭矩确认，检查BSD、后方20米间距和右侧车道，沿用现有变道逻辑。

<!-- CARROT:AUTO:BEGIN AutoTurnControl -->
<!-- CARROT:AUTO:SOURCE facts="319829395acfa36eded62b24d52a50a22ab47a4e118e915d980fcc9afd691936" semantic="171bd3d28ba9fc32f0b4656f2e324a2b7c90b67e8509e4b3ad2e537f80eb687c" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** `0`
- **范围:** `0` ~ `4`
- **步长:** `1`
- **菜单:** 驾驶控制 \> 转向 \> 变道 (自动转向)
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AutoTurnControl -->

<!-- CARROT:MANUAL:BEGIN AutoTurnControl -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

- `0`：关闭。
- `1`：原有 ATC 变道。
- `2`：原有 ATC 变道和速度控制。
- `3`：仅 ATC 速度控制。
- `4`：达到变道允许速度且距 TBT 右转不超过 250m 时，在转弯开始前仅触发右转向灯，由原有变道逻辑处理灯光反馈。不同时启用模式 2 的速度控制。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

模式 4 需要支持的 Ioniq 5 PE/Jetson USB2CAN 配置、自动转向灯模式 2 和无需扭矩确认的变道设置。检查右侧车道、BSD 和新鲜后方距离；小于 20m、饱和或无效数据会阻止触发。完成且灯熄灭后再次检查，驾驶员转动方向盘会取消。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

距离固定为 250m，不与速度相加。未检测到车辆不代表后方空间安全；未完成道路安全验证。原有手动及遥控变道条件不变。
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END AutoTurnControl -->

<!-- CARROT:SETTING:END AutoTurnControl -->
