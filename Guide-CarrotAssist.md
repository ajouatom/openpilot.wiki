# CarrotAssist 음성 설정 도우미

CarrotAssist는 Android에서 당근 기기를 자동으로 찾고 Carrot Web과 휴대폰 음성비서를 함께 사용하는 앱입니다. ChatGPT 연결 후 설정을 검색·설명하고 화면을 열 수 있으며, 별도 허용 시 현재 설정값 조회와 확인 후 변경을 지원합니다.

- [한국어 설치·연결·사용 설명서](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/ko/carrot-assist.md)
- [English guide](https://github.com/ajouatom/openpilot/blob/carrot-wip/docs/user/en/carrot-assist.md)
- [Android APK 다운로드](https://github.com/ajouatom/openpilot/releases/tag/carrot-assist-v0.2.0)

## 처음 사용할 때

1. 당근 기기를 최신 `carrot-wip`으로 업데이트하고 재시작합니다.
2. 휴대폰과 당근 기기를 같은 네트워크에 연결하고 APK를 설치합니다.
3. CarrotAssist에서 기기를 연 뒤 **도구 > ChatGPT 설정 도우미**의 **당근 연결 주소 복사**, **ChatGPT 연결 화면 열기**를 이용합니다.
4. 본인 ChatGPT 계정에 사용자 정의 MCP를 추가합니다. 인증 방식 목록에서 OAuth를 선택하고 연결합니다. 당근 승인 페이지가 열리면 앱에서 새 연결 코드를 만들어 입력합니다. 설정값 변경은 앱과 연결 승인 화면 양쪽에서 별도 허용합니다.
5. Android 기본 음성비서를 ChatGPT로 지정하고 앱 오른쪽 위 마이크로 호출합니다.

5분은 최초 승인 코드의 유효시간이며, 정상 연결 후 매번 코드를 입력하지 않습니다. 최초 설정과 앱 설치는 정차 후 진행하세요. 자세한 순서와 서버 주소는 위 설명서에 있습니다.

## 사용 예와 지원 범위

“깜박이 설정 찾아줘”, “첫 번째 설정을 설명해줘”, “차간거리 설정을 열어줘”처럼 말합니다. 값 변경은 현재 값과 제안값을 듣고 확인한 뒤 적용합니다. 지원하는 주행 관련 설정도 주행 중 변경할 수 있으며, 최초 권한 허용만 정차·주행 보조 해제 상태에서 진행합니다. 실제 반영 시점은 각 설정의 기존 동작을 따릅니다. 실제 크루즈 속도 조작·차선변경 실행·방향지시등 직접 제어·로그 업로드는 이번 버전에 포함되지 않습니다.

ChatGPT에 사용자 정의 MCP를 추가할 수 있어야 하며 무료 계정 지원은 아직 확인되지 않았습니다. 사용자의 AI 대화는 사용자 자신의 ChatGPT 계정으로 처리됩니다. Gemini와 기존 Google Assistant를 통한 당근 설정 조작은 지원으로 안내하지 않습니다.

앱은 새 버전을 자동 확인하고 사용자가 Android 설치 화면에서 업데이트를 승인합니다. 같은 서명으로 업데이트하면 기존 연결을 유지합니다. 상단 기기 이름에서 수동 확인도 가능합니다.
