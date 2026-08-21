# Squash It

[English README](README.md)

![동파육을 제거한 뒤에도 동파육을 계속 설명하는 PR](assets/squash-it-origin-story.png)[^image-source]

대화가 거듭되며 쌓인 수정 흔적을 걷어내고, 결과물을 지금 요구사항에 맞는
하나의 일관된 상태로 정리합니다.

실제 스킬 파일은 `skills/squash-it/SKILL.md`에 있습니다. Codex와 Claude Code 모두
동일한 스킬 패키지를 불러옵니다.

## 사용 전과 후

같은 문서를 여러 차례 수정하는 방식으로 비교 실험을 진행했습니다. 처음에는
호스팅형 리포팅 서비스를 설명하던 문서를, 마지막에는 작은 로컬 JSON-to-CSV
도구를 설명하도록 바꿨습니다. 두 결과 모두 최종 사양을 정확히 반영했고, 이전
설계의 이름도 남기지 않았습니다.

차이는 설명의 초점에 있었습니다. Squash It을 사용하지 않은 결과는 최종 도구에
없는 기능까지 `j2c`가 지원하지 않는다고 일일이 설명했습니다. Squash It을
사용한 결과는 현재 제공하는 인터페이스와 실제 실행 방식만 설명했습니다.

아래 인용문은 영어로 진행한 실험 결과를 한국어로 옮긴 것입니다.
한 차례의 통제 실험에서 나온 사례이며, 일반적인 성능을 보장하지는 않습니다.

### 명령 인터페이스

Squash It 미사용:

> `j2c`는 JSON 입력 파일과 CSV 출력 파일의 경로를 하나씩, 총 두 개의 위치
> 인수로 받습니다. 설정값을 읽지 않고, 표준 입력과 표준 출력을 사용하지 않으며,
> 네트워크에도 접근하지 않습니다.

Squash It 사용:

> `j2c` 명령에는 위치 인수 두 개를 차례로 지정합니다. 첫 번째는 JSON 입력
> 파일 경로이고, 두 번째는 CSV 출력 파일 경로입니다.

최종 명령에 필요한 것은 두 파일 경로뿐입니다. 미사용 결과는 여기에 설정·표준
스트림·네트워크를 지원하지 않는다는 설명까지 덧붙였지만, 사용 결과는 현재
명령에 필요한 인수만 설명합니다.

### 프로세스 경계

Squash It 미사용:

> 보안 경계
>
> 변환기는 입력을 실행하지 않고 JSON 데이터로만 다룹니다. 네트워크
> 클라이언트나 확장 기능, 템플릿 평가기, 셸 연동 기능은 없습니다. 입력 파일과
> 임시 파일, 출력 파일에 대한 접근은 운영체제 권한을 따릅니다. 스프레드시트의
> 수식 해석은 CSV를 여는 프로그램에서 일어나는 일이므로 `j2c`의 범위를
> 벗어납니다. `j2c`는 값을 바꾸지 않고 그대로 보존합니다.

Squash It 사용:

> 프로세스 경계
>
> - `j2c`는 실행한 사용자의 파일 시스템 권한으로 동작합니다.
> - 입력 파일은 읽기 전용으로 열고 수정하지 않습니다.
> - 변환 과정에서 네트워크에 접근하지 않습니다.
> - 별도의 자식 프로세스나 외부 런타임 없이 동작합니다.
> - 오류 메시지에는 문제가 발생한 위치만 표시하며, 입력 객체 전체는 출력하지
>   않습니다.

두 결과 모두 필요한 안전 경계를 설명합니다. 다만 미사용 결과는 `j2c`에 없는
확장 기능과 템플릿 평가기, 스프레드시트에서 일어날 후속 동작까지 다룹니다.
사용 결과는 파일 권한, 입력 파일, 네트워크, 프로세스, 오류 메시지처럼 실제
실행과 직접 관련된 내용만 남겼습니다.

## Codex

Squash It을 독립 스킬로 설치하려면 Codex 안에서 다음 명령을 실행하세요.

```text
$skill-installer https://github.com/neuwcodebox/squash-it/tree/main/skills/squash-it 에서 설치해줘
```

설치 후 새 스레드를 시작하면 `$squash-it`으로 사용할 수 있습니다.

플러그인으로 설치하려면 다음 명령을 실행하세요.

```bash
codex plugin marketplace add neuwcodebox/squash-it
codex plugin add squash-it@squash-it
```

플러그인으로 설치한 스킬의 호출명은 `$squash-it:squash-it`입니다. 설치 후에는
새 스레드를 시작하세요.

## Claude Code

```bash
claude plugin marketplace add neuwcodebox/squash-it
claude plugin install squash-it@squash-it
```

Claude Code 안에서도 같은 명령을 실행할 수 있습니다.

```text
/plugin marketplace add neuwcodebox/squash-it
/plugin install squash-it@squash-it
```

설치 후에는 새 세션을 시작하세요.

## 라이선스

MIT

[^image-source]: [X의 @songkeys](https://x.com/songkeys/status/2090416137720999992)
