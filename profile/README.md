<div align="center">

<img src="https://raw.githubusercontent.com/WhiteEye-DL/.github/main/profile/assets/banner.png" width="100%" alt="WhiteEye-DL"/>

<br/>

![iM Digital Banker Academy](https://img.shields.io/badge/iM%20Digital%20Banker%20Academy-%EB%94%A5%EB%9F%AC%EB%8B%9D%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-0A0A0A?style=flat-square) ![상태](https://img.shields.io/badge/%EC%83%81%ED%83%9C-%EA%B8%B0%ED%9A%8D%20%EC%A4%91-FF5A4E?style=flat-square) ![기간](https://img.shields.io/badge/%EA%B8%B0%EA%B0%84-2026.12.08%20~%2012.18-0A0A0A?style=flat-square)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?style=flat-square&logo=pyg&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Cytoscape.js](https://img.shields.io/badge/Cytoscape.js-F7DF1E?style=flat-square)

[![프로젝트 안내](https://img.shields.io/badge/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%95%88%EB%82%B4-%ED%95%9C%20%EC%9E%A5%EC%9C%BC%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-0A0A0A?style=flat-square)](https://whiteeye-dl.github.io/) [![모니터링 화면](https://img.shields.io/badge/%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81%20%ED%99%94%EB%A9%B4-%EC%97%B4%EA%B8%B0-FF5A4E?style=flat-square)](https://whiteeye-six.vercel.app/)

</div>

---

## 🐦‍⬛ WhiteEye(백안)는

**흰 눈(백안)을 뜬 까마귀**예요. 까마귀는 영리하고, 무리 속에서 이상한 움직임을 가장 먼저 알아채요.
저희는 계좌 사이의 돈 흐름을 **그래프**로 보고, 시간에 따라 바뀌는 관계를 학습해 **자금세탁 의심거래를 먼저 골라 주는 모델**을 만듭니다. 금융기관 담당자가 **같은 건수를 검토하더라도 더 많은 이상거래를 찾게** 돕는 게 목표예요.

> **핵심 질문** — 같은 수의 거래를 검토할 때, 그래프 딥러닝은 그래프 통계를 포함한 기존 머신러닝보다 더 많은 자금세탁 거래를 찾아낼 수 있을까?

## 🎯 프로젝트

| | |
|---|---|
| 📅 **기간** | 2026.12.8(화) ~ 12.18(금) · 평일 9일 · 12/18 최종 발표 |
| 📌 **주제** | 시계열 그래프 딥러닝 기반 이상금융거래 탐지 및 심사 최적화 AI |
| 🏦 **대상 업무** | 자금세탁방지(AML) 의심거래 탐지 · 조사 보조 |
| 📊 **데이터** | IBM AMLworld HI-Small (합성 거래 약 508만 건, 자금세탁 라벨 약 0.1%) |
| 🧠 **기술** | 그래프 신경망(GNN) · 시간 정보 학습 · 설명 가능한 AI |
| 📏 **성과 지표** | 정확도가 아니라 **PR-AUC · Recall@K** — 상위 K건 검토에서 몇 건을 잡았나 |
| 🎁 **산출물** | 재현 가능한 학습 코드 · 비교 실험 보고서 · 심사 대시보드 |

```mermaid
flowchart LR
  A["💳 거래 데이터<br/>송수신 계좌 · 금액 · 시점"] --> B["🕸️ 그래프 학습<br/>계좌 = 노드 · 거래 = 간선"]
  B --> C["🎯 위험도 산출<br/>거래별 점수 · 근거 거래"]
  C --> D["🧑‍💼 심사 지원<br/>우선순위 · 담당자 판단"]
```

## 🧪 비교 실험

딥러닝이 정말 필요한지, 기준선부터 한 칸씩 올라가며 확인해요.

| 단계 | 모델 | 확인하는 것 |
|:---:|---|---|
| 0 | 규칙 기반 | 기본 기준선 |
| 1 | LightGBM · MLP | 정형 ML · 일반 DL 기준선 |
| 2 | **LightGBM + 그래프 통계** | 꼭 이겨야 하는 강한 기준선 |
| 3 | GraphSAGE · GAT | 관계 정보의 추가 가치 |
| 4 | Temporal GNN *(심화)* | 시간 정보의 추가 가치 |

> GNN이 기준선보다 낫지 않으면 그대로 솔직하게 보고합니다. 범죄 여부 확정이나 실제 거래 차단은 범위가 아니에요.

## 🗓️ 일정

| 기간 | 단계 | 제출 |
|---|---|---|
| 12/8 ~ 12/9 | 0. 준비 — 주제 · 역할 · 기획서 | 🚨 12/9 18:00 기획서 |
| 12/10 | 1. 데이터 검증 | |
| 12/11 ~ 12/14 | 2. 기준선 확립 | 12/14 데이터 명세서 |
| 12/14 ~ 12/15 | 3. 딥러닝 비교 · 4. 서비스 통합 | 🚨 12/15 09:00 보고서 · PPT 초안 |
| 12/16 ~ 12/18 | 5. 최종 검증 · 발표 | 🚨 12/18 09:00 최종본 · 13:00 발표 · 22:00 전체 파일 |

## 🗂️ 저장소

| | 저장소 | 하는 일 |
|:---:|---|---|
| 🧪 | [**WhiteEye-DL_AI**](https://github.com/WhiteEye-DL/WhiteEye-DL_AI) | 데이터 검증 · 그래프 구축 · ML/GNN 비교 실험 |
| ⚙️ | [**WhiteEye-DL_BE**](https://github.com/WhiteEye-DL/WhiteEye-DL_BE) | 거래별 위험점수 · 심사 큐 API |
| 🎨 | [**WhiteEye-DL_FE**](https://github.com/WhiteEye-DL/WhiteEye-DL_FE) | 의심거래 검토 대시보드 · 관계망 화면 |

## 👥 팀 WhiteEye

| 역할 | 맡는 일 |
|---|---|
| 🗃️ 데이터 엔지니어링 | 데이터 확보 · EDA · 시간순 분할 · 그래프 구축 · 공통 스키마 |
| 📐 기준 모델 · 평가 | 규칙 · LightGBM · 그래프 통계 ML, 평가 코드, 누수 검증 |
| 🕸️ GNN 모델 | GraphSAGE · GAT 간선 분류, 샘플링 · 학습 최적화 |
| ⏱️ 시간 모델 · 심화 | 시간 특성 · Temporal GNN, 일반화 · 조기 탐지 |
| 🖥️ 서비스 · 통합 | 심사 큐 · API · 관계망 UI · 통합 시연 |
| 🔍 XAI · 업무 효율 | 근거 추출 · 충실도 평가, Recall@K · 심사 비용 분석 |

> 팀원 소개는 첫 회의에서 역할이 정해지면 채워요.

## 🔁 일하는 방식

- 모든 모델은 **같은 데이터 버전 · 같은 시간순 분할 · 같은 평가 코드**로 잽니다.
- 예측 시점 이전 거래만 특성에 넣어요. 미래 정보가 섞이면 그 실험은 무효예요.
- 브랜치는 `feat/` `fix/` `docs/` `refactor/` `data/` 로 시작하면 PR 라벨이 자동으로 붙어요.
- 실험은 `EXP-` 번호를 붙여 [실험 기록표](https://github.com/WhiteEye-DL/WhiteEye-DL_AI/blob/main/experiments/README.md)에 남기고, PR에 그 번호를 적어요.

<div align="center">
<sub>🐦‍⬛ 흰 눈은 먼저 알아챕니다 · WhiteEye-DL</sub>
</div>
