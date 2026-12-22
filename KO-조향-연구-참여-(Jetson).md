<!-- CARROT:GENERATED schema="1" locale="ko" group="CRUISE_CARROT" param="CarrotResearchMode" -->
<!-- CARROT:AUTHORING guide="https://github.com/ajouatom/openpilot/blob/carrot-wip/tools/docs/wiki_settings/AUTHORING_GUIDE.md" editable="CARROT:MANUAL only" -->
# 조향 연구 참여 (Jetson)

**메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈

---

<!-- CARROT:SETTING:BEGIN CarrotResearchMode -->
<a id="CarrotResearchMode"></a>

## 조향 연구 참여 (Jetson)

`CarrotResearchMode`

기본 꺼짐. 콤마4 + Jetson Springbock NOO v8, 당근크루즈모드 1~3, 로깅 허용 필요. 같은 네트워크의 당근웹에서 직접 켠 뒤 두 기기를 재시작하세요. 수동 조향 3.6~36km/h에서 영상 특징으로 예측만 비교합니다. 차량 제어와 자동 전송은 없습니다. 시동을 끈 뒤 도구 → Settings에서 요약을 저장할 수 있습니다. 끄면 수집을 중단하고 최근 통계 최대 8개는 유지합니다.

<!-- CARROT:AUTO:BEGIN CarrotResearchMode -->
<!-- CARROT:AUTO:SOURCE facts="6ab7ef2697ff15c22d6d3ab8e84f5214b1a636344c79674d70d89c2f57a16c17" semantic="d817415a73c9550dd1859a7e92bbb489e0aae8a7e1784a1ae00e440cfd13ca20" review="needs_review" -->
<!-- CARROT:SECTION:BEGIN OVERVIEW -->
- **종류:** 토글
- **기본값:** `0`
- **범위:** `0` ~ `1`
- **메뉴:** 주행 제어 \> 크루즈·차간 \> 당근 크루즈
<!-- CARROT:SECTION:END OVERVIEW -->
<!-- CARROT:AUTO:END CarrotResearchMode -->

<!-- CARROT:MANUAL:BEGIN CarrotResearchMode -->
<!-- CARROT:REVIEW reviewed-for="" -->
<!-- CARROT:MANUAL:END CarrotResearchMode -->

<!-- CARROT:SETTING:END CarrotResearchMode -->
