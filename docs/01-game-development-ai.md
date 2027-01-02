# 게임 개발과 AI

## 1. 개발자들은 실제로 얼마나 쓰나 (GDC 조사)

| 조사 | 응답자 | AI 사용률 | 업계에 해롭다는 응답 |
|---|---|---|---|
| GDC 2026 게임 산업 현황 보고서 (2026.1) | 2,300여 명 | 36% (스튜디오 근무자는 30%) | 50% 이상 (2년 전 18%) |
| GDC 후속 조사 (2026.11) | 2,600여 명 (63% 미국 거주) | **40%** | **55%** |

- 쓰는 용도: 자료 조사·아이디어 구상이 가장 많고, 코드 생성은 AI 사용자의 절반 정도, 게임 시제품 제작 37%
- 게임 속 그림·소리 같은 **최종 결과물**에 AI를 쓴 스튜디오는 이용자 반발로 계획을 바꾸는 경우가 많았습니다.
- 엔진 점유: 언리얼 42%, 유니티 30%
- 개발자 83%가 3년 안에 AI가 팀 규모와 역할을 바꿀 것으로 예상했습니다.
- 국내: 한국콘텐츠진흥원 종사자 조사(3,000명)에서 **88.2%**가 업무에 AI 사용(지난해 72%), 73.1%가 생산성 향상 응답 (시사저널e, 2026.12.22)
- 2026년 스팀 출시작 34,823개 중 43.7%가 생성형 AI 사용을 표시 (같은 기사)
- 넥슨은 스팀 게임 172개의 AI 관련 이용평 7만 6,025건을 분석한 결과와 18개 항목 진단 도구를 GDC 2027(2027.3.4)에서 발표할 예정입니다(2026.12.28 보도).

## 2. 국내 사례: 게임 그림 규격 벤치마크 (앵커노드 × 업스테이지)

| 항목 | 내용 |
|---|---|
| 목적 | AI가 그림을 '예쁘게' 그리는지가 아니라, **게임에 바로 쓸 수 있는 규격**(크기, 기준점, 투명 처리, 엔진 설정값)을 이해하고 검수하는지 측정 |
| 역할 분담 | 앵커노드: 규격 정의·문제·정답 설계 / 업스테이지: 솔라 모델·API·벤치마크 설계 지원 |
| 사전 검증 | '솔라 프로 4'가 유니티 에셋 설정 파일을 분석해 규격 규칙 목록 작성 |
| 배경 사업 | 서울경제진흥원(SBA) 'DIP-Spot 오픈이노베이션 in 동작' 협업과제 |
| 공개 결과물 (2026.12) | 새로 그린 게임 그림 254장, 문제 92개(+예시 6개), 자동 채점기. 코드 Apache-2.0, 데이터 CC BY 4.0. 오노마AI가 결과 재현 |

**시사점**: "AI가 현장 규칙을 지키는가"를 재는 문제집은 다른 분야(도서관 목록 규칙, 공문서 규정)에도 그대로 응용할 수 있습니다.

### 앵커노드의 게임 AI 도구 'GameAIfy(게미파이)'

- 넥슨·네오위즈·엔씨소프트 출신 경력자들이 세운 회사
- 캐릭터의 복식·화풍을 유지하면서 게임 엔진에 바로 넣을 수 있는 에셋 생성
- 캐릭터 한 장으로 표정 변화, 걷기 동작 등 애니메이션 생성

## 3. AI가 직접 게임을 만드는 흐름

- Claude Fable 5 출시 때 연구자들이 프롬프트 하나로 플레이 가능한 게임을 만드는 시연이 소개됐습니다.
- GDC 2026 Google 부스에서는 Gemini로 만든 게임을 체험할 수 있었습니다.
- OpenAI는 GPT-Ada로 2주 만에 만든 게임 'CRITTERZ'와 'Bite Size Town'을 연구 미리보기로 소개했습니다(2026.12.21, 자체 발표).
- OpenAI는 GPT-Ada로 만든 약 2분짜리 3D 애니메이션도 공개했습니다(2026.12.23, 자체 발표). 코드와 3D 도구로 만들어 캐릭터·배경·카메라를 따로 고칠 수 있습니다.
- AI 사용 범위를 밝힌 1인 개발 게임 '디필레이드'가 스팀 매출 1위에 올랐습니다(2026.12).
- 반대로 생성형 AI로 인디 게임을 짧은 시간에 베끼는 일도 논란입니다. 'SPGP 슈퍼 폴리곤 그랑프리' 개발자는 약 20분 만에 만든 복제 게임이 공개되자 정식판 출시 뒤 개발을 그만두겠다고 밝혔습니다(2026.12.21, 개발자 설명 기준).
- [전망] 에픽게임즈 팀 스위니 대표는 2027년 감원이 AI 전환에 실패한 회사에 몰릴 것이라고 주장했습니다(2026.12.22 보도).
- 패러독스는 직원의 생성형 AI 사용을 회사 방침으로 의무화했습니다(2026.12.18 보도). 12월 초에는 '크루세이더 킹즈 3' 확장팩에 쓴 AI 문구의 품질 문제로 책임자가 사과했습니다.
- 캡콤 사장은 창작을 AI로 대신할 뜻이 없고 오류 점검·시험 플레이 같은 업무에 쓰겠다고 밝혔습니다(2026.12.24 보도).
- 스팀 영어 이용평 508,192건 분석에서 생성형 AI 표시 게임의 추천율은 68.4%로, 절차적 생성 게임(86.3%)보다 낮았습니다(노스이스턴대 연구, 2026.12.24 보도).
- NVIDIA의 StreamRender-H3 연구(2026.12.23)는 규칙과 물리는 코드가, 화면은 영상 생성 모델이 맡습니다. GB200 8개로 경주 장면 하나만 시험한 단계입니다.
- [전망] AI 코딩 도구로 1인이 약 1년 만에 만든 '슬롯 바운드'가 스팀에서 1주일에 20만 장 넘게 팔렸습니다. 2027년에는 중소 게임사 제작비 10% 세액공제가 시작되고 인디게임 예산이 138억 원으로 늘어납니다(지디넷코리아, 2026.12.25 보도).
- 월드 모델(Genie 4)은 게임 엔진 없이 실시간으로 게임 같은 세계를 그립니다. → [02-world-models.md](02-world-models.md)
- 2026년 스팀 신작은 3만 5,000개를 넘었고, 레딧 이용자 집계로 약 40%가 AI 사용을 표시했습니다(2025년 24%, 2024년 13.2%. 2026.12.27 보도, 공식 수치 아님).
- 12월 1~30일 스팀 신작 4,704개 중 59.2%가 생성형 AI 사용을 표시했습니다. SteamDB 월별 집계로는 1월 28.9%에서 12월 59.5%로 늘었습니다(2026.12.31 민간 조사, 개발사 자진 표시 기준).
- 넥슨·넷마블·엔씨·크래프톤이 AI 전문가를 경영진에 앞세우고 전담 조직을 다시 짜고 있습니다(2026.12.28 보도).
- 경기콘텐츠진흥원이 중소 게임사 4곳의 AI 활용 과정을 담은 가이드북 4종을 공개했습니다(2026.12.28). 몽가는 3D 모델 439개 중 364개를 AI 도구로 만들었습니다.
- 시연판을 낸 뒤 복제작이 나올까 걱정해 스팀 시연판을 내리거나 취소하는 인디 개발사가 나왔습니다(2026.12.28, 게임메카 보도).
- 인디 개발사의 'Neushade' 엔진은 가중치 약 1만 개짜리 신경망으로 빛을 계산합니다. RTX 4070에서 초당 60장면은 개발자 주장입니다(2026.12.25 보도).
- AI 사용 공개를 둘러싼 논란: 'Marbles on Stream'은 AI 그림 사용을 뒤늦게 밝힌 뒤 최근 이용평이 '압도적으로 부정적'이 됐고(2026.12.29), '테이블탑 시뮬레이터' 개발사는 코드에만 AI를 쓴다고 해명했습니다(2026.12.28 보도).
- '드로우 어 라이'는 AI 복제를 막으려고 스팀(2027.1.14 예정)보다 로블록스에 공식판을 먼저 냈습니다(2026.12.29 보도).
- 베인앤드컴퍼니 조사에서 AI 콘텐츠를 거부하는 미국 소비자가 27%에서 38%로 늘었습니다. 모바일 게임 이용자는 27%, 콘솔은 31%로 낮은 편입니다(2026.12.27 보도).
- 콘진원 2026 게임이용자 조사(4,931명): AI로 만든 게임에 긍정 31.6%, 부정 13.9%, 별로 신경 쓰지 않음 54.5%(2026.12.28 발표, 헤럴드경제 보도).
- 콘진원 해외 이용자 조사(1만 명, 2026.7.14~8.21): AI가 게임을 더 좋게 할 것 56.8%, 부정적 영향 13.8%(2026.12.30 보도).
- 포켓페어 배급 책임자는 스팀이 생성형 AI 게임을 받되 AI 표시와 거르기 기능을 강화해야 한다고 말했습니다(2026.12.30 보도). 포켓페어 배급 부문은 그런 게임을 지원하지 않습니다.
- 팀 스위니 대표는 AI가 기존 게임 개발을 대신할 수준이 됐고 적응할 시간은 몇 달뿐이라고 주장했습니다(2026.12.30 X 게시). 에픽은 블루프린트 2만여 개를 코드로 바꾸는 시제품 실험을 했습니다.
- 12월 28~30일 스팀 신작의 약 69%가 AI 사용을 표시했다는 코타쿠 조사가 나왔습니다. 밸브는 출품 급증으로 2027년 2월 '스팀 넥스트 페스트'를 취소했습니다(2027.1.1 보도).
- 스트리머 아스몬골드가 상금 10만 달러 규모의 'AI 게임 잼'을 엽니다. 제작 기간은 2027.1.1~28이고 쓴 AI 도구를 모두 밝혀야 합니다(2026.12.30 발표, 규정은 초안).
- [전망] Xbox 아샤 샤르마 대표는 2027년에 게임 만들기 장벽이 더 빨리 낮아지지만, 이용자가 게임을 찾는 구조는 이미 무너지고 있다고 주장했습니다(2027.1.1 X 게시, 근거 수치는 없음).
- 2026년 스팀 신작은 3만 6,144개로 2025년보다 약 71% 늘었습니다. 4분기 신작 1만 4,847개의 약 55%가 생성형 AI 사용을 표시했습니다(SteamDB 집계, 2027.1.1 게임메카 보도). 번역에만 쓴 게임도 포함됩니다.
- 2027년 출시 예정 스팀 게임 205개 중 AI 사용을 표시한 것은 44개(21%)입니다(2027.1.2 확인, AI Play Chart). 대형 기대작은 대부분 표시가 없지만, 개발사 자기 신고라 AI를 안 썼다는 뜻은 아닙니다.

## 4. 직접 만들어 보고 싶다면 (오픈소스 도구)

| 용도 | 도구 |
|---|---|
| 게임 엔진 | Godot(완전 무료 오픈소스), Phaser(웹브라우저용) |
| 도트 그림 | Piskel, LibreSprite |
| 캐릭터 이미지 생성 | ComfyUI + 공개 이미지 모델 (같은 캐릭터 유지에는 LoRA 학습) |
| 3D 모델 채색 | GameAsset-Tex-4B (2026.12.23, 가중치 Apache 2.0, 그래픽 메모리 약 12GB) |
| 가장 쉬운 길 | AI 코딩 도구에 캐릭터 그림을 주고 간단한 웹게임 제작 요청 |

주의: 캐릭터 저작권 소재, 이미지 모델의 상업 이용 조건을 먼저 확인하세요.

## 출처

- GDC, 2026 State of the Game Industry: https://gdconf.com/article/gdc-2026-state-of-the-game-industry-reveals-impact-of-layoffs-generative-ai-and-more/
- GamesRadar, GDC 2026.11 조사: https://www.gamesradar.com/games/more-game-devs-are-using-gen-ai-compared-to-last-year-but-survey-finds-most-still-think-it-has-a-negative-impact-on-the-industry/
- TweakTown, GDC 조사: https://www.tweaktown.com/news/114686/nearly-half-of-game-developers-now-use-generative-ai-even-though-most-arent-happy-about-it/index.html
- Game Developer, 용도 분석: https://www.gamedeveloper.com/production/genai-using-developers-say-they-mostly-use-it-for-research-and-brainstorming-
- 지디넷코리아, 앵커노드·업스테이지 벤치마크 (2026.10.20): https://zdnet.co.kr/view?no=20261020110837
- 지디넷코리아/다음, 앵커노드 GameAIfy: https://v.daum.net/v/20260506173015935
- 게임동아/다음, 게미파이 체험기: https://v.daum.net/v/y1BpxjJ6v3?f=p
- CNET/AOL, GDC 2026 현장: https://www.aol.com/articles/generative-ai-gaming-facing-pushback-120100355.html
- Outlook Respawn, Fable 5 게임 생성: https://respawn.outlookindia.com/pop-culture/pop-culture-news/claude-fable-5-brings-mythos-ai-to-public-users
- 벤치마크 공개 소식: 유튜브 쇼츠 @hunkims (2026.12.17 화면 기준)
- 시사저널e, 2026 게임산업 결산 (2026.12.22): https://www.sisajournal-e.com/news/articleView.html?idxno=425933
- OpenAI, GPT-Ada 게임 제작 (2026.12.21): https://openai.com/index/next-generation-game-development/
- 인벤, 디필레이드 (2026.12.16): https://www.inven.co.kr/webzine/news/?news=324628
- Kotaku, [전망] 팀 스위니 에픽게임즈 대표, 2027년 게임업계 감원은 AI 전환에 실패한 회사에 몰릴 것 (2026.12.22): https://kotaku.com/tim-sweeney-whose-ai-forward-company-saw-severe-layoffs-in-2026-warns-developers-of-severe-layoffs-if-they-dont-use-ai-in-2027-2001012383
- 게임메카, 5년 만든 인디 레이싱 게임, 생성형 AI로 20분 만에 복제돼 — 개발자 개발 중단 선언 (2026.12.21): https://www.gamemeca.com/en/view.php?gid=1786046
- GodisaGeek, 패러독스, 직원의 생성형 AI 사용 의무화 — 게임 매체 보도 (2026.12.18): https://godisageek.com/2026/12/mandatory-ai-use-workplace-paradox/
- Beebom (교도통신 인터뷰 인용), 캡콤 사장 "창작을 AI로 대신할 뜻 없다" — 오류 점검·시험 플레이에만 활용 (2026.12.24): https://beebom.com/capcom-draws-line-on-ai-use-video-game/
- 인벤 글로벌, 스팀 이용평 50만 건 분석 — 생성형 AI 표시 게임의 추천율 68.4%, 절차적 생성 게임은 86.3% (2026.12.24): https://invenglobal.com/articles/30476/lazy-and-soulless-northeastern-study-finds-steam-players-recommend-generative-ai-games-less
- AI타임스, OpenAI, GPT-Ada로 만든 약 2분짜리 '편집 가능한' 3D 애니메이션 공개 (2026.12.23): https://www.aitimes.com/news/articleView.html?idxno=218848
- Senrama, StreamRender-H3 (2026.12.23): https://senrama.com/articles/news/streamrender-h3-nvidia-code-game-engine-streaming-video-renderer/
- Senrama, GameAsset-Tex-4B (2026.12.23): https://senrama.com/articles/news/gameasset-tex-4b-open-commercial-3d-texturing-12gb-gpu/
- 지디넷코리아, 2027년 게임업계 전망 (2026.12.25): https://zdnet.co.kr/view/?no=20261223161012
- TheGamer, 2026년 스팀 신작과 AI 표시 (2026.12.27): https://thegamer.com/steam-5-minute-verification-new-devs-2027-even-more-ai-slop
- 이투데이(서플 게재), 게임사 AI 조직 재편 (2026.12.28): https://supple.kr/news/cmy6cdpzs0akuz2y9vbezke5e
- 인벤, 경기콘텐츠진흥원 게임 개발 AI 가이드북 (2026.12.28): https://www.inven.co.kr/webzine/news/?news=324979
- 게임메카, 시연판 복제 우려 (2026.12.28): https://www.gamemeca.com/en/view.php?gid=1786457
- Wccftech, Neushade 엔진 (2026.12.25): https://wccftech.com/indie-dev-showcases-real-time-neural-path-tracing-at-60-fps-on-an-rtx-4070-using-tiny-neural-networks/
- 게임메카, 'Marbles on Stream' AI 사용 공개 (2026.12.29): https://www.gamemeca.com/view.php?gid=1786540
- 게임메카, '드로우 어 라이' 로블록스 선공개 (2026.12.29): https://www.gamemeca.com/view.php?gid=1786525
- PC Gamer, 테이블탑 시뮬레이터 AI 입장문 (2026.12.28): https://www.pcgamer.com/gaming-industry/game-development/tabletop-simulator-dev-uses-ai-assisted-programming-but-denies-use-of-ai-generated-art-following-community-suspicions/
- GAMINGbible, AI 콘텐츠 거부감 조사 (2026.12.27): https://www.gamingbible.com/news/study-reveals-ai-generated-games-resistance-834696-20261227
- 헤럴드경제, 콘진원 게임이용자 조사 (2026.12.29): https://biz.heraldcorp.com/article/10982611
- 아주프레스, 게임사와 AI 복제·해외 이용자 조사 (2026.12.30): https://www.ajupress.com/view/20261230134219020
- Zero1Gaming, 포켓페어의 스팀 AI 표시 의견 (2026.12.30): https://zero1gaming.io/news/pocketpair-publishing-lead-steam-ai-disclosures-ban
- 인벤, 팀 스위니의 AI 개발 발언 (2026.12.31): https://www.inven.co.kr/webzine/news/?news=325064
- Pasquale Pillitteri, 12월 스팀 AI 표시 조사 (2026.12.31): https://pasqualepillitteri.it/en/news/50966/steam-ai-games-record-december
- 지디넷코리아, 연말 스팀 신작 AI 표시와 넥스트 페스트 취소 (2027.1.1): https://zdnet.co.kr/view/?no=20270101062140
- Inven Global, 아스몬골드 AI 게임 잼 (2026.12.30): https://www.invenglobal.com/articles/30668/think-you-can-make-a-better-game-than-concord-asmongold-launches-100000-ai-game-jam
- WindowsForum, Xbox 대표의 2027년 전망 (2027.1.1): https://windowsforum.com/news/xbox-ceo-asha-sharma-predicts-easier-game-creation-in-2027-as-ai-fuels-discovery-challenges.459487/
- 게임메카, 2026년 스팀 신작과 AI 표시 (2027.1.1): https://www.gamemeca.com/en/view.php?gid=1786797
- Geekiki, 2027년 스팀 게임 AI 표시 (2027.1.2): https://geekiki.com/blog/so-21-dos-jogos-de-2027-na-steam-declaram-ia-e-os-grandes-quase-nao-declaram?lang=en
- 인벤 글로벌, 넥슨 GDC 2027 발표 예고 (2026.12.28): https://www.invenglobal.com/articles/30525/nexon-brings-game-ai-findings-from-76025-reviews-to-gdc-2027

## 업데이트 기록

- 2026-12-18: 최초 작성
- 2026-12-22: 국내 종사자 AI 사용률, GPT-Ada 제작 게임, 디필레이드 추가
- 2026-12-23: AI 복제 게임 논란, 팀 스위니 전망 추가
- 2026-12-24: 패러독스의 AI 사용 의무화 추가
- 2026-12-25: 캡콤의 AI 활용 방침, 스팀 이용평 연구 추가 / 오후: GPT-Ada 편집 가능 애니메이션 추가
- 2026-12-26: StreamRender-H3, GameAsset-Tex-4B 추가
- 2026-12-27: 2027년 국내 게임업계 전망 추가
- 2026-12-28: 스팀 신작 AI 표시 비율, 국내 게임사 AI 조직 재편 추가
- 2026-12-29: 경기콘텐츠진흥원 가이드북, 시연판 복제 우려, Neushade 엔진 추가 / 오후: AI 사용 공개 논란, 로블록스 선출시, 소비자 거부감 조사 추가
- 2026-12-30: 콘진원 게임이용자 조사 추가 / 오후: 콘진원 해외 이용자 조사, 포켓페어 의견 추가
- 2027-01-01: 팀 스위니 발언 추가 / 오전: 12월 스팀 AI 표시 비율 추가 / 오후: 연말 스팀 신작 조사와 넥스트 페스트 취소, AI 게임 잼 추가
- 2027-01-02: Xbox 대표 2027년 전망 추가 / 오전: 2026년 스팀 신작 연간 집계 추가 / 오후: 넥슨 이용평 분석 발표 예고 추가 / 밤: 2027년 출시 예정작 AI 표시 비율 추가
