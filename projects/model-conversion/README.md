# Edge·GPU 서버 모델 변환 및 최적화

학습한 객체 탐지·분할 모델을 차량 단말과 GPU 서버에 배포하기 위한 모델 변환 및 추론 검증 작업입니다. PyTorch 기반 모델을 ONNX, TensorRT, TFLite 등 배포 형식으로 변환하고, 정확도·지연·메모리의 변화와 장비별 지원 연산을 확인했습니다.

## 주요 사례

### 1. EoMT TensorRT FP16 변환 중 NaN 발생

DINOv3 백본의 EoMT 분할 모델을 ONNX로 변환했을 때 PyTorch와 출력이 일치했으나, TensorRT FP16 엔진에서는 전체 출력이 NaN이 되는 문제가 발생했습니다.

일부 LayerNorm·Softmax·MatMul 연산을 FP32로 유지해도 문제가 해결되지 않았습니다. FP32 엔진이 정상 동작하는 것을 대조군으로 확인한 뒤 중간 레이어의 활성값을 분석했습니다. 그 결과 첫 Transformer 블록 이후 residual stream에 FP16 최대 표현값(65,504)을 넘는 약 106,604의 값이 유지되어 overflow하고 LayerNorm에서 NaN이 전파된다는 것을 확인했습니다.

PyTorch autocast는 residual 덧셈에서 FP32를 유지할 수 있었지만 TensorRT의 일반 FP16 변환은 같은 동작을 보장하지 않았습니다. BF16 엔진은 정상 동작하지만 지원 GPU에 제약이 있고 경계 픽셀의 차이가 나타났습니다.

### 2. Residual rescale을 통한 수치 범위 개선

Residual stream의 크기를 일정한 비율로 줄이고, 이를 참조하는 LayerNorm의 epsilon을 스케일의 제곱으로 보정해 원래 출력 특성을 유지하는 방식을 적용했습니다. PyTorch 기준 변환 전후 출력 일치 여부를 먼저 검증한 뒤 ONNX·TensorRT 단계로 진행했습니다.

![활성값 overflow 원인과 residual rescale 원리](docs/figures/massive_activation_rescale.png)

배경이 대부분인 균열 분할 영상에서는 NaN 출력이 모두 배경 마스크로 바뀌어도 전체 픽셀 일치율이 높게 나올 수 있었습니다. 따라서 배경을 제외한 전경 일치율, 클래스별 IoU, 최종 서비스 산출물인 균열 길이 차이를 함께 평가했습니다.

![동일 노면의 엔진별 마스크 비교](docs/figures/eomt_engine_masks_crop.jpg)

![A100에서 엔진별 전경 일치율과 지연 비교](docs/figures/eomt_backends.png)

A100에서 기존 PyTorch FP16 추론과 비교할 때 rescale + safe-FP16 조합은 측정 지연을 약 57ms로 줄이면서 FP32 기준 전경 일치율 중앙값 0.996을 유지했습니다. 같은 실행 내 상대 성능을 비교한 결과로, 공유 GPU 부하와 GPU 종류에 따라 절대 지연은 달라질 수 있습니다.

### 3. 검출 모델의 TFLite 경량화

Ultralytics 내장 export, ONNX 기반 변환, FP16·INT8 양자화 방식을 비교했습니다. INT8 변환에서 박스 분포와 클래스 logit의 값 범위 차이로 좌표 정확도와 신뢰도 분포가 달라지는 문제가 있었습니다.

일반적인 NMS 제거만으로는 DFL 디코딩이 변환 그래프에 남아 있었기 때문에, 모델의 head 출력과 단말의 후처리를 분리하는 raw-head 방식을 검토했습니다. 박스와 클래스 출력을 분리해 양자화 스케일의 차이를 줄이고, 디코딩 및 NMS는 단말에서 수행하도록 구성했습니다.

![일반 export와 raw-head 출력 방식 비교](docs/figures/raw_head_vs_standard.png)

변환 후에는 각 형식에서 클래스별 최적 임계값을 따로 구해 precision·recall을 비교했습니다. FP16 입출력과 INT8의 검출 손실을 확인하고, INT8에서 위치 정확도가 떨어지는 검출 모델은 FP16으로 되돌렸습니다.

### 4. 분할 모델의 모바일 GPU 적용

TwinLiteNet+와 YOLOPX 등 차선·주행영역 모델을 ONNX·TFLite로 변환했습니다. 변환기마다 연산 지원, tensor layout과 calibration 입력이 다르다는 점을 고려해 동일한 영상의 원본 모델 결과와 변환 모델 결과를 비교했습니다.

TwinLiteNet+ 변환 과정에서 기존 모델과 다른 주행영역 출력이 나타났고, 모바일 GPU에서 부담이 큰 attention의 고차원 연산을 4D 기반 구조로 바꾼 변형 모델을 검토했습니다. Snapdragon 845 GPU에 주행영역·차선 모델을 TFLite FP16 형식으로 배포했습니다.

![동일 프레임의 PyTorch·ONNX·TFLite 주행영역 출력 비교](docs/figures/twinlitenet_formats_crop.jpg)

### 5. 서버 배포 검증의 공통화

TensorRT 버전 차이와 엔진 직렬화 형식에 따른 로딩 오류를 확인했고, 정적 shape와 입력·출력 구조 및 클래스·마스크 출력 일치 여부를 검사했습니다. 실제 서빙과 동일한 경로로 추론 지연을 측정하고 GPU 메모리 사용량을 구분했습니다. INT8 calibration 데이터 선정 조건과 전처리도 일관되게 유지했습니다.

## 결과 및 검증 범위

- ViT 기반 분할 모델의 FP16 overflow 문제를 해결하고 정상적인 TensorRT 추론이 가능하도록 했습니다.
- 단말 최적화에서는 가장 작은 형식이 항상 유리한 것이 아니라, 모델별 지원 연산과 변환 이후의 recall 및 박스·마스크 정확도를 함께 고려해 형식을 선정했습니다.
- EoMT의 rescale 기법은 해당 구조를 대상으로 검증한 방식으로 모든 모델에 동일하게 적용할 수 없습니다. 변환 엔진의 A100 측정값을 다른 GPU의 실제 처리 성능으로 일반화하지 않았습니다.

**기술 스택:** PyTorch, ONNX, ONNX Runtime, TensorRT, Torch-TensorRT, TensorFlow Lite, FP16, INT8, CUDA
