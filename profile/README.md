<div align="center">

<img src="https://raw.githubusercontent.com/WhiteEye-DL/.github/main/profile/assets/banner.png" width="100%" alt="WhiteEye-DL"/>

<br/>

![iM Digital Banker Academy](https://img.shields.io/badge/iM%20Digital%20Banker%20Academy-%EB%94%A5%EB%9F%AC%EB%8B%9D%20%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-0A0A0A?style=flat-square) ![상태](https://img.shields.io/badge/%EC%83%81%ED%83%9C-%EC%99%84%EB%A3%8C%20(12.18%20%EB%B0%9C%ED%91%9C)-FF5A4E?style=flat-square) ![기간](https://img.shields.io/badge/%EA%B8%B0%EA%B0%84-2026.12.08%20~%2012.18-0A0A0A?style=flat-square)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![PyG](https://img.shields.io/badge/PyTorch%20Geometric-3C2179?style=flat-square&logo=pyg&logoColor=white) ![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32?style=flat-square) ![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![React](https://img.shields.io/badge/React%20%2B%20TypeScript-0A0A0A?style=flat-square&logo=react&logoColor=white)

[![프로젝트 안내](https://img.shields.io/badge/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%20%EC%95%88%EB%82%B4-%ED%95%9C%20%EC%9E%A5%EC%9C%BC%EB%A1%9C%20%EB%B3%B4%EA%B8%B0-0A0A0A?style=flat-square)](https://whiteeye-dl.github.io/) [![서비스 화면](https://img.shields.io/badge/%EC%84%9C%EB%B9%84%EC%8A%A4%20%ED%99%94%EB%A9%B4-%EC%97%B4%EA%B8%B0-FF5A4E?style=flat-square)](https://whiteeye-six.vercel.app/)

</div>

---

## 🐦‍⬛ WhiteEye(백안)는

**흰 눈(백안)을 뜬 까마귀**예요. 까마귀는 영리하고, 무리 속에서 이상한 움직임을 가장 먼저 알아채요.
은행 한 곳이 볼 수 있는 거래만으로 위험한 거래를 먼저 찾는 딥러닝 모델(**GINe+GAN**)을 만들고, 그 점수를 AML 담당자의 **선별 → 근거 확인 → 분석 의견 → 모의 보고서** 업무로 잇는 서비스를 만들었어요. 순서는 모델이 정하고, 판단은 담당자가 합니다.

> **핵심 질문** — 은행 한 곳이 볼 수 있는 거래만으로 위험 점수를 매길 때, 계좌 간 거래 관계를 학습하고 낮게 평가된 이상거래를 보강하면 같은 검토량에서 이상거래를 더 앞 순위에 놓을 수 있을까? 그 결과로 담당자의 검토와 보고를 도울 수 있을까?

## 🎯 프로젝트

| | |
|---|---|
| 📅 **기간** | 2026.12.8(화) ~ 12.18(금) · 평일 9일 · 12/18 최종 발표 |
| 📌 **주제** | 딥러닝 기반 자금세탁 탐지 지원 서비스 |
| 🏦 **대상 업무** | 자금세탁방지(AML) 의심거래 선별 · 검토 · 보고 지원 |
| 📊 **데이터** | IBM AMLworld HI-Small (합성 거래 5,078,345건 · 계좌 515,088개 · 은행 30,528개, 자금세탁 0.102%) |
| 🧠 **모델** | GINe(계좌 관계 그래프 신경망) + 조건부 GAN 보강 · 순위 보정 — 비교: LightGBM · GAT · GINe |
| 🧩 **서비스** | FastAPI · Kafka 과거 거래 재생 · Prometheus/Grafana 관측 · React + TypeScript · 법령 RAG(bge-m3) |
| 📏 **지표** | 평균 정밀도(AP) · 하루 상위 50건 발견율(Recall@50) — 은행별 관측 범위에서 채점 |
| 🎁 **산출물** | 학습 · 평가 코드 · 검토 지원 서비스(6개 화면) · 공통 명세 · 최종 보고서 · 발표 |

```mermaid
flowchart LR
  A["합성 거래 원장"] --> B["은행별 관측 범위<br/>거래 그래프"]
  B --> C["GINe+GAN<br/>거래별 위험 점수"]
  C --> D["Kafka 과거 거래 재생<br/>하루 마감 · 검토 목록"]
  D --> E["근거 확인 · 검토 기준<br/>RAG 분석 의견"]
  E --> F["담당자 결정 · 사유<br/>모의 보고서 PDF"]
```

## 📊 결과

**탐지 모델** — 학습 9/1~6 · 검증 9/7~8 · 평가 9/9~18, 시드 42·43·44 평균, 은행별 관측 범위에서 채점

| 모델 | 평균 AP (발표 비교용 5개 은행) | 평균 Recall@50 |
|---|:---:|:---:|
| **GINe+GAN (Ours)** | **0.66324** | **85.23%** |
| GINe | 0.66054 | 85.08% |
| GAT | 0.62128 | 83.47% |
| LightGBM (47열) | 0.60401 | 82.22% |

- 5개 은행(001 · 001267 · 0213 · 011 · 012)에서 GINe+GAN이 모두 AP가 가장 높았고, 개선 폭은 거래 이력이 가장 짧은 001 은행에서 가장 컸어요(Recall@50 +0.80%p).
- ⚠️ 이 표는 평가 결과를 본 뒤 고른 5개 은행의 **사후 비교**예요(GINe+GAN은 보정 한도를 ±0.4로 고친 판, LightGBM은 관계 특성을 뺀 47열). 처음 정한 24개 은행 기준에서는 LightGBM(55열) 평균 AP 0.696이 가장 높았고 GINe+GAN · GINe는 0.634였어요. 그래서 「GAN 보강이 항상 낫다」고 일반화하지 않아요.

**검토 지원 서비스** — 001 은행 2022-09-09 하루(11,384건) 재생

- 24시 마감에 위험 점수 상위 500건 검토 목록 확정 · 거래 누락 · 중복 · 다음 날 거래 0건
- 모델 목록 밖이라도 모의 규칙에 걸린 거래 2,725건은 별도 탭에서 확인
- 분석 의견(RAG) 저장본 상위 20건 자동 검증 20/20 통과 · 법령 인용 26곳 모두 원문과 일치
- 재생 중 점수 처리기를 멈추면 약 30초 안에 경보, 다시 켜면 쌓인 8,514건이 약 10초 만에 0건

> 모든 수치는 공개 합성 데이터에서 얻었어요. 실제 은행 데이터 · 실제 FIU 보고는 다루지 않았어요.

## 🗓️ 일정

| 기간 | 한 일 | 상태 |
|---|---|:---:|
| 12/8 ~ 12/9 | 주제 · 기간 분할 · 평가 기준 확정, 기획서 제출 | ✅ |
| 12/10 ~ 12/11 | 공통 전처리 · 평가 코드 상호 검토, 모델 · 서비스 · RAG 구현 | ✅ |
| 12/12 ~ 12/14 | 은행별 실험, 전체 은행 통합 학습, 서비스 연결 · 검증 | ✅ |
| 12/15 | 중간 보고서 · 발표, 평가 구간(9/9~18) 채점 | ✅ |
| 12/16 ~ 12/17 | 결과 확정, 시연 은행 001 전환, RAG 저장본 · 시연 영상, 보고서 · 발표자료 대조 | ✅ |
| 12/18 | 최종 보고서 제출 · 최종 발표 | ✅ |

## 🗂️ 저장소

| | 저장소 | 하는 일 |
|:---:|---|---|
| 🧪 | [**WhiteEye-DL_AI**](https://github.com/WhiteEye-DL/WhiteEye-DL_AI) | 데이터 검증 · 공통 평가 · 탐지 모델 실험 · RAG 법령 검색과 검증기 |
| ⚙️ | [**WhiteEye-DL_BE**](https://github.com/WhiteEye-DL/WhiteEye-DL_BE) | Kafka 과거 거래 재생 · 검토 목록 · 근거 · 분석 의견 · 모의 보고서 API · 관측 |
| 🎨 | [**WhiteEye-DL_FE**](https://github.com/WhiteEye-DL/WhiteEye-DL_FE) | 거래 흐름 · 오늘 검토 · 검토·보고 · 운영 상태 · 연구 결과 · 사례 비교 화면 |
| 📐 | [**WhiteEye-DL.github.io**](https://github.com/WhiteEye-DL/WhiteEye-DL.github.io) | 프로젝트 안내 페이지 · 공통 명세(데이터 · 인터페이스) |

> 서비스 화면 [whiteeye-six.vercel.app](https://whiteeye-six.vercel.app/)은 시연용 BE가 꺼져 있으면 화면에 든 시연 데이터로 동작하고, 화면에 「시연 데이터」라고 표시해요.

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
      <sub>프론트엔드 · 검토 UX</sub>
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
