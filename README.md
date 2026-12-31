# 정현용 | Vision AI Engineer

## 주요 프로젝트

| 프로젝트 | 주요 업무 |
| --- | --- |
| [고속도로 돌발상황 탐지](projects/highway-incident-detection/README.md) | 사고·정차·역주행 차량 등 위험상황의 차량 단말 1차 탐지와 서버 재검증, 희귀 사례를 반영한 모델 개선 |
| [노면 균열 분석 및 측정](projects/road-crack-measurement/README.md) | 차선·주행영역 인식과 BEV 변환을 연계하여 차량 전방 5m 구간의 균열 길이·폭·면적 측정 |
| [도로 위 낙하물 판정](projects/road-debris-area-filter/README.md) | 객체 탐지 결과와 차선·주행영역 분석을 결합하여 실제 도로 위 낙하물 여부 판정 |
| [도로표지판 인식](projects/traffic-sign-recognition/README.md) | 중첩 타일 기반 소형 표지판 검출, 1,047종 표준 도안과 특징 비교를 통한 식별·속도제한·훼손 판별 PoC |
| [도로 시설물 탐지](projects/road-asset-detection/README.md) | 사전학습 모델의 활용 방식 비교, 8개국 데이터 기반 도로 시설물 5종 탐지 및 배포 |
| [도로 시설물 파손 탐지](projects/road-facility-damage-detection/README.md) | 가드레일·중앙분리대 파손 탐지 모델을 이용한 희귀 사례 선별, 라벨 검수 및 재학습 데이터 구축 |
| [포트홀 검수 자동화](projects/pothole-vlm-review/README.md) | 객체 탐지와 VLM의 단계별 판정, 공통 모델·어댑터 활용 및 신뢰도에 따른 자동 처리·사람 검수 분리 |
| [Edge·GPU 서버 모델 최적화](projects/model-conversion/README.md) | 서버·단말 환경별 모델 변환·양자화, 정확도·추론 지연·호환성 비교를 통한 배포 형식 선정 |
| [차량 영상 비식별화](projects/edge-face-plate-anonymization/README.md) | 단말 타일 추론 기반 얼굴·번호판 비식별화, 실제 업로드 영상의 미처리 사례 분석 및 박스 병합 방식 개선 |

## 기술 스택

- **Language / Framework:** Python, PyTorch, TensorFlow, OpenCV
- **Computer Vision:** Object Detection, Segmentation, Image Retrieval, VLM
- **Image Processing:** Camera Geometry, BEV, Homography
- **Inference / Serving:** ONNX Runtime, TensorRT, TensorFlow Lite, Ray Serve
- **Edge:** NVIDIA Jetson, DeepStream
