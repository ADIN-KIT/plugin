# 애딘 키트 플러그인

NHN AD 구성원이 Claude 스킬을 함께 쓰고 개선하는 애딘 키트의 Claude 플러그인 마켓플레이스입니다. 스킬 기준과 노하우는 애딘 키트 서버에 있습니다. 누구나 설치할 수 있지만, 회사 메일로 로그인하기 전에는 플러그인의 어떤 기능도 동작하지 않습니다.

이 저장소는 배포용이며 내용은 자동으로 복사됩니다. 여기에 직접 수정하거나 이슈를 남기지 않습니다.

## 설치 방법

테스트용 플러그인 "adin-kit-test"를 설치했다면 먼저 끕니다. 둘 다 켜 두면 같은 요청에 어느 플러그인의 스킬이 실행될지 알 수 없고, 테스트용은 테스트 서버에 연결되어 저장한 내용이 운영에 남지 않습니다.

### Claude Code

```sh
claude plugin disable adin-kit-test@adin-test   # 테스트용을 설치한 경우
claude plugin marketplace add ADIN-KIT/plugin
claude plugin install adin-kit@adin
```

### Claude 데스크톱 앱의 Cowork

1. Customize > Plugins에서 "adin-kit-test"를 끕니다(설치한 경우).
1. Customize > Plugins > Discover에서 Add > Add marketplace를 누르고 `ADIN-KIT/plugin`를 입력합니다.
2. 마켓플레이스 목록의 "adin-kit"을 설치합니다.
3. 설치한 플러그인을 열어 "설정" 탭에서 두레이 개인 토큰을 입력합니다(선택). 토큰은 두레이 웹의 설정 > 보안 > 개인 액세스 토큰(API) > 토큰 발급에서 만듭니다. 서버 주소는 비워 둡니다. 저장한 값은 새 대화부터 적용됩니다.

## 업데이트

새 버전은 `plugin/.claude-plugin/plugin.json`의 `version`이 바뀔 때 전달됩니다. Claude Code는 `claude plugin marketplace update adin`, Cowork는 마켓플레이스의 "Check for updates"로 받습니다.

## 로그인

Claude에 업무를 요청하면 로그인 링크와 코드가 표시됩니다. 링크를 열어 코드가 같은지 확인하고 회사 메일로 인증합니다. 로그인을 마치기 전에는 스킬, 노하우, 두레이 조회를 쓸 수 없습니다.
