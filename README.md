# 정현용 | Vision AI Engineer Portfolio

실제 차량 영상과 CCTV를 활용해 AI 모델 개발부터 운영 서비스까지 연결해 온 Vision AI 엔지니어입니다.

이 포트폴리오는 도로 환경 인식, 모델 학습·개선, 데이터 구축, Edge·GPU 서버 추론 분야의 실무 프로젝트를 **문제 정의, 기술적 판단, 담당 역할, 결과 및 검증 한계** 중심으로 정리한 경력기술서입니다.

## 핵심 역량

| 영역 | 경험 |
| --- | --- |
| Computer Vision | Object Detection · Semantic/Instance Segmentation · 소형 객체 인식 |
| 영상 기하 | 단안 카메라 · 좌표 변환 · BEV · 거리·길이·면적 측정 |
| 데이터 중심 AI | 희소 사례 선별 · Pseudo Label · 라벨 검수 · 오류 분석 및 모델 개선 |
| 모델 연구 | 데이터 특성과 서비스 목적에 따른 모델 선정 · VLM |
| 모델 배포 | PyTorch · ONNX · TensorRT · TFLite · Edge/GPU 서버 최적화 |

## 프로젝트

| 프로젝트 | 핵심 역량 |
| --- | --- |
| [고속도로 돌발상황 탐지](projects/highway-incident-detection/README.md) | 차량 단말·서버 역할 분리와 희소 사례 개선 |
| [BEV 기반 노면 균열 정량화](projects/road-crack-measurement/README.md) | 단안 기하·차선·주행영역 분할을 실제 거리 측정으로 연결 |
| [차선·주행 가능 영역 기반 위험물 판정](projects/road-debris-area-filter/README.md) | 객체와 도로 구조 인식 결합, 모델 변경에 따른 운영 회귀 개선 |
| [도로표지판 검출·식별 PoC](projects/traffic-sign-recognition/README.md) | 소형 객체와 실제 학습 이미지가 부족한 다종 표지판 인식 |
| [도로 시설물 객체 탐지](projects/road-asset-detection/README.md) | 지역별 외형 차이와 클래스 불균형을 고려한 시설물 모델 개발 |
| [도로 시설물 손상 탐지 및 데이터 마이닝](projects/road-facility-damage-detection/README.md) | 희귀 파손 데이터의 탐색·검수·학습 순환 구조 |
| [VLM 기반 포트홀 검수 자동화](projects/pothole-vlm-review/README.md) | 영상 맥락과 국소 파손 판단을 분리하고 서비스 오승인 위험을 고려 |
| [Edge·GPU 서버 모델 변환 및 추론 최적화](projects/model-conversion/README.md) | PyTorch 모델의 다양한 하드웨어 배포와 수치 안정성 검증 |
| [차량 단말 영상 비식별화](projects/edge-face-plate-anonymization/README.md) | 소형 얼굴·번호판 탐지, 타일 경계 오류 분석 및 모자이크 처리 |

## 개발 관점

- 모델 자체의 점수뿐 아니라 실제 서비스 목적과 사용 환경을 고려해 기술을 선택했습니다.
- 기존 모델의 오류를 분석하여 데이터, 모델, 후처리, 운영 흐름 중 어떤 부분이 문제인지 구분하고 개선했습니다.
- 모델이나 평가 기준을 변경할 때 비교 조건을 검토하고, 추론 속도와 정확도 및 결과의 일관성을 함께 확인했습니다.

## 공개 범위

이 저장소는 공개용 경력 포트폴리오이며, 구현 소스 코드, 학습 데이터, 모델 가중치, 내부 시스템 및 업무 자료는 포함하지 않습니다. 도식은 각 프로젝트의 개념적인 구성과 기술적 접근을 보여주기 위해 재구성했습니다.
