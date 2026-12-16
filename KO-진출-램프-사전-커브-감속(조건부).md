<!-- CARROT:GENERATED schema="1" locale="ko" group="VNAVI_CURVE" param="VehicleNaviRampCurveControl" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 진출 램프 사전 커브 감속(조건부)

**메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기

---

<!-- CARROT:SETTING:BEGIN VehicleNaviRampCurveControl -->
<a id="VehicleNaviRampCurveControl"></a>

## 진출 램프 사전 커브 감속(조건부)

`VehicleNaviRampCurveControl`

가까운 진출 방향과 깜박이 방향이 일치하면 램프 커브에서 미리 감속함. 비상등은 제외함.

<!-- CARROT:AUTO:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:AUTO:SOURCE facts="b480686bdc4a9d565966fb2d8230b158b297ab29a862cdaf5bfd5dc0406e0f14" semantic="97274fdee125f02cf4b4356aa9c231887c9ac326ca92996446ed86baa6082ad3" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `1`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 순정 내비 (vNAVI) \> 커브·램프·분기
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END VehicleNaviRampCurveControl -->

<!-- CARROT:MANUAL:BEGIN VehicleNaviRampCurveControl -->
<!-- CARROT:REVIEW reviewed-for="ee2a52acd5305f6b3c38ac12c5f133dd2085dc76feb7bc0a29224bb86753cf1a" reviewed-at="2026-11-27T03:38:19Z" -->
<!-- CARROT:SECTION:BEGIN BEHAVIOR -->
### 동작

켜면 가까운 진출 지점의 방향과 단일 깜빡이가 일치할 때 지원되는 램프 커브를 사용합니다. 끄면 램프 분기의 커브는 제외합니다.
<!-- CARROT:SECTION:END BEHAVIOR -->

<!-- CARROT:SECTION:BEGIN USAGE -->
### 사용

차량 내비 커브 감속 제어가 필요합니다. 방향을 알 수 없거나 비상등이 켜져 있으면 적용하지 않습니다.
<!-- CARROT:SECTION:END USAGE -->

<!-- CARROT:SECTION:BEGIN REFERENCE -->
### 참고

본선과 무관한 다른 분기 경로는 사용하지 않습니다. 깜빡이만으로 램프 정보를 만들어 내지 않습니다.
<!-- CARROT:SECTION:END REFERENCE -->

<!-- CARROT:MANUAL:END VehicleNaviRampCurveControl -->

<!-- CARROT:SETTING:END VehicleNaviRampCurveControl -->
