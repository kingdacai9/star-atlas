<!-- Copyright (c) 2026 金大材的开源人生 · Designed by Nico | Code: MIT (LICENSE-CODE) | Content & Methodology: LICENSE-CONTENT -->

[中文](./README.md) | [English](./README_EN.md) | 한국어

<p align="center">
  <img src="./assets/readme-banner.png" alt="星图纪 · Star Atlas 1.0" width="100%">
</p>

<div align="center">

# ✨ 성도기 · Star Atlas .Skill

**Star Atlas 1.0**

![License](https://img.shields.io/badge/License-Mixed-6CC644?style=flat-square)
![Claude Code](https://img.shields.io/badge/Claude%20%2F%20Gemini-Skill-8A2BE2?style=flat-square)
![Scope](https://img.shields.io/badge/Scope-네이탈%20%2B%20시너스트리-1E90FF?style=flat-square)
![Output](https://img.shields.io/badge/Output-듀얼테마%20HTML-2563EB?style=flat-square)
![Language](https://img.shields.io/badge/Language-CN%20%2F%20EN%20%2F%20KR-555555?style=flat-square)
[![Website](https://img.shields.io/badge/Website-kingdacai.com-0EA5E9?style=flat-square)](https://kingdacai.com)

**천시를 읽고, 나답게 살아가다**

하늘의 흐름을 살펴 순리를 따르고, 내 마음을 들여다보아 방향을 세우다.

</div>

---

**《성도기(Star Atlas)》는 점성술의 언어로 나와 관계를 다시 그려보는 심층 대화형 AI 스킬입니다.**

현대 심리 점성술, 고전 품위(Dignity), 진화 점성술의 세 가지 시선을 결합해 "나는 누구인가", "상대와 어떻게 함께 걸어갈 것인가", "앞으로 몇 년간 나아갈 때인가 지킬 때인가"라는 근본적인 질문을 정교하고 솔직하며 아름다운 탐색 체계로 풀어냅니다.

대화가 끝나면 **오프라인에서도 바로 열어볼 수 있는 다크/라이트 듀얼 테마 HTML 소장용 리포트**를 직접 받아보실 수 있습니다.

## 주요 특징

* **선입견 없는 블라인드 커리어 & 네이탈 리딩**: 10행성의 음양 대비와 핵심 재능을 분석해, 현재 직업을 묻지 않고도 본래의 커리어 원형을 추론합니다.
* **맞춤형 4~6가지 인생 과제(Life Lessons)**: 고정된 질문지 없이 실제 경험과 대화를 통해 점수를 함께 조율하고, 전용 레이더 차트를 생성합니다.
* **모든 관계를 아우르는 6장 시너스트리(궁합) 프레임**: 연인, 사업 파트너, 핵심 팀원, 절친 등 관계 맥락에 맞춰 비대칭 체감과 4차원 의사결정 궁합을 풀어냅니다.
* **출생 시각을 몰라도 안전한 리딩 모드**: 정오(12:00) 기본 차트 여부를 자동 감지하고, 달의 별자리 이동(Sign-Ingress)을 체크해 불확실한 하우스 배치를 억지로 지어내지 않습니다.
* **현재 날짜 기준의 다년간 트랜짓 로드맵**: 실제 천문력과 역행 주기를 바탕으로 향후 3~5년의 축적기, 상승기, 시험대 구간을 짚어줍니다.
* **오프라인 듀얼 테마 HTML 리포트**: *미드나잇 스타(다크)*와 *모닝 매거진(라이트)* 테마를 원클릭으로 전환할 수 있으며, 정밀 디노이즈 차트 휠, 레이더 게이지, 맞춤 팬톤 컬러 팔레트가 내장되어 있습니다.

<p align="center">
  <img src="./assets/readme-preview.png" alt="듀얼 테마 HTML 리포트 미리보기" width="100%">
</p>

## 시작하기 전: 파일 2개만 준비하세요

1. `SKILL.md`
2. 용도에 맞는 HTML 마스터 템플릿: 개인 네이탈은 `templates/natal-report-template.html`, 2인 시너스트리는 `templates/synastry-report-template.html`

또는 전체 `star-atlas-1.0.zip` 파일을 내려받아 압축을 푼 뒤 위 두 파일을 꺼내시면 됩니다.

함께 사용 중인 점성술 앱에서 뽑은 **행성 별자리와 정확한 도수가 적힌 차트 스크린샷**을 준비해 주세요. 정확한 출생 시각을 모를 경우, 프롬프트에 "생년월일만 알고 있음"이라고 적어주시면 됩니다.

<p align="center">
  <img src="./assets/readme-workflow.png" alt="3단계 탐색 흐름" width="100%">
</p>

## 탐색 입구 선택하기

| A. 개인 네이탈 차트 탐색 | B. 2인 시너스트리(합반) 평가 |
| --- | --- |
| 나의 에너지 구조, 인생 과제, 커리어 원형, 향후 대운 주기 파악 | 연인, 동업자, 팀원, 친구와의 공명, 마찰 내성, 타이밍 점검 |
| 30초 핵심 요약 후 7개 모듈 중 원하는 순서로 한 번에 하나씩 심층 대화 | 한쪽이 생년월일만 알아도 안전 모드로 6장 프레임 정밀 분석 |

### A. 개인 네이탈 차트 탐색

새 AI 대화를 열고 `SKILL.md`, `natal-report-template.html`, 본인의 차트 스크린샷을 업로드한 뒤 아래 프롬프트를 보내세요:

```text
업로드한 《성도기(Star Atlas)》 Skill 규칙에 따라 제 개인 네이탈 차트 상담을 시작해 주세요. (출생 시각: 분 단위까지 정확함 / 생년월일만 알고 있음)
처음부터 긴 리포트나 HTML을 바로 만들지 말고, 먼저 30초 핵심 총평과 7개 모듈 목록을 보여준 뒤 제가 원하는 모듈부터 차례로 이야기할 수 있게 해주세요.
모든 대화가 끝나고 제가 최종 내용을 확인하면, 업로드한 HTML 마스터 템플릿의 스타일과 차트 스크립트를 그대로 유지한 채 다운로드 가능한 듀얼 테마 한국어 HTML 리포트로 만들어 주세요.
```

### B. 2인 시너스트리(합반) 평가

새 AI 대화를 열고 `SKILL.md`, `synastry-report-template.html`, 두 사람의 차트 스크린샷을 업로드한 뒤 아래 프롬프트를 보내세요:

```text
업로드한 《성도기(Star Atlas)》 Skill 규칙에 따라 두 사람의 시너스트리(합반) 상담을 진행해 주세요.
저희 관계는 [연인 / 썸 / 사업 파트너 / 핵심 팀 / 절친]이며, 출생 시각 정보는 [둘 다 정확함 / 한쪽은 생년월일만 알고 있음]입니다.
먼저 6장 공통 프레임워크를 따라 텍스트로 내용을 맞추고, 제가 세부 내용을 확정한 뒤 업로드한 HTML 템플릿 스타일과 스크립트를 유지한 채 다운로드 가능한 듀얼 테마 한국어 HTML 리포트로 제작해 주세요.
```

<details>
<summary><strong>자주 묻는 질문 FAQ (클릭하여 펼치기: 출생 시각 미상 / HTML 열기 / 지원 AI 도구)</strong></summary>

<br>

* **태어난 시간을 정확히 모르고 생년월일만 알아도 쓸 수 있나요?**  
  네, 가능합니다. "생년월일만 알고 있음"이라고 알려주시면 자동으로 안전 모드(Safe Mode)로 전환되어, 달의 별자리 이동 여부를 확인한 뒤 100% 확실한 별자리와 각도만으로 정확하게 리딩합니다.
* **왜 점성술 앱의 차트 스크린샷을 함께 올리라고 하나요?**  
  AI가 생년월일만으로 천문력을 직접 계산할 때 발생할 수 있는 미세한 도수 오차를 방지하고, 가장 정확한 리딩을 제공하기 위함입니다.
* **어떤 AI 플랫폼에서 사용할 수 있나요?**  
  첨부 파일을 읽고 다운로드 가능한 HTML 파일을 생성해 주는 AI 도구(Gemini, Claude 등)라면 모두 사용할 수 있습니다.
* **생성된 HTML 리포트는 어떻게 여나요?**  
  다운로드한 `.html` 파일을 PC나 모바일 브라우저에서 더블클릭(또는 열기)하면 인터넷 연결 없이도 바로 감상할 수 있으며, 상단 버튼으로 다크/라이트 테마 전환이 가능합니다.

</details>

## 개인정보 및 유의사항

* 생성된 HTML 리포트에는 출생 정보와 개인적인 경험이 포함될 수 있으므로 **공개적인 곳에 전체 HTML을 업로드하지 마세요**.
* 《성도기》는 자기 성찰과 관계 이해, 흐름 파악을 돕기 위한 도구이며, 결정론적 예언이 아니고 의학적·심리학적·법률적 진단을 대체하지 않습니다.

## 프로젝트 파일 구성

```text
star-atlas/
├── README.md
├── README_EN.md
├── README_KR.md
├── SKILL.md
├── LICENSE
├── LICENSE-CODE
├── LICENSE-CONTENT
├── assets/
│   ├── readme-banner.png
│   ├── readme-preview.png
│   └── readme-workflow.png
├── templates/
│   ├── natal-report-template.html
│   └── synastry-report-template.html
└── references/
    └── synastry-and-guardrails.md
```

## 라이선스 안내

《성도기》는 개인 사용자의 비상업적 이용에 한해 무료로 개방됩니다.

* 프로그램 코드는 [MIT License](./LICENSE-CODE)가 적용됩니다.
* 점성술 상담 방법론, 모듈 설계, 프레임워크 및 안내 문구에는 [콘텐츠 및 방법론 사용 허가](./LICENSE-CONTENT)가 적용됩니다.
* 개인적인 학습과 자가 활용은 자유로우나, 무단 공개 개작, 리브랜딩 배포, 유료 상담 납품 및 상업적 유입 수단으로의 활용은 금지됩니다.

자세한 내용은 [LICENSE](./LICENSE)를 참고해 주세요.

## 金大材의 오픈소스 인생(开源人生) 소개

안녕하세요, 「开源人生(Open Source Life)」 커뮤니티 창립자 김대재(金大材)입니다.

사람이 겪는 대부분의 내적 소모는 자신의 내면 구조를 정확히 보지 못한 채 비슷한 패턴을 반복하는 데서 비롯됩니다. 저는 자기 탐색의 과정을 명확하고 검증 가능한 도구와 체계로 정립하고자 「开源人生」을 시작했습니다.

《인생모제(人生母题)》는 실제 경험 속 선택과 관계에서 반복되는 단서를 찾아내고, 《성도기(星图纪)》는 점성술이라는 좌표계를 빌려 기질과 관계의 역학, 시간의 주기를 비춥니다. 사용 과정에서 새로운 고민이 생기거나, 같은 시선으로 꾸준히 자신을 다듬어 가는 커뮤니티와 함께하고 싶다면 「开源人生」으로 놀러 오세요.

> 공식 성명: 「金大材的开源人生」은 전 플랫폼 유일한 공식 계정입니다.  
> 공식 웹사이트: [kingdacai.com](https://kingdacai.com) ｜ 샤오홍슈(小红书): 金大材的开源人生  
> 观天时以顺势，察己心以定局。 © 2026 金大材的开源人生 · Designed by Nico
