<!-- CARROT:GENERATED schema="1" locale="zh" group="DISP_BRIGHT" param="CarrotWebMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 网页版本(0)

**菜单:** 显示 \> 亮度与视图

---

<!-- CARROT:SETTING:BEGIN CarrotWebMode -->
<a id="CarrotWebMode"></a>

## 网页版本(0)

`CarrotWebMode`

0: 经典（默认） 1: 现代（实验） 重启后使用原地址。现代版不提供 AR 叠加和外部终端远程支持。

<!-- CARROT:AUTO:BEGIN CarrotWebMode -->
<!-- CARROT:AUTO:SOURCE facts="c0f09f874e5fa5a009c1993881e98bbc7fc8ae3439e39becb1576c877947d08b" semantic="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" review="current" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **类型:** 选择
- **默认值:** 0 经典 (`0`)
- **范围:** 0 经典 (`0`) ~ 1 现代 (`1`)
- **步长:** `1`
- **选项:** `0` 0 经典, `1` 1 现代
- **菜单:** 显示 \> 亮度与视图
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotWebMode -->

<!-- CARROT:MANUAL:BEGIN CarrotWebMode -->
<!-- CARROT:REVIEW reviewed-for="1e6d798e4d495a1dc86f98e8673090af8c6fb63a686191d8196347b2e7a47b58" reviewed-at="2026-12-26T05:51:12Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 行为

`0` 使用经典网页。`1` 在 comma 3、3X 和 4 的默认外部网页服务上启动现代版。设备上的行车画面单独选择。
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 使用

停车后保存设置并重启。在同一私有网络中使用设备当前 IP 和端口 7000 访问。要恢复经典版，请保存 `0` 并重启。
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 参考

AR 叠加和外部终端远程支持需使用经典版。原有的恢复端口 6999 保留。
<!-- CARROT:SECTION:END REFERENCE -->
<!-- CARROT:MANUAL:END CarrotWebMode -->

<!-- CARROT:SETTING:END CarrotWebMode -->
