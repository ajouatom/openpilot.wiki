<!-- CARROT:GENERATED schema="1" locale="zh" group="VEH_HYUNDAI" param="HyundaiCameraSCC" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 现代: 摄像头 SCC (0)

**菜单:** 车辆与硬件 \> 现代·起亚

---

<!-- CARROT:SETTING:BEGIN HyundaiCameraSCC -->
<a id="HyundaiCameraSCC"></a>

## 现代: 摄像头 SCC (0)

`HyundaiCameraSCC`

1: 纵向控制车辆, 2: 巡航状态同步 (CAN-FD 车辆), 3: 原厂巡航 (CANFD 纵向线束) 关闭时，若在摄像头总线上检测到 SCC，发生 CAN 错误时会提示启用此设置。已配置摄像头 SCC 的车型除外。 CAN-FD CameraSCC 使用 openpilot 纵向控制并启用角雷达时，在 CAN 有效、D 挡、松开制动且车速超过 10.8 km/h 的条件下，会周期性请求开启原厂 SCC MAIN。此功能独立于 AutoEngage 和 Carrot 巡航激活状态，MAIN 开启后停止该请求。SET 和停车后恢复请求仍要求 Carrot 巡航处于激活状态。

<!-- CARROT:AUTO:BEGIN HyundaiCameraSCC -->
<!-- CARROT:AUTO:SOURCE facts="5b9f9e228fcd9f8c61b00ab39becc44341b88ca469de6ae9363e09ff56dd65ce" semantic="37b2919113d60dd86989f5899c5ec5ff580ff7614b2ebcd329c51159e69f283b" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 分段选择
- **默认值:** `0`
- **范围:** `0` ~ `3`
- **步长:** `1`
- **菜单:** 车辆与硬件 \> 现代·起亚
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END HyundaiCameraSCC -->

<!-- CARROT:MANUAL:BEGIN HyundaiCameraSCC -->
<!-- CARROT:REVIEW reviewed-for="0c794f3ced01ec31be91d72669611ae79de254702067540aa4f0dfed647d99f9" reviewed-at="2026-11-03T12:00:00+09:00" -->
<!-- CARROT:MANUAL:END HyundaiCameraSCC -->

<!-- CARROT:SETTING:END HyundaiCameraSCC -->
