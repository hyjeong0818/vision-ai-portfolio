# 정현용 | Vision AI Engineer

자이플래닛과 다리소프트에서 영상 인식 모델을 개발하고, 모델의 출력을 실제 서비스에 적용하는 업무를 담당했습니다.

다리소프트에서는 차량 카메라 영상에서 도로 위험 상황과 시설물, 노면 파손을 인식하는 모델을 개발했습니다. 단말의 실시간 탐지부터 서버의 재검증, 도로 영역 분석, 균열의 길이·폭 측정까지 서비스에 필요한 기능을 구현했습니다.

## 주요 프로젝트

| 프로젝트 | 주요 업무 |
| --- | --- |
| [고속도로 돌발상황 탐지](projects/highway-incident-detection/README.md) | 사고·정차·역주행 차량, 보행자, 낙하물 탐지 및 단말·서버 연계 |
| [노면 균열 분석 및 측정](projects/road-crack-measurement/README.md) | 차선·주행영역 인식, BEV 변환, 균열의 길이·폭·면적 측정 |
| [도로 위 낙하물 판정](projects/road-debris-area-filter/README.md) | 도로 영역과 차선을 이용한 낙하물 위치 판정 |
| [도로표지판 인식](projects/traffic-sign-recognition/README.md) | 소형 표지판 검출, 1,047종 표지판 식별, 속도제한 및 훼손 판별 |
| [도로 시설물 탐지](projects/road-asset-detection/README.md) | 국가별 도로 시설물 5종 탐지 및 학습 데이터 구축 |
| [도로 시설물 파손 탐지](projects/road-facility-damage-detection/README.md) | 가드레일·중앙분리대 파손 탐지 및 희소 사례 수집 |
| [포트홀 검수 자동화](projects/pothole-vlm-review/README.md) | VLM을 활용한 포트홀 검수 및 자동 처리 판단 |
| [Edge·GPU 서버 모델 최적화](projects/model-conversion/README.md) | 모델 변환, 양자화 및 정확도·추론 성능 검증 |
| [차량 영상 비식별화](projects/edge-face-plate-anonymization/README.md) | 단말의 얼굴·번호판 탐지 및 모자이크 처리 |

## 기술 스택

- **Language / Framework:** Python, PyTorch, TensorFlow, OpenCV
- **Computer Vision:** Object Detection, Segmentation, Image Retrieval, VLM
- **Image Processing:** Camera Geometry, BEV, Homography
- **Inference / Serving:** ONNX Runtime, TensorRT, TensorFlow Lite, Ray Serve
- **Edge:** NVIDIA Jetson, DeepStream
