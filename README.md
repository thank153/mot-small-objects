# Multi-Object Tracking with Appearance Feature Information for Small Objects

> 소개용 저장소입니다. 구현 코드는 공개하지 않습니다.
> **석사학위 청구논문** · 단독 연구

## 개요

드론(UAV) 영상의 다중 객체 추적은 대상이 작고 화면 내 이동이 커서, 위치·움직임 정보만으로는
프레임 간 동일 객체를 잇는 데 실패하기 쉽다. 특히 카메라가 움직이면 칼만 필터의 운동 예측이 흔들리고,
객체가 겹치거나 잠시 가려졌다 나타나면 ID가 바뀌어 버린다(ID switch).

이 연구는 **외형 특징(appearance feature) 정보를 association 단계에 도입해 소형 객체 추적의 ID 일관성을 개선**한다.

## 접근

기존 tracking-by-detection의 association은 IoU·모션 기반 단일 단계 매칭에 의존한다.
여기에 **HOG(Histogram of Oriented Gradients) 기반 외형 특징을 결합한 3단계 association**을 설계했다.

```
Detection
  → 1단계: 고신뢰 검출 · 모션 기반 매칭
  → 2단계: 저신뢰 검출 · 외형 특징(HOG) 결합 매칭
  → 3단계: 미매칭 트랙 복구
  → Track
```

작은 객체는 딥러닝 Re-ID 특징이 불안정해지는 구간이 있어, 계산 비용이 낮고 소형 객체에서
비교적 안정적인 HOG를 택했다.

## 실험

- **데이터셋** — UAVDT (UAV Detection and Tracking benchmark)

| 지표 | 개선폭 |
|---|---|
| IDF1 (ID 일관성) | **+1.9pp** |
| MOTA (전체 추적 정확도) | **+5.4pp** |
| 오탐(False Positive) | **-37.9%** |

IDF1과 MOTA가 함께 오르고 오탐이 크게 줄었다는 것은, 외형 정보가 단순히 매칭을 더 시키는 게 아니라
**잘못된 매칭을 걸러내는 방향으로 작동**했다는 뜻이다.

## 기술 스택

Python · PyTorch · OpenCV · HOG · Kalman Filter · Hungarian Algorithm

## 참고 / 출처

- **UAVDT** — Du et al., *The Unmanned Aerial Vehicle Benchmark: Object Detection and Tracking*, ECCV 2018
- **SORT** — Bewley et al., *Simple Online and Realtime Tracking*, ICIP 2016
- **DeepSORT** — Wojke et al., *Simple Online and Realtime Tracking with a Deep Association Metric*, ICIP 2017
- **ByteTrack** — Zhang et al., *ByteTrack: Multi-Object Tracking by Associating Every Detection Box*, ECCV 2022
- **HOG** — Dalal & Triggs, *Histograms of Oriented Gradients for Human Detection*, CVPR 2005
