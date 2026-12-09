# omp-remorse / omp-ulw — 개요와 시작 안내

[English](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.en.md) · [日本語](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ja.md) · [한국어](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ko.md) · [简体中文](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.zh-CN.md)

omp-remorse에는 omp-ulw 확장이 들어 있습니다. OMP의 모델별 프롬프트와 계획·실행·리서치·검토를 위한 세션 단위 ULW 작업 흐름을 제공합니다.

이 포크의 핵심을 정리한 안내이며 기존 README 전체 번역은 아닙니다.

이 저장소의 원본 프로젝트: [dbc-hbin/omp-superkit](https://github.com/dbc-hbin/omp-superkit).

## 주요 기능

- 세션에서 ULW를 켜고 필요할 때 전문 작업 흐름 명령을 선택합니다.
- 모델별 프리셋과 Markdown 작업 흐름 템플릿을 나누어 관리합니다.
- OMO 작업 흐름을 OMP에 적용하면서 프로젝트 지침과 기존 권한 경계를 유지합니다.

## 시작 방법

먼저 OMP를 설치하고 이 저장소를 복제한 다음 확장 플래그로 index.ts를 불러옵니다. 복제한 저장소 디렉터리에서 아래 명령을 사용하세요. 사용 가능한 슬래시 명령은 기본 README에 나옵니다.

```sh
omp -e ./index.ts
```

## 요구사항과 지원 범위

기존 OMP 환경에 추가하는 확장이며 독립적인 모델 서비스가 아닙니다. 호환성은 호스트의 확장 API에 따라 달라집니다. 출처와 개별 리소스 라이선스는 upstream/ 및 각 스킬 디렉터리를 확인하세요.

## 자주 묻는 질문

### /ulw가 모든 전문 작업 흐름을 자동으로 실행하나요?

아니요. 기본 README는 일반 /ulw가 전문 작업 흐름을 자동으로 켜지 않는다고 명시합니다. 목적에 맞는 명령을 선택하세요.

### 모델별 프롬프트는 어디에 있나요?

실행 시 쓰는 프리셋은 upstream/presets.js, OMP 보정은 presets.ts에 있습니다. prompts/는 작업 흐름 호출 템플릿입니다.

## 원문과 참고 문서

- [README.md](https://github.com/remorser58/omp-remorse/blob/main/README.md)
- [index.ts](https://github.com/remorser58/omp-remorse/blob/main/index.ts)
- [presets.ts](https://github.com/remorser58/omp-remorse/blob/main/presets.ts)
- [upstream/presets.js](https://github.com/remorser58/omp-remorse/blob/main/upstream/presets.js)
- [upstream](https://github.com/remorser58/omp-remorse/tree/main/upstream)

참고한 소스 기준: [45cd8398d5ac](https://github.com/remorser58/omp-remorse/commit/45cd8398d5acfd644f6e2920671b157c39627296).
