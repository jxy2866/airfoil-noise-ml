# Airfoil Self-Noise Prediction with Machine Learning

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jxy2866/airfoil-noise-ml/blob/main/airfoil_noise_ml.ipynb)

NASA 무반향 풍동에서 측정한 NACA 0012 에어포일 자기소음 데이터로, 날개 형상과 유동 조건에서 소음(음압레벨, dB)을 예측하는 프로젝트.

## 동기
<!-- 직접 작성: 왜 이 주제를 골랐는지 (예: 자동차 NVH 수업, 공기역학 관심 등) -->

## 데이터
- 출처: UCI Machine Learning Repository — Airfoil Self-Noise (NASA, 1,503개 샘플)
- 입력: 주파수 f [Hz], 받음각 α [deg], 시위 길이 c [m], 자유류 속도 U [m/s], 흡입면 배제두께 δ* [m]
- 출력: 음압레벨 SPL [dB]

## 방법
1. 데이터 탐색 (변수별 소음과의 관계 시각화)
2. 학습/테스트 분리 (8:2), 주파수 로그 변환
3. 선형회귀 · 랜덤포레스트 · 신경망(MLP) 비교 (MAE, R²)
4. 변수 중요도 분석

## 결과
| 모델 | MAE [dB] | R² |
|---|---|---|
| 선형회귀 | 3.66 | 0.520 |
| 랜덤포레스트 | 1.23 | 0.932 |
| 신경망(MLP) | 2.55 | 0.763 |
테스트 데이터 301개 기준 (random_state=0)

## 해석
<!-- 직접 작성: 어떤 모델이 왜 좋았는지, 가장 중요한 변수와 그 물리적 의미 -->

## 한계와 다음 단계
<!-- 직접 작성 -->

## 실행 방법
`airfoil_noise_ml.ipynb`를 Google Colab에서 열고 위에서부터 실행.
