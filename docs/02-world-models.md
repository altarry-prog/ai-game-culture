# 월드 모델: 엔진 없이 그리는 상호작용 세계

## 1. Genie 계보 (Google DeepMind)

| 판 | 시점 | 특징 |
|---|---|---|
| Genie | 2024.2 | 110억 매개변수, 2D 환경, 초당 1장면 |
| Genie 2 | 2024.12 | 3D 환경 생성 |
| Genie 3 | 2025.8 | 720p, 실시간 상호작용 |
| Project Genie | 2026.1.29 | Genie 3을 AI Ultra 구독자용 웹으로 공개 (체험 60초 제한) |
| **Genie 4** | **2026.10.27** | 연구 미리보기. 신뢰 시험자 대상 |

## 2. Genie 4에서 새로워진 점

- **소리를 함께 생성**: 배경음, 음악, 대사를 장면과 동시에 만듭니다(Genie 시리즈 최초).
- **말을 거는 등장인물**: 가상 인물이 사용자의 입력이나 세계 속 사건에 반응해 대화합니다.
- **실행 중 글로 장면 바꾸기**: 돌아다니는 도중 문장을 입력하면 세계가 바뀝니다.
- **연속성**: 장면이 약 2분 동안 일관되게 유지됩니다(Genie 3의 두 배).
- 사진처럼 사실적인 표현, 1인칭 시점, Gemini와의 결합 강화
- Project Genie에는 Google 스트리트뷰 데이터를 접목한 사실적 거리 환경도 들어갔습니다.

### 어떻게 다른가

영상 생성 모델은 완성된 영상을 보여 주지만, 월드 모델은 **사용자가 키를 누를 때마다 다음 장면을 새로 예측해 그립니다.** 밑에 게임 엔진도, 레벨 파일도, 3D 모델도 없습니다.

### Google이 제시한 쓰임

- 영화 사전 시각화(촬영 전 장면 구상)
- 게임 아이디어 시제품
- 로봇 훈련용 가상 환경 (발표 때 휴머노이드가 가상 공간에서 보드게임 과제를 계획·검증한 뒤 현실에서 수행하는 시연)

### 반응

- 발표 직후 게임 회사 주가가 흔들렸습니다(Bloomberg).
- 다만 Google은 게임 엔진을 대체한다고 말하지 않았고, 가격·성능 지표도 공개하지 않았습니다.

### 다른 갈래: 3D 파일을 남기는 모델

- World Labs **Martel** (2026.12.21, 연구 공개): 이미지 한 장으로 유지되는 3D 세계를 만들어 가우시안 스플랫·메시로 출력합니다. 10미터 구역 하나에 약 1분(회사 발표).
- 텐센트 **HY World 3** (2026.12.21): 글·사진으로 3D 장면을 만들고, AI 에이전트가 부품별로 나눠 물건을 바꿉니다. 공개 가중치는 확인되지 않았습니다.
- **TerraWeld** (2026.12.29 소개, 연구): AI가 만든 파노라마 12장을 맞추고 고쳐 하나의 3D 가우시안 장면으로 합칩니다. RTX 4090 한 장에서 장면당 약 317초가 걸립니다(논문 기준).

### 다른 갈래: 조종할 수 있는 세계

- 바이트댄스 **SeedWorld 1.0 Preview** (2026.12.29 정식 공개): 이미지·영상·스케치·3D 형태로 세계를 만들고 카메라 경로와 물리를 조종합니다. 초대받은 기업만 쓸 수 있고, 성능은 회사 발표 기준입니다.

## 3. 영상 생성과의 관계

→ [01-core-tech/04-multimodal-video.md](https://github.com/altarry-prog/ai-core-tech/blob/main/docs/04-multimodal-video.md)

- 영상 생성 쪽에서는 Sand AI의 MAGI-2.5(2026.12.28)가 참고 이미지·영상·소리를 70개까지 받아 1080p 영상을 최대 30초 만듭니다. Higgsfield에서만 쓸 수 있고 독립 평가는 아직 없습니다.

## 4. 도서관·문화 프로그램 아이디어 (제안)

- 고전 문학 속 장소를 걸어 보는 체험형 독서 프로그램 (저작권이 끝난 작품)
- 지역의 옛 거리를 재구성해 보는 지역사 탐방 (AI 재구성임을 분명히 표시)
- "AI가 만든 세계는 어디까지 믿을 수 있나" 토론 수업

## 출처

- Google, Introducing Genie 4: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/introducing-genie-4/
- Google DeepMind, Genie 4: https://deepmind.google/blog/genie-4-a-new-generation-of-world-simulation/
- Wikipedia, Genie (world model): https://en.wikipedia.org/wiki/Genie_(world_model)
- Bloomberg Government, 게임주 영향: https://news.bgov.com/artificial-intelligence/google-upgrades-ai-world-model-that-rattled-video-game-stocks
- Tech Insider, 확인된 사실 정리: https://tech-insider.org/google-genie-4-world-model-real-time-gaming-2026/
- Emergent Mind, Genie 4 해설: https://www.emergentmind.com/genie-4
- Winzheng, 연속성·로봇 시연: https://www.winzheng.com/en/article/google-deepmind-genie-4-world-model-native-audio-realtime
- Let's Data Science (The Verge 인용): https://letsdatascience.com/news/google-announces-genie-4-world-model-with-audio-and-real-tim-63c42848
- World Labs, World Labs, 사진 한 장으로 3D 세계를 만드는 'Martel' 연구 공개 (2026.12.21): https://worldlabs.ai/blog/martel
- Senrama, 텐센트 HY World 3 (2026.12.21): https://senrama.com/articles/news/tencent-hy-world-3-editable-3d-worlds-agent-composer/
- AI Weekly, TerraWeld (2026.12.29): https://aiweekly.co/alerts/terraweld-builds-3d-gaussian-scenes-from-sparse-panoramas
- Higgsfield, MAGI-2.5 소개 (2026.12.28): https://higgsfield.ai/blog/magi-2-5-on-higgsfield
- Pandaily, 바이트댄스 SeedWorld (2026.12.30): https://pandaily.com/bytedance-seed-seedworld-world-model-programmable-control-launch

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-23: World Labs Martel 추가
- 2026-12-26: 텐센트 HY World 3 추가
- 2026-12-30: TerraWeld 추가
- 2026-12-31: MAGI-2.5 추가
- 2027-01-01: SeedWorld 추가
