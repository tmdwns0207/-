# 「할머니의 첫 쇼츠」 Google Flow / Gemini 프롬프트 모음

- 공모전: 세종사이버대학교 유튜버학과 #AI숏폼 공모전 (접수 2026.12.07 ~ 12.21)
- 형식: 유튜브 쇼츠, 세로 9:16, 약 40초 (클립 6개)
- 도구: **Gemini(이미지 생성)** → 캐릭터·키프레임 / **Google Flow(Veo 3.1)** → 영상 클립
- 프롬프트는 영어로 쓰고, 대사만 한국어로 따옴표 안에 넣었습니다 (Veo는 영어 지시를 더 정확히 따릅니다).

---

## 0. 공통 규칙 (모든 프롬프트에 적용)

**스타일 문구 (매번 끝에 붙여넣기)**
```
Photorealistic, cinematic, warm tungsten evening light, soft shadows, shallow depth of field, 35mm film look, gentle film grain, vertical 9:16 composition, no text, no subtitles, no watermark, no logos.
```

**주의**
1. **화면 속 글자는 AI로 만들지 마세요.** 한글 자막, 알림창, 댓글, 구독자 수는 AI가 깨지게 그립니다. 편집할 때 캡컷·Canva로 직접 얹으세요.
2. **캐릭터 이미지를 먼저 확정하세요.** 이후 모든 클립에 같은 이미지를 참조로 넣어야 얼굴이 유지됩니다.
3. **움직임은 작게.** "slow", "subtle", "gentle"을 넣으면 얼굴이 덜 무너집니다.
4. **Flow 화면비**는 생성 전에 세로(9:16)로 바꿨는지 꼭 확인하세요. 세로 옵션이 없다면 가로로 만든 뒤 편집에서 잘라야 하므로, 인물을 화면 중앙에 두는 문구(`subject centered`)를 유지하세요.

---

## 1단계: 캐릭터·배경 이미지 (Gemini 앱에서 이미지 생성)

### 1-1. 할머니 캐릭터 시트
```
Character reference sheet of a 72-year-old Korean grandmother. Short permed silver-gray hair, round gentle face with deep smile lines, small warm eyes, slightly stooped posture. Wearing a beige hand-knitted cardigan over a faded floral blouse, small jade ring on her right hand. Three views side by side on a plain light background: front view, three-quarter view, side profile. Neutral soft studio lighting, photorealistic, highly detailed skin texture, no text, no watermark.
```
→ 마음에 드는 결과가 나올 때까지 다시 생성한 뒤, **정면 얼굴 이미지를 따로 저장**하세요 (`grandma_ref.png`).

### 1-2. 손녀 캐릭터 시트
```
Character reference sheet of a 25-year-old Korean woman, the granddaughter. Shoulder-length straight black hair, natural light makeup, kind eyes that resemble her grandmother's. Wearing an oversized light gray hoodie. Three views side by side on a plain light background: front view, three-quarter view, side profile. Soft studio lighting, photorealistic, no text, no watermark.
```
→ `granddaughter_ref.png`로 저장.

### 1-3. 배경: 시골집 부엌
```
Interior of an old rural Korean house kitchen at evening. Small wooden dining table with a single bowl of rice, kimchi and soup, one chair. An old cream-colored refrigerator covered with fridge magnets and one printed photo of a smiling young woman. Warm hanging bulb light, wooden cabinets, a window showing dark blue dusk outside. Quiet and slightly lonely mood. Photorealistic, cinematic, vertical 9:16, no people, no text, no watermark.
```
→ `kitchen_ref.png`로 저장.

---

## 2단계: 영상 클립 (Google Flow → Veo 3.1)

Flow에서 **"Ingredients to Video"(재료로 영상 만들기)**를 고르고 캐릭터·배경 이미지를 넣은 뒤 아래 프롬프트를 붙여넣으세요.
얼굴이 계속 흔들리면, Gemini로 해당 장면의 첫 프레임 이미지를 먼저 만들고 **"Frames to Video"(프레임으로 영상 만들기)**로 바꾸면 더 안정적입니다.

> 각 클립은 2~4번씩 생성해서 가장 좋은 것을 고르세요. 클립이 8초보다 길게 나오면 편집에서 필요한 길이만 쓰면 됩니다.

### 클립 1 — 훅 (0~6초) | 참조: grandma_ref, kitchen_ref
```
Close-up of the Korean grandmother sitting at the kitchen table, holding a smartphone upside down with both hands, squinting at it in confusion. She slowly tilts her head, turns the phone the right way up, and lets out a small embarrassed laugh. Static camera, slight slow push-in. Warm evening light.
Audio: quiet kitchen ambience, a clock ticking softly, her small chuckle. No music.
```
→ 편집 자막: **"72세 할머니가 유튜버가 된 이유"** (화면 상단에 크게)

### 클립 2 — 외로운 저녁 (6~14초) | 참조: grandma_ref, kitchen_ref
```
Medium-wide shot. The grandmother eats dinner alone at the small wooden table with one bowl of rice. She pauses, puts her spoon down, and looks over at the refrigerator. Slow cut-in feeling: camera gently pans toward the printed photo of a smiling young woman on the fridge door. Lonely, quiet mood, warm hanging bulb light.
Audio: soft spoon clink, distant crickets outside. The grandmother murmurs gently in Korean with a soft Gyeongsang-do accent: "서울 간 우리 강아지… 김치는 챙겨 묵나."
```
→ 대사가 어색하게 나오면 Audio 부분을 지우고 `No dialogue`로 생성한 뒤, 3단계의 AI 음성으로 대체하세요.

### 클립 3 — AI에게 부탁하기 (14~22초) | 참조: grandma_ref, kitchen_ref
```
Close-up from a slightly low angle. The grandmother holds the smartphone near her face and speaks to it shyly, like talking to a person. As she speaks, a soft golden-white light glows up from the phone screen and illuminates her face; tiny floating particles of light drift upward. Her expression changes from shy to amazed, eyes widening, mouth slightly open. Slow push-in. Magical but realistic.
Audio: she says softly in Korean: "내 김치 담그는 거… 영상으로 좀 만들어 줄 수 있나?" then a gentle shimmering chime sound.
```

### 클립 4 — 업로드, 그리고 기다림 (22~28초) | 참조: grandma_ref, kitchen_ref
```
The grandmother carefully taps the phone screen once with her index finger, then sets the phone on the table and stares at it, waiting. Time-lapse feeling: the window behind her shifts from dusk to deep night, the light becomes dimmer and bluer. Finally her head slowly nods as she dozes off sitting at the table, the phone still in front of her. Static wide shot.
Audio: clock ticking, quiet night ambience. No dialogue.
```
→ 편집 자막: **"조회수 0… 밤새 기다렸다"**

### 클립 5 — 알림 (28~34초) | 참조: grandma_ref, kitchen_ref
```
Pale blue early-dawn light through the window. The grandmother is asleep with her head resting on her arm on the table. The smartphone next to her suddenly lights up and vibrates. She startles awake, blinks, quickly grabs the phone with both hands and brings it close to her eyes. Close-up, handheld subtle movement.
Audio: a bright phone notification "ding", phone vibration buzz, her small surprised gasp.
```
→ 편집: 폰 화면 위에 **"구독자 1명"** 알림을 캡컷으로 합성

### 클립 6 — 반전과 엔딩 (34~42초) | 참조: grandma_ref
```
Extreme close-up of the grandmother's face lit by the phone screen at dawn. Her eyes fill with tears as she reads; her lips tremble, and then a big warm smile spreads across her face. A single tear rolls down her cheek. Morning sunlight slowly starts to fill the room, turning everything warm and golden. Very slow push-in.
Audio: soft emotional piano note begins, morning birds chirping. No dialogue.
```

### 인서트 — 손녀 (반전 컷, 2~3초) | 참조: granddaughter_ref
클립 5와 6 사이에 넣는 컷입니다. 손녀가 서울의 원룸에서 폰으로 할머니 영상을 보며 웃다가 우는 모습입니다.
```
A small Seoul studio apartment at night, city lights through the window. The young Korean woman sits on her bed in a gray hoodie, watching a video on her phone. She smiles, then covers her mouth as her eyes become teary. She starts typing on the phone. Medium close-up, warm phone glow on her face.
Audio: faint city ambience. No dialogue.
```
→ 편집: 손녀 프로필 + 댓글 화면 합성 — **"할머니 김치 먹고 싶어요 🥹 이번 주말에 갈게요"**

---

## 3단계: 음성·음악 (Flow 오디오가 부족할 때)

- **할머니 내레이션**: 클로바더빙, ElevenLabs 같은 TTS에서 "노년 여성, 따뜻함, 느린 속도"를 선택하세요.
  - 대사 1: "서울 간 우리 강아지… 김치는 챙겨 묵나."
  - 대사 2: "내 김치 담그는 거… 영상으로 좀 만들어 줄 수 있나?"
- **배경음악**: 잔잔한 피아노 곡을 씁니다. 상업적 이용이 허용된 AI 음악이나 유튜브 오디오 라이브러리(무료 음원)를 쓰세요. 트렌드 음원은 피하세요.

---

## 4단계: 편집 (캡컷 기준)

1. 새 프로젝트를 **9:16, 1080×1920, 30fps**로 만듭니다.
2. 클립 1→2→3→4→5→인서트→6 순서로 배치하고, 총 길이를 40초 안팎으로 맞춥니다.
3. 자막을 넣습니다. 굵은 고딕체로 크게, 화면 위쪽 1/3 지점에 둡니다. 하단과 우측은 쇼츠 버튼에 가려지니 피하세요.
4. 폰 화면 UI(알림, 구독자 1명, 손녀 댓글)는 Canva로 이미지를 만들어 얹습니다.
5. 엔딩 카드(2~3초): **"누구나, AI로, 마음을 전할 수 있다"** + `#AI숏폼`
6. 음량을 조절합니다. 대사가 잘 들리도록 BGM을 -18 ~ -20dB 정도로 낮추세요.

---

## 5단계: 업로드·접수 체크리스트

- [ ] 유튜브 쇼츠 업로드 (**12/7 이후**, 완성본을 새로 업로드)
- [ ] 업로드 화면에서 "변경되거나 합성된 콘텐츠" 항목을 **예**로 체크 (실사 AI 인물이 나오므로)
- [ ] 제목 예: `72세 할머니가 AI로 첫 쇼츠를 올렸더니… #AI숏폼`
- [ ] 해시태그: `#AI숏폼 #세종사이버대학교 #유튜버학과 #AI영상`
- [ ] 공개 상태: **공개** (심사자가 링크로 볼 수 있어야 함)
- [ ] 이메일 접수: youtuber@sjcu.ac.kr — 영상 링크, 이름, 연락처 (**12/20까지 권장**, 마감 12/21)
