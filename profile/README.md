<div align="center">

<img src="https://raw.githubusercontent.com/WhiteEye-DL/.github/main/profile/assets/banner.png" width="100%" alt="WhiteEye-DL"/>

<br/>

![iM Digital Banker Academy](https://img.shields.io/badge/iM%20Digital%20Banker%20Academy-%EB%94%A5%EB%9F%AC%EB%8B%9D%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-0A0A0A?style=flat-square) ![상태](https://img.shields.io/badge/%EC%83%81%ED%83%9C-%EA%B0%9C%EB%B0%9C%20%EC%A4%91-FF5A4E?style=flat-square) ![기간](https://img.shields.io/badge/%EA%B8%B0%EA%B0%84-2026.12.08%20~%2012.18-0A0A0A?style=flat-square)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?style=flat-square&logo=pyg&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![React](https://img.shields.io/badge/React%20%2B%20TypeScript-0A0A0A?style=flat-square&logo=react&logoColor=white)

[![프로젝트 안내](https://img.shields.io/badge/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%95%88%EB%82%B4-%ED%95%9C%20%EC%9E%A5%EC%9C%BC%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-0A0A0A?style=flat-square)](https://whiteeye-dl.github.io/) [![예시 데이터 기반 화면 시안](https://img.shields.io/badge/%ED%99%94%EB%A9%B4%20%EC%8B%9C%EC%95%88-%EC%98%88%EC%8B%9C%20%EB%8D%B0%EC%9D%B4%ED%84%B0-FF5A4E?style=flat-square)](https://whiteeye-six.vercel.app/)

</div>

---

## 🐦‍⬛ WhiteEye(백안)는

**흰 눈(백안)을 뜬 까마귀**예요. 까마귀는 영리하고, 무리 속에서 이상한 움직임을 가장 먼저 알아채요.
은행 한 곳이 볼 수 있는 거래만으로 자금세탁을 어디까지 찾을 수 있는지 분석하고, 같은 조사량에서 모델 개선(관계 표현 · 증강)이 얼마나 더 찾는지 검증합니다. 최종 모델 점수는 의심거래 분석 · RAG 분석 의견 · 모의 STR 작성 서비스에 연결합니다.

> **핵심 질문** — 개별 은행이 관측하는 거래만으로, 같은 조사량에서 모델을 고치면 자금세탁 거래를 더 찾을 수 있을까? 그래도 놓치는 거래는 무엇일까?

## 🎯 프로젝트

| | |
|---|---|
| 📅 **기간** | 2026.12.8(화) ~ 12.18(금) · 평일 9일 · 12/18 최종 발표 |
| 📌 **주제** | 금융기관의 자금세탁 탐지 한계 분석 및 개선 방안 |
| 🏦 **대상 업무** | 자금세탁방지(AML) 의심거래 탐지 · 조사 보조 |
| 📊 **데이터** | IBM AMLworld HI-Small (합성 거래 약 508만 건, 자금세탁 라벨 약 0.1%) |
| 🧠 **기술** | LightGBM · 정형 및 그래프 딥러닝 · FastAPI · Kafka · React + TypeScript |
| 📏 **성과 지표** | **평균 정밀도(AP) · 일별 Recall@K** |
| 🎁 **산출물** | 재현 가능한 학습 코드 · 비교 실험 보고서 · 심사 대시보드 |

```mermaid
flowchart LR
  A["합성 거래 데이터"] --> B["모델 비교<br/>거래 · 이력 · 관계 정보"]
  B --> C["사전 계산한 거래별 위험점수"]
  C --> D["Kafka 과거 거래 재생"]
  D --> E["상위 K건 검토<br/>관련 거래 · 담당자 의견"]
```

## 현재 개발 상태

- **AI**는 공통 데이터 처리와 평가 환경을 개발 중입니다.
- **BE**는 과거 거래 재생, Kafka·Compose, 검토 목록·관련 거래 API와 담당자 의견 저장을 구현했습니다.
- **FE**는 예시 데이터 기반 화면 시안을 배포했고 BE API 연동을 준비 중입니다.

## 🧪 비교 실험

| 모델 후보 | 확인하는 것 |
| --- | --- |
| LightGBM | 거래 정보에 이력과 관계 정보를 추가했을 때의 효과 |
| MLP · Residual MLP | 정형 딥러닝 후보 비교 |
| MEGA-PNA-lite 등 그래프 딥러닝 후보 | 거래 방향과 계좌 관계를 모델에 반영했을 때의 효과 |

최종 모델은 공통 검증 결과로 선정합니다. 과거 거래 재생 시연은 IBM AMLworld의 합성 거래에 사전 계산한 점수를 연결하는 구조입니다. 현재 배포된 화면은 예시 데이터로 동작하며, 최종 판단은 담당자가 합니다.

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
| ⚙️ | [**WhiteEye-DL_BE**](https://github.com/WhiteEye-DL/WhiteEye-DL_BE) | Kafka 과거 거래 재생 · 검토 목록 · 관련 거래 · 의견 API |
| 🎨 | [**WhiteEye-DL_FE**](https://github.com/WhiteEye-DL/WhiteEye-DL_FE) | React·TypeScript 화면 시안 · 오늘 검토 · 2D 관계망 |

## 👥 팀 WhiteEye

<table>
  <tr>
    <td align="center" valign="top">
      <a href="https://github.com/BigskyYang"><img src="https://avatars.githubusercontent.com/u/221086209?s=160" width="76" height="76" alt="양대천 GitHub 프로필 사진"></a><br>
      <strong><a href="https://github.com/BigskyYang">양대천</a></strong><br>
      <sub>@BigskyYang</sub><br>
      <sub>PM · 공통 평가</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/gansoochi300"><img src="https://avatars.githubusercontent.com/u/352260984?s=160" width="76" height="76" alt="이재혁 GitHub 프로필 사진"></a><br>
      <strong><a href="https://github.com/gansoochi300">이재혁</a></strong><br>
      <sub>@gansoochi300</sub><br>
      <sub>데이터 · 금융 분석</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/JongMoon7"><img src="https://avatars.githubusercontent.com/u/107396365?s=160" width="76" height="76" alt="전종문 GitHub 프로필 사진"></a><br>
      <strong><a href="https://github.com/JongMoon7">전종문</a></strong><br>
      <sub>@JongMoon7</sub><br>
      <sub>그래프 딥러닝</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/FAITRUEE"><img src="https://avatars.githubusercontent.com/u/165881199?s=160" width="76" height="76" alt="이성진 GitHub 프로필 사진"></a><br>
      <strong><a href="https://github.com/FAITRUEE">이성진</a></strong><br>
      <sub>@FAITRUEE</sub><br>
      <sub>풀스택 · 운영</sub>
    </td>
    <td align="center" valign="top">
      <a href="https://github.com/snowlime"><img src="https://avatars.githubusercontent.com/u/284246849?s=160" width="76" height="76" alt="김성진 GitHub 프로필 사진"></a><br>
      <strong><a href="https://github.com/snowlime">김성진</a></strong><br>
      <sub>@snowlime</sub><br>
      <sub>프론트엔드 · 심사 UX</sub>
    </td>
  </tr>
</table>

## 🔁 일하는 방식

- 모든 모델은 **같은 데이터 버전 · 같은 시간순 분할 · 같은 평가 코드**로 잽니다.
- 예측 시점 이전 거래만 특성에 넣어요. 미래 정보가 섞이면 그 실험은 무효예요.
- 브랜치는 `feat/` `fix/` `docs/` `refactor/` `data/` 로 시작하면 PR 라벨이 자동으로 붙어요.
- 실험은 `EXP-` 번호를 붙여 [실험 기록표](https://github.com/WhiteEye-DL/WhiteEye-DL_AI/blob/main/experiments/README.md)에 남기고, PR에 그 번호를 적어요.

<div align="center">
<sub>🐦‍⬛ 흰 눈은 먼저 알아챕니다 · WhiteEye-DL</sub>
</div>
