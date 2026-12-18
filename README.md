# KOAI 실라버스 AI 공부

[KOAI 실라버스](https://kitpa.org/koai/syllabus)(IOAI 2027 기준)를 순서대로 공부하는 강의 노트북 모음이에요.
각 강의에는 풀이 과정을 따라가는 설명과 실행 예제, **4지선다형 2문항**, 기존 **코딩·개념 연습 6문항**이 있어요. 35강에서 선택형 70문항과 연습 210문항을 풀 수 있어요.

## 코드가 낯설 때

- 모든 예제 바로 앞의 **코드 읽기**에서 처음 쓰는 함수의 입력과 결과, 눈여겨볼 인수를 확인하세요. 1강 예제 3에서는 `np.arange(12).reshape(3, 4)`를 두 단계로 나눠서 직접 실행해요.
- **준비 셀에서 가져온 것**에는 직접 만든 함수와 제공된 데이터가 나와요. **코드 펼치기**에서 import부터 구현까지 볼 수 있어요. 이 코드는 준비 셀에서 실행했으니 따라치기에는 예제에 보이는 코드만 입력하세요.
- **먼저 실행할 예제**가 있으면 표시된 예제의 **예제 실행** 또는 **내 코드 실행**으로 필요한 변수를 먼저 만드세요. `예제(번호)`만 실행하면 화면이 열려요. 커널을 다시 시작했다면 준비 셀부터 실행하세요.
- 값은 `print(a)`, 모양은 `print(a.shape)`, 자료형은 `print(a.dtype)`으로 확인해요. `plt.show()`는 Matplotlib이 그린 그래프를 표시하는 함수예요.

## 노트북으로 공부하는 법

1. 맨 위 준비 셀을 먼저 실행하세요. 실습 데이터와 채점 함수가 준비돼요. 앞에서 만든 변수를 이어 쓰는 예제는 순서대로 실행하세요.
2. **따라치기**에서 왼쪽 코드를 보고 오른쪽 빈칸에 `import`부터 직접 입력하세요. **내 코드 실행**은 이번에 입력한 코드에서 필요한 이름을 불러왔는지 확인해요. **예제 실행**은 왼쪽 코드를 그대로 실행해요.
3. 두 번째에는 **import 가리기**를 켜세요. 예를 들어 본문에 `np.array`가 보이면 `import numpy as np`를 떠올려 직접 써 보세요. **내 코드 실행**을 누르면 빠진 이름이 힌트로 나와요. **예제와 비교**를 누르면 원본과 다른 줄을 확인할 수 있어요.
4. **PRIMM** 탭에서 출력을 먼저 예측한 다음 조건을 바꿔 실행해 보세요.
5. **KOAI 유형 연습**에서 답을 하나씩 고르세요. 채점 셀의 두 숫자를 1~4로 바꾸고 실행한 뒤 **정답과 해설 보기**를 펼쳐 확인하세요.
6. 마지막 연습에서는 직접 코드를 작성하고 아래 채점 셀을 실행하세요. 한 장 요약으로 다시 점검하면 돼요.

라이브러리를 직접 쓰는 예제에서만 `import`를 연습해요. 준비 셀의 도우미나 앞서 만든 객체만 사용하는 예제, 파이썬 기본 연산, 셸 명령에는 `import`를 추가할 필요가 없어요.

선택형은 KOAI 2026 예시문항의 형식을 참고해 각 강의에 맞춰 새로 만든 연습문제예요. 33~35강은 2027 개정 범위의 강화학습을 같은 형식으로 다룹니다.

### 따라치기 편집기

왼쪽은 예제, 오른쪽은 직접 작성하는 코드예요. 두 칸 모두 줄 번호와 구문 강조를 지원해요. **예제와 비교**를 누르면 처음 다른 행을 알려 줘요. 긴 줄을 읽을 때는 **넓게 보기**를 누르세요. 입력창이 예제 아래로 이동하고 두 칸이 화면 너비만큼 넓어져요. 창이 좁으면 자동으로 위아래로 배치돼요.

| 단축키 | 동작 |
|---|---|
| `Enter` | 현재 들여쓰기를 이어 가요. 파이썬에서 `if`, `for`, `def` 등으로 시작하는 줄이 `:`으로 끝나면 한 단계 더 들어가요. |
| `Tab` / `Shift + Tab` | 들여쓰기 / 내어쓰기. 여러 줄을 선택해 한 번에 바꿀 수도 있어요. |
| `Ctrl + /` | 현재 줄이나 선택한 여러 줄에 주석을 붙이거나 지워요. |
| `Ctrl + Enter` | **내 코드 실행**과 같아요. 입력한 `import`문도 확인해요. |
| `Esc` 다음 `Tab` | 입력창에서 다음 컨트롤로 이동해요. |

파이썬에서 여는 괄호나 따옴표를 입력하면 닫는 기호도 생겨요. Mac에서는 `Ctrl` 대신 `⌘`도 쓸 수 있어요. 자바스크립트 출력을 제한하는 환경에서는 기본 입력창과 실행·비교 버튼으로 실습하세요.

## 1부 · 도구 (`part1_tools/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 1강 | NumPy 배열 사고법 (shape, 인덱싱, axis, 브로드캐스팅, 벡터화) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part1_tools/01_numpy.ipynb) |
| 2강 | Pandas로 표 데이터 다루기 (DataFrame 구조, loc/iloc, index 정렬, 결측치, groupby, 모델 입력 만들기) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part1_tools/02_pandas.ipynb) |
| 3강 | Matplotlib과 Seaborn으로 데이터 시각화하기 (Figure/Axes 구조, 그래프 고르기, 학습 곡선, 분포·관계·비교, 히트맵) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part1_tools/03_visualization.ipynb) |
| 4강 | Linux, Jupyter, Git, SSH, GPU: AI 개발 환경 다루기 (경로·파일·권한·grep, 프로세스와 nvidia-smi, 커널과 실행 순서, Git 세 구역과 되돌리기, SSH 키) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part1_tools/04_dev_environment.ipynb) |

## 2부 · 고전 머신러닝 (`part2_classic_ml/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 5강 | 머신러닝 첫걸음 (회귀와 분류, 학습·검증·테스트 분할, 과소·과대적합, scikit-learn 흐름, 데이터 누수, 평가 지표 기초) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/05_ml_basics.ipynb) |
| 6강 | 선형 회귀 (MSE 손실, 식으로 풀기·정규방정식, 경사하강법, 학습률, 특성 스케일링, 계수 해석, 잔차 분석) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/06_linear_regression.ipynb) |
| 7강 | 로지스틱 회귀와 L1/L2 정규화 (시그모이드, 결정 경계, 교차 엔트로피, 경사하강법, 릿지·라쏘, 규제 강도, 소프트맥스) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/07_logistic_regularization.ipynb) |
| 8강 | 평가 지표 (혼동 행렬, 정밀도·재현율·F1, 임계값, PR 곡선·AP, ROC·AUC, 불균형 데이터, macro/micro 평균, 로그 손실) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/08_metrics.ipynb) |
| 9강 | k-최근접 이웃과 결정 트리 (거리와 스케일링, k 선택, 차원의 저주, 지니·엔트로피, 최적 분할, 깊이와 과대적합, 회귀 트리, 특성 중요도) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/09_knn_trees.ipynb) |
| 10강 | 서포트 벡터 머신 (최대 마진, 서포트 벡터, 소프트 마진과 C, 힌지 손실, 경사하강법 구현, 커널 트릭, RBF 커널과 γ) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/10_svm.ipynb) |
| 11강 | 앙상블 (다수결의 조건, 편향과 분산, 부트스트랩·배깅·OOB, 랜덤 포레스트, AdaBoost, 그래디언트 부스팅, 조기 종료, 보팅·스태킹) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/11_ensembles.ipynb) |
| 12강 | 교차 검증, 하이퍼파라미터 튜닝, 전처리 (K-겹·층화·그룹·시계열 분할, 그리드·랜덤 서치, 튜닝 점수의 낙관, 결측치, 범주 인코딩, 스케일링, ColumnTransformer·Pipeline, CV 누수, 피처 엔지니어링) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/12_cv_tuning_preprocessing.ipynb) |
| 13강 | 군집 (비지도 학습, K-평균 구현, 관성과 초기화, 엘보·실루엣, K-평균의 한계, 계층적 군집, DBSCAN, 스펙트럼 군집, 가우시안 혼합, ARI) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/13_clustering.ipynb) |
| 14강 | 차원 축소: PCA, t-SNE, UMAP (분산 최대 방향, 공분산 고유벡터로 구현, 설명된 분산 비율, 압축과 복원, 스케일링 주의, 전처리로 쓰기, t-SNE·UMAP 지도 읽는 법) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part2_classic_ml/14_dimensionality_reduction.ipynb) |

## 3부 · 딥러닝 (`part3_deep_learning/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 15강 | PyTorch 기초 (텐서와 NumPy, dtype·device, 자동 미분, 기울기 누적·no_grad·detach, autograd 선형 회귀, nn.Module·손실·옵티마이저 학습 루프, Dataset·DataLoader 미니배치, 저장과 재현성) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/15_pytorch_basics.ipynb) |
| 16강 | 퍼셉트론·XOR·활성화 함수·손실 함수(로짓, CE)·경사하강법(배치/미니배치/SGD)·첫 MLP | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/16_perceptron_loss_gd.ipynb) |
| 17강 | 계산 그래프·연쇄 법칙·노드별 기울기 패턴·선형층/ReLU/소프트맥스+CE 역전파·NumPy로 MLP 학습·기울기 검사·소실/폭발 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/17_backpropagation.ipynb) |
| 18강 | 데이터 분할·표준화·nn.Module·train/eval 모드·학습 곡선 진단·조기 종료와 최고 모델 저장·디버깅 순서 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/18_mlp_training_loop.ipynb) |
| 19강 | SGD의 약점·모멘텀·RMSProp/Adam·학습률 스케줄·Xavier/He 초기화·배치/층 정규화·드롭아웃·가중치 감쇠(AdamW)·기울기 클리핑 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/19_optim_init_norm_regularization.ipynb) |
| 20강 | 원-핫 vs 임베딩·nn.Embedding과 패딩·마스크 평균/최대 풀링·임베딩+풀링 분류기·코사인 유사도·오토인코더(PCA 비교, 병목, 디노이징, 이상 탐지) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/20_embedding_pooling_autoencoder.ipynb) |
| 21강 | 부드러운 사전 조회(Q·K·V)·스케일드 닷 프로덕트와 √d·셀프/크로스 어텐션·패딩/인과 마스크·멀티헤드·위치 정보·부정어 문제 실험 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/21_attention.ipynb) |
| 22강 | 세 가족(인코더/디코더/인코더-디코더)·Pre-LN 블록(잔차, 층 정규화, FFN)·사인 위치 인코딩·[CLS] 분류·ViT 패치와 토큰·다음 토큰 예측으로 작은 GPT 학습·탐욕/온도/top-k 생성·파라미터 세기 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/22_transformer.ipynb) |
| 23강 | 사전 학습과 전이 학습·특성 추출 vs 일부/전체 파인튜닝·파국적 망각·PEFT 개요·LoRA 직접 구현과 병합·transformers+peft 실전 코드 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part3_deep_learning/23_finetuning_peft_lora.ipynb) |

## 4부 · 컴퓨터 비전 (`part4_vision/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 24강 | 이미지 텐서 (B,C,H,W)·MLP의 한계(픽셀 섞기 실험)·합성곱 직접 구현과 소벨 필터·패딩/스트라이드/출력 크기·채널·풀링과 수용 영역·CNN vs MLP 위치 강건성·필터와 특성 맵 시각화·1×1/깊이별 합성곱 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part4_vision/24_cnn.ipynb) |
| 25강 | CIFAR-10, 채널 정규화, 데이터 증강, 잔차 블록·ResNet, 사전 학습 ResNet18 파인튜닝, TTA·mixup·레이블 스무딩 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part4_vision/25_classification_resnet_augmentation.ipynb) |
| 26강 | 상자 형식·IoU, 분류+상자 회귀 탐지기, NMS, AP·mAP, 사전 학습 Faster R-CNN, U-Net·mIoU, DeepLabV3 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part4_vision/26_detection_segmentation.ipynb) |
| 27강 | 자기 지도 학습 개요, SimCLR·NT-Xent 직접 구현, 선형 탐침, CLIP 손실, 사전 학습 CLIP 제로샷·프롬프트 앙상블·텍스트 검색 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part4_vision/27_self_supervised_clip.ipynb) |
| 28강 | 생성 모델 개요, 2D·DCGAN 학습, 잠재 공간 보간, 디퓨전 앞 과정·잡음 예측·DDPM 샘플링, 분류기 없는 가이던스 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part4_vision/28_gan_diffusion.ipynb) |

## 5부 · 자연어 처리와 오디오 (`part5_nlp_audio/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 29강 | 글자·단어·서브워드, BPE 직접 구현, WordPiece·바이트 BPE·특수 토큰·어텐션 마스크, NSMC TF-IDF 기준선, BERT MLM, 한국어 BERT 파인튜닝 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part5_nlp_audio/29_tokenization_bert.ipynb) |
| 30강 | 퍼플렉서티, 바이그램, RNN·LSTM 글자 언어 모델, 탐욕·빔·온도·top-k·top-p 디코딩, GPT-2 generate, 트랜스포머 Seq2Seq(숫자 한글 읽기), 번역 모델 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part5_nlp_audio/30_language_model_decoding_seq2seq.ipynb) |
| 31강 | LLM 학습 단계, 대화 템플릿, 프롬프트 설계, 제로샷·퓨샷과 로그 확률 분류, 단계적 추론, 문장 임베딩 검색, RAG, JSON 출력 파싱 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part5_nlp_audio/31_llm_usage.ipynb) |
| 32강 | 샘플링·나이퀴스트, 푸리에 변환, STFT 직접 구현, 멜 필터뱅크·로그 멜·MFCC, FSDD 숫자 음성 분류(SVM·CNN), 화자 누수, SpecAugment, Whisper 음성 인식, HuBERT 표현과 풀링 원리 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part5_nlp_audio/32_audio.ipynb) |

## 6부 · 강화 학습 (`part6_rl/`)

| 강의 | 주제 | Colab |
|---|---|---|
| 33강 | 에이전트·환경·보상, Gymnasium API, MDP, 리턴과 할인, V·Q와 벨만 방정식, 정책 평가·가치 반복·정책 반복(FrozenLake), 밴딧 ε-탐욕·UCB | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part6_rl/33_rl_basics.ipynb) |
| 34강 | TD 학습, Q-learning(FrozenLake), SARSA vs Q-learning(절벽 걷기), DQN(리플레이 버퍼·타깃 네트워크, CartPole), Double DQN | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part6_rl/34_q_learning_dqn.ipynb) |
| 35강 | 정책 기반 방법, 로그 미분 트릭과 정책 경사, REINFORCE(CartPole), 베이스라인과 분산, 액터-크리틱·PPO 개요 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gmb9817/AI-/blob/main/part6_rl/35_reinforce_policy_gradient.ipynb) |
