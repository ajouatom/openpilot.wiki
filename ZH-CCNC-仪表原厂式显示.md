<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_CANFD" param="CcncClusterDisplay" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# CCNC 仪表原厂式显示

**菜单:** 车辆与硬件 \> CANFD·HDA

---

<!-- CARROT:SETTING:BEGIN CcncClusterDisplay -->
<a id="CcncClusterDisplay"></a>

## CCNC 仪表原厂式显示

`CcncClusterDisplay`

在 CCNC 仪表上以原车样式显示车道线、转向状态、车距和警告。 显示内容因车型而异。

<!-- CARROT:AUTO:BEGIN CcncClusterDisplay -->
<!-- CARROT:AUTO:SOURCE facts="533e6874a9707a5d7df35eecc6bfa97ebccb771b727318116bfd2e67ba101157" semantic="056f0f091ae1c9f01d86c440eaa47f827961d6f11e69cd47b837ff145a617ea9" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 车辆与硬件 \> CANFD·HDA
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CcncClusterDisplay -->

<!-- CARROT:MANUAL:BEGIN CcncClusterDisplay -->
<!-- CARROT:REVIEW reviewed-for="51f05ac1b11c155f7bc0190c1fc950a3b08c18761a77b6a68f9ed9e16b394137" reviewed-at="2026-11-16T08:00:00+09:00" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

开启后在CCNC仪表显示车道可见性、转向状态、目标车距环、接管提示及部分警告。虚线和HDP图标按支持车型列表启用。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

适用于摄像头SCC CAN-FD和openpilot纵向控制, 需接收到原厂仪表报文。
<!-- CARROT:SECTION:END USAGE -->
<!-- CARROT:MANUAL:END CcncClusterDisplay -->

<!-- CARROT:SETTING:END CcncClusterDisplay -->
