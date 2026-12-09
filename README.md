<!-- repository-guide:start -->
**omp-remorse / omp-ulw**

[English](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.en.md) · [日本語](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ja.md) · [한국어](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ko.md) · [简体中文](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.zh-CN.md)

omp-remorse contains the omp-ulw extension: model-specific prompts and session-scoped ULW workflows for planning, execution, research and review in OMP.

**日本語:** omp-remorse には omp-ulw 拡張が収録されています。OMP のモデル別プロンプトと、計画・実行・調査・レビューに使うセッション単位の ULW ワークフローを提供します。

**한국어:** omp-remorse에는 omp-ulw 확장이 들어 있습니다. OMP의 모델별 프롬프트와 계획·실행·리서치·검토를 위한 세션 단위 ULW 작업 흐름을 제공합니다.

**简体中文:** omp-remorse 收录 omp-ulw 扩展，为 OMP 提供模型专用提示及按会话启用的规划、执行、研究和审查工作流。

This is [remorser58/omp-remorse](https://github.com/remorser58/omp-remorse), a public fork of [dbc-hbin/omp-superkit](https://github.com/dbc-hbin/omp-superkit). Upstream credits, release links and licensing remain in the original documentation below.
<!-- repository-guide:end -->

# omp-ulw

OMP용 모델 프롬프트와 Native ULW 워크플로 확장입니다. 모델별 프롬프트, 세션 단위 ULW 활성화, 계획·실행·리서치 및 작업 검증 스킬을 제공합니다.

## 사용

OMP가 설치된 환경에서 실행합니다.

```bash
git clone https://github.com/dbc-hbin/omp-ulw.git
omp -e ./omp-ulw/index.ts
```

- `/ulw <작업>`: ULW 활성화. 이후 같은 세션에서도 유지됩니다.
- `/ulw-plan`, `/ulw-execute`, `/ulw-loop`, `/ulw-research`, `/mass-ulw`: 계획, 실행, 목표 루프, 리서치, 의존 작업 실행.
- `/wish <작업>`: omo-wish 포팅. ULW를 켜고 목적 경계(companion 포함) 안에서 계획→worktree DAG 실행→QA→PR→최종 리뷰→merge까지 한 번의 승인으로 진행합니다.
- `/debugging`, `/review-work`, `/visual-qa`, `/frontend` 등: 필요한 전문 스킬 호출.

일반 `/ulw`는 전문 워크플로를 자동으로 켜지 않습니다. 참조 문서는 필요한 시점에만 읽으며, 기존 프로젝트 지침과 권한 규칙을 보존합니다.

## 모델별 프롬프트 위치

- [`upstream/presets.js`](upstream/presets.js): 모델별 프롬프트 본문·공통 빌더와 모델 ID/별칭 선택 규칙입니다. 29개 프리셋을 포함합니다.
- [`presets.ts`](presets.ts): 선택된 프롬프트의 도구 호출·비동기 실행 규칙을 OMP에 맞게 보정합니다.
- [`index.ts`](index.ts): 세션 시작과 모델 변경 시 해당 프롬프트를 적용합니다.
- [`upstream/source.js`](upstream/source.js): 추출한 원본 빌더 소스입니다. 런타임은 `upstream/presets.js`를 사용합니다.

`prompts/`의 Markdown 파일은 모델별 프롬프트가 아니라 ULW 워크플로 호출 템플릿입니다. 템플릿의 스킬 경로는 템플릿 파일 기준 상대경로이며, 확장은 실제 설치 위치에서 스킬 경로를 계산하므로 저장소를 다른 위치에 두어도 동작합니다.

## 테스트

```bash
cd omp-ulw
bun test
```

OMO 프롬프트와 워크플로를 OMP에 맞게 이식했습니다. 원본 출처와 개별 리소스의 라이선스는 `upstream/` 및 각 스킬의 출처·라이선스 파일을 참고하세요.
