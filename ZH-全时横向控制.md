<!-- CARROT:GENERATED schema="1" locale="zh" group="BASIC_START" param="AlwaysLateral" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 全时横向控制

**菜单:** 驾驶控制 \> 启动·自动 \> 起步动作

---

<!-- CARROT:SETTING:BEGIN AlwaysLateral -->
<a id="AlwaysLateral"></a>

## 全时横向控制

`AlwaysLateral`

即使巡航未激活，也允许横向控制。 Tesla 在实际静止时可以转向；低速移动时仍遵守最低转向速度限制。 0: 关闭, 1: 开启

<!-- CARROT:AUTO:BEGIN AlwaysLateral -->
<!-- CARROT:AUTO:SOURCE facts="36632ddc1db12cbb7501375605c8fb95a05e56d0136a4528c753e0f9b2e8526b" semantic="68fe0beae26d6e54e36e481b2840529e7677c10d4c3c5c957284c8b2d2e9e31e" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 驾驶控制 \> 启动·自动 \> 起步动作
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END AlwaysLateral -->

<!-- CARROT:MANUAL:BEGIN AlwaysLateral -->
<!-- CARROT:REVIEW reviewed-for="68fe0beae26d6e54e36e481b2840529e7677c10d4c3c5c957284c8b2d2e9e31e" reviewed-at="2026-09-08T18:00:00+09:00" -->

<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 工作方式

- **开启：** 前进挡且横向控制已启用时，巡航关闭或行驶中踩刹车取消巡航后仍可转向。
- **关闭：** 仅在驾驶控制激活时转向。

此设置不改变加速或制动，也不会自行开启横向控制。
支持的 Tesla 车型在前进挡且横向控制已启用时，完全静止也可保持转向控制。车辆移动时仍受最低转向速度限制；转向故障或横向控制关闭时不会转向。
<!-- CARROT:SECTION:END BEHAVIOR -->
<!-- CARROT:MANUAL:END AlwaysLateral -->

<!-- CARROT:SETTING:END AlwaysLateral -->
