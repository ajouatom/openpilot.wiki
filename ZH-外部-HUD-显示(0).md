<!-- CARROT:GENERATED schema="1" locale="zh" group="HUD_BASIC" param="ClusterHud" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 外部 HUD 显示(0)

**菜单:** 显示 \> 外部HUD \> 基本

---

<!-- CARROT:SETTING:BEGIN ClusterHud -->
<a id="ClusterHud"></a>

## 外部 HUD 显示(0)

`ClusterHud`

0: 关闭 1: TURZX 9.2 英寸 适用于通过 USB 直接连接到主机的 HUD 或已注册的 ESP32-S3 Wi-Fi HUD。连接到 Jetson 的 HUD 不受此设置影响，会自动运行。熄火后关闭屏幕，常亮输出由 HUD 调试设置控制。 主机输出为 10 FPS，eGPU 启用时为 5 FPS；Jetson 输出为 10 FPS。CPU 分配和优先级自动管理。 S3 Wi-Fi 默认使用 JPEG 质量 50、15 FPS，eGPU 启用时最高 5 FPS。需要首次通过 USB 或手机注册，并连接同一 2.4GHz 网络。

<!-- CARROT:AUTO:BEGIN ClusterHud -->
<!-- CARROT:AUTO:SOURCE facts="c6e901adf59d32c2e271bae723c2f0aaf7c9098b2eb850813f8caff927b1bdd9" semantic="06b80feb910238f07a5144172d6274adc06d87b5dbdbb76ec98c82ce98ad35d1" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 开关
- **默认值:** `0`
- **范围:** `0` ~ `1`
- **菜单:** 显示 \> 外部HUD \> 基本
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END ClusterHud -->

<!-- CARROT:MANUAL:BEGIN ClusterHud -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END ClusterHud -->

<!-- CARROT:SETTING:END ClusterHud -->
