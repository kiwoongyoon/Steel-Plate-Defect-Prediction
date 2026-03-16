# Steel Plate Defect Prediction [(Link)](https://www.kaggle.com/competitions/playground-series-s4e3)

2024 Kaggle Tabular Playground Series : Steel Plate Defect Prediction  
강판(Steel Plates) 표면에서 발생하는 결함 확률 예측 대회

---

# 🏆 Result

- Public : 78/2199 
- Private : 74/2199
- Awards : -

---

## 주최 / 운영

- 주최: Kaggle
- 운영: Kaggle Playground Series

---

# Task

강판(Steel Plates) 표면에서 발생하는 **7가지 결함의 발생 확률을 예측**하는 문제입니다.

예측 대상 결함

- Pastry
- Z_Scratch
- K_Scatch
- Stains
- Dirtiness
- Bumps
- Other_Faults

| 알고리즘 | 데이터 | 문제 유형 | 평가 지표 |
|---|---|---|---|
| Tabular | Steel Plate Defect | Multi-label Classification | ROC-AUC |

---

# 대회 방식

본 대회는 **Kaggle Tabular Playground Series**로 진행되며,  
비교적 가벼운 데이터셋을 기반으로 머신러닝 모델을 실험하고 다양한 모델링 전략을 빠르게 테스트할 수 있도록 설계되었습니다.

## Evaluation

제출 결과는 **ROC-AUC** 지표를 사용하여 평가됩니다.

- 7개의 결함 각각에 대해 **ROC-AUC 계산**
- 최종 점수는 **7개 AUC 평균**

Final Score = (AUC₁ + AUC₂ + ... + AUC₇) / 7

---

# 대회 접근법

## 1. 문제 특성 분석

본 대회는 **Steel Plate의 결함 여부를 예측하는 Multi-label Classification 문제**입니다.

특징

- 하나의 샘플에서 여러 결함이 동시에 발생 가능
- 각 결함은 독립적인 Binary Classification 문제

따라서 다음 두 가지 접근 방식을 고려했습니다.

1. Multi-label single model
2. Defect-wise independent model

### 결정

**단일 모델 기반 Multi-label classification 방식 선택**

이유

- Feature 간 상호작용 학습 가능
- 모델 관리 단순화
- inference 속도 향상

---

## 2. Synthetic Dataset 분석

본 데이터셋은 **UCI Steel Plates Faults dataset을 기반으로 생성된 synthetic dataset**입니다.

특징

- 실제 데이터 분포와 유사
- 일부 feature distribution 차이 존재

따라서 다음 전략을 고려했습니다.

1. Synthetic dataset만 사용
2. UCI 원본 데이터 결합 학습

### 결정

Synthetic dataset 기반 모델 학습 후 성능 비교

이유

- 데이터 분포 mismatch 가능성 존재
- leaderboard leakage 방지

---

## 3. 모델 선택 전략

Tabular 데이터 특성상 다음 모델을 비교했습니다.

### Tree-based 모델

- LightGBM
- XGBoost
- CatBoost

장점

- Tabular 데이터에서 높은 성능
- Feature scaling 필요 없음
- 빠른 학습 속도

---

### Neural Network 기반 모델

- MLP
- TabNet
- FT-Transformer

장점

- feature interaction 학습 가능
- representation learning 가능

---

### 최종 전략

**Tree-based 모델 + Neural Network 앙상블**

이유

- Tree 모델 → 안정적인 성능
- Neural Network → feature interaction 강화

---

# Feature Engineering

## 1. Statistical Features

기본 feature 기반 통계 피처 생성

- Mean
- Standard Deviation
- Variance
- Range

목적

- feature distribution 특성 반영
- 데이터 분산 정보 활용

---

## 2. Feature Interaction

Tabular dataset에서는 feature 간 interaction이 중요합니다.

생성된 피처

- feature pair multiplication
- ratio features
- difference features

예시

feature_a * feature_b  
feature_a / feature_b  
feature_a - feature_b

---

## 3. Normalization

Neural Network 모델 학습을 위해

- StandardScaler
- MinMaxScaler

적용

---

# Modeling

### Machine Learning

- LightGBM
- XGBoost
- CatBoost

### Deep Learning

- MLP
- TabNet
- FT-Transformer

### Ensemble

- Weighted Average
- Stacking

---

# Final Strategy

최종 모델은 다음과 같은 구조로 구성했습니다.

1. LightGBM 기반 모델 학습
2. CatBoost 모델 학습
3. Neural Network 모델 학습
4. Weighted Ensemble 적용

장점

- 모델 간 variance 감소
- generalization 성능 향상
- 안정적인 leaderboard 성능 확보

---

# Dataset Info

## Train Data

train.csv

Steel plate defect dataset이며  
7개의 binary target 포함

- Pastry
- Z_Scratch
- K_Scatch
- Stains
- Dirtiness
- Bumps
- Other_Faults

---

## Test Data

test.csv

각 결함의 **발생 확률을 예측**

---

## Submission File

sample_submission.csv

id,Pastry,Z_Scratch,K_Scatch,Stains,Dirtiness,Bumps,Other_Faults

---

# 핵심 요약

- Multi-label classification 문제
- ROC-AUC 기반 평가
- Tree-based 모델 중심 학습
- Neural Network 모델 결합
- Ensemble 전략으로 성능 향상
