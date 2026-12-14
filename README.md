
# Fresh Fit
### 데이터 기반 맞춤형 식재료 관리 및 구매 가이드 서비스

- 프로젝트 기간 : 2026.09 ~ 2026.12
- 프로젝트 유형 : 통계데이터 캡스톤디자인
- 참여 형태 : 팀 프로젝트 (4인)
- 사용 도구 : Python, Jupyter Notebook, Figma, HTML, CSS, JavaScript

---

## 01. Project Overview

1인 가구의 불균형한 식생활과 식재료 관리의 어려움,
음식물 폐기 문제에 주목하여 진행한 프로젝트입니다.

공공데이터를 활용하여 식생활 유형별 특성을 분석하고,
분석 결과를 기반으로 개인 맞춤형 식재료 관리 및
구매 가이드 서비스를 기획하고 구현하였습니다.

## 02. Methodology

- 데이터 전처리 및 분석 변수 재구성
- Gower Distance 기반 비유사도 산출
- PAM 군집분석을 활용한 식생활 유형 분류
- 유형별 영양 섭취 및 식재료 폐기 특성 분석
- 분석 결과 기반 맞춤형 서비스 설계

## 03. Key Findings

- 식생활 특성에 따른 사용자 유형 분류
- 유형별 영양 섭취 불균형 및 부족 특성 파악
- 식품 소비 행동과 식재료 폐기 특성 파악
- 사용자 유형별 차별화된 식재료 관리 전략 도출

## 04. Strategy & Service

데이터 분석 결과를 실제 사용자 서비스로 연결하여
Fresh Fit 웹 프로토타입을 구현하였습니다.

| 주요 기능 | 설명 |
|---|---|
| 홈 대시보드 | 보유 식재료 및 소비기한 현황 확인 |
| 나의 냉장고 | 식재료 등록 및 소비기한 관리 |
| 식생활 분석 | 설문 기반 개인 식생활 유형 진단 |
| 맞춤형 장보기 | 식생활 유형별 식재료 구매 추천 |
| 레시피 추천 | 보유 식재료 기반 레시피 추천 |

## 05. Project Files

| File | Description |
|---|---|
| [project03_analysis.ipynb](./project03_analysis.ipynb) | Python 데이터 분석 코드 |
| [project03_analysis_results.pdf](./project03_analysis_results.pdf) | 세부 통계 분석 결과 |
| [project03_app.html](./project03_app.html) | 웹 서비스 구현 소스코드 |
| [project03_presentation.pdf](./project03_presentation.pdf) | 최종 발표자료 |
| [project03_report.pdf](./project03_report.pdf) | 프로젝트 최종 보고서 |
| [requirements.txt](./requirements.txt) | Python 분석 환경 및 라이브러리 |
| .gitignore | 비공개 파일 관리 설정 |

## 06. Data Sources

### 식품소비행태조사 (2025)
- 제공기관 : 한국농촌경제연구원 (KREI)
- 활용 내용 : 식생활 습관, 식품 소비 및 폐기 특성
- 출처 : https://www.krei.re.kr/

### 국민건강영양조사 (2024)
- 제공기관 : 질병관리청 (KDCA)
- 활용 내용 : 식생활 특성 및 영양소 섭취 자료
- 출처 : https://knhanes.kdca.go.kr/

원시 데이터는 본 저장소에 포함하지 않았으며,
각 제공기관의 데이터 이용 및 제공 기준을 따릅니다.

## 07. Project Limitations

- 서로 다른 조사 데이터를 활용하여 개인 단위의
  직접적인 데이터 결합에 한계가 있음
- 공통 식생활 변수를 기준으로 유형 간 특성을 연결함
- 설문 기반 유형 분류의 개인별 세분화에 한계가 있음
- 실제 서비스 이용자의 장기적인 행동 변화 및
  식재료 폐기 감소 효과에 대한 추가 검증이 필요함

---

## Contributor

**DOH, HYOLEE**

- 데이터 분석 및 결과 해석 참여
- 서비스 기획 및 UX/UI 디자인
- 웹 프로토타입 구현 참여
- 프로젝트 결과 정리 및 최종 보고서 작성
