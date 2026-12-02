# 안녕하세요, 전건우입니다 👋

### 지표가 무엇을 세는지부터 정의하고 검증하는 데이터 엔지니어, 평가 방식부터 의심하는 ML 엔지니어

홍익대학교 컴퓨터공학과 3학년 · **Data Engineer / Machine Learning Engineer** 지향 · 2027.01부터 풀타임 근무 가능

> I define metrics before computing them and test that every pipeline still produces the same numbers —
> and I distrust offline scores until the evaluation matches how the model will actually be used.

📫 j2tori@gmail.com

---

## 대표 프로젝트

<table>
<tr>
<td width="33%" valign="top">

### [같은 비, 다른 피해](https://github.com/j2tori-design/bigcontest-2026-rain-damage)
제14회 빅콘테스트 · 개인 · 2026.10

**문제** 같은 호우에 상권마다 매출이 얼마나 '사라지는지' 측정<br/>
**한 일** 카드 매출 285만 행·유동인구·기상·지하철을 지역×업종×일 패널로 결합, 정제 함정 5가지(2배 중복 12.1만 행, 마스킹 = 결측 등)를 규칙으로 고정, 호우 기준 30·40·50mm로 재계산<br/>
**결과** 춘천 3일 순손실 **−14.6%** (강남 −6.7%, p = 0.022), 학습에 안 쓴 호우에서 지급액-실손 상관 **0.74**<br/>
`pandas` `statsmodels` `15개 스크립트 파이프라인`

</td>
<td width="33%" valign="top">

### [사출성형 불량 위험 순위](https://github.com/j2tori-design/kamp-injection-defect-prediction)
제6회 KAMP 제조AI 경진대회 · 개인 · 2026.09–10

**문제** 불량률 1.8%에서 한정된 검사량을 어느 제품에 먼저 쓸지<br/>
**한 일** 데이터에 없는 2-캐비티 사출 구조를 복원해 사출 그룹 CV로 누수 차단, 위험 점수를 검사 용량별 운영안으로<br/>
**결과** 행 단위 검증의 과대평가 **52%** 차단 (PR-AUC 0.184 → 0.121), 상위 20% 검사로 CN7 불량 **12/13건** 포착<br/>
`Extra Trees` `CatBoost` `SHAP`

</td>
<td width="33%" valign="top">

### [평가 설계가 보고 성능에 미치는 영향](https://github.com/j2tori-design/shelter-euthanasia-evaluation)
한국정보기술학회 추계 학술대회 **채택 · 대학생부문 금상** · 단독 저자

**문제** 보고된 성능이 실제 미래 입소에서도 유지되는가<br/>
**한 일** 이전 공개판과 대조해 결과 확정 후 채워지는 기록(누수) 발견, 라벨 확정 시점 기준 분할, 성능 차이를 누수·판정 방식·평가 기간으로 분해<br/>
**결과** 무작위 평가 AP 0.221 vs 2024년 0.108 — **약 2배** 차이의 원인은 평가 기간<br/>
`XGBoost` `시간 기준 검증` `군집 부트스트랩`

</td>
</tr>
<tr>
<td width="33%" valign="top">

### [하수 감시 감염병 조기경보](https://github.com/j2tori-design/kowas-wastewater-early-warning)
2026 DATA·AI 분석 경진대회 (KISTI) · 개인 · 2026.11

**문제** 시·도 하수 농도로 2주 뒤 농도와 급증 경보 예측<br/>
**한 일** NumPy로 전국 공통 유행파 + 지역 편차 분해 모델 구현, 평가 창 안에서만 롤링 검증, 성분 제거 실험<br/>
**결과** 정량점수 0.2212 → **0.3005**, 10개 평가 창 **모두** 기준 모델보다 높음, 재실행 시 예측이 바이트 단위로 같음<br/>
`NumPy` `시계열 분해` `롤링 백테스트`

</td>
<td width="33%" valign="top">

### [태양광 하루 전 예측](https://github.com/j2tori-design/oibc-2026-solar-forecast)
2026 POSTECH OIBC Challenge · 개인 · 2026.10–11

**문제** 발전소 253곳을 두 집합으로 나눠 가격 가중 오차가 작게 하루 전 예측<br/>
**한 일** NOAA 예보 5년치 병렬 수집(재시도·건너뛰기·원자적 교체), 파일별 공개 시각을 저장해 예측 시점 이후 자료 자동 제외<br/>
**결과** 검증 페널티 **−17.4%** (2,081M → 1,719.1M), 채택하지 않은 시도 12가지를 수치로 기록<br/>
`LightGBM` `시점 검증` `수집 배치`

</td>
<td width="33%" valign="top">

### [school-access-api](https://github.com/j2tori-design/school-access-api)
데이터시각화 팀 프로젝트 확장 · 개인 · 2026.11

**문제** 분석 노트북의 지표를 다른 서비스도 같은 숫자로 쓰게 만들기<br/>
**한 일** 지표 정의를 도메인 규칙으로 옮겨 노트북 수치를 통합 테스트 기대값으로 고정, 집계식 null 비교 버그 수정, push마다 배포 후 실제 응답 확인<br/>
**결과** 후보 수가 **1,341 → 253** 으로 바로잡힘, 82.0%·37.4%·57% 재현, 테스트 24개<br/>
`Kotlin` `MongoDB 집계` `GitHub Actions` `kind`

</td>
</tr>
</table>

## 그 밖의 프로젝트

| 프로젝트 | 구분 | 내용 |
|---|---|---|
| [보호소 운영 우선순위 2단계 예측](https://github.com/j2tori-design/animal-shelter-matrix) | 교내 AI 학회 MATRIX 컨퍼런스 · **팀 조장 · 최우수상** (10팀 중) · 2026.07–08 | 다중분류를 입양 여부 + 비입양군 안락사 위험의 2단계로 재정의, 안락사 모델 Recall 0.817 · PR-AUC 0.777 |
| [mini-runner](https://github.com/j2tori-design/mini-runner) | 개인 · 2026.11 | Python 코드를 격리 컨테이너에서 실행하고 결과를 7가지 상태로 분류하는 실행기, 중복 요청 멱등 처리 |
| [학회 스터디 프로젝트](https://github.com/j2tori-design/ML-Project) | MATRIX 25-2 컨퍼런스 · 팀 조장 | 생활 습관 행복도 분류 (ROC-AUC 0.91) · 학생 우울증 예측 (임계값 조정) |
| [Algorithm](https://github.com/j2tori-design/Algorithm) | 코딩테스트 준비 | 탐색·DP·그리디·최단경로 등 Python 풀이 |
| [DA-study](https://github.com/j2tori-design/DA-study) | 학습 기록 | pandas 기반 데이터 분석 정리 |

---

## 일하는 방식

```mermaid
flowchart LR
    A["지표·분석 단위<br/>먼저 정의"] --> B["누수·평가 단위<br/>먼저 점검"]
    B --> C["선정 기준을<br/>결과 보기 전에 고정"]
    C --> D["단순 기준선과<br/>같은 조건에서 비교"]
    D --> E["같은 숫자가 다시 나오는지<br/>테스트·재실행으로 확인"]
    E --> F["한계를 숫자로<br/>함께 보고"]
```

- **숫자를 먼저 정의합니다.** "호우일", "순손실", "우선 점검 후보"처럼 결과를 좌우하는 정의를 기준값을 바꿔 다시 계산해 보고, 지표 로직은 테스트 기대값으로 고정합니다.
- **평가를 먼저 의심합니다.** 같은 모델도 평가 단위(행 vs 그룹), 평가 기간(무작위 vs 미래), 판정 방식(최대 확률 vs 위험 순위)에 따라 성능이 크게 달라지는 것을 매 프로젝트에서 수치로 확인했습니다.
- **생성형 AI는 검증하면서 씁니다.** LLM 코딩 에이전트(Claude Code)가 낸 수치·해석은 코드 실행과 원본 대조로 교차검증하고, 활용 범위는 문서로 남깁니다 ([예: 빅콘테스트 LLM 활용 설명자료](https://github.com/j2tori-design/bigcontest-2026-rain-damage/tree/main/presentation)).
- **대회 데이터는 공개하지 않습니다.** 재배포가 금지된 원본·가공 데이터는 저장소에 넣지 않고, 코드와 집계 결과만 공개합니다.

---

## 기술 스택

**Language** &nbsp;
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Data / ML** &nbsp;
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-4051B5?style=flat-square)
![LightGBM](https://img.shields.io/badge/LightGBM-02569B?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat-square)
![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black)
![SHAP](https://img.shields.io/badge/SHAP-FF0D57?style=flat-square)

**Data Store / Infra** &nbsp;
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes_(kind)-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

**Tools** &nbsp;
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white)

---

## 학력 · 자격 · 활동

| | |
|---|---|
| 🎓 **홍익대학교 컴퓨터공학과** (2024.03 – 재학) | 이수: 자료구조 및 알고리즘, 객체지향 프로그래밍, 컴퓨터구조, 컴퓨터네트워크, 확률 및 통계 · 수강 중: 기계학습, 데이터베이스시스템, 운영체제, 데이터시각화, 통계학 |
| 🏆 **수상** | 한국정보기술학회 추계 학술대회 대학생부문 금상 (단독 논문) · MATRIX 컨퍼런스 최우수상 (팀 조장) |
| 📜 **자격** | ADsP (데이터분석 준전문가) · SQLD (SQL 개발자) — 한국데이터산업진흥원, 2026.09 |
| 🧠 **MATRIX** 홍익대 인공지능 학회 (2025.09 – 2026.08) | DA/ML 스터디, 컨퍼런스 팀 조장 2회, 26-2 최우수상 |
| 📊 **BDAI** 인공지능 학회 (2026.03 – 현재) | Python·SQL 기본·심화 과정 |

---

📂 프로젝트 저장소를 한 페이지로 모아 본 목차는 [contest-portfolio](https://github.com/j2tori-design/contest-portfolio)에 있습니다.
