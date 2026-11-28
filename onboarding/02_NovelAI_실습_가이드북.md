# NovelAI 키이미지 실습 가이드북 — 5단계로 직접 뽑아 보기

2026. 11. 24 · 11. 28 개정(사내 이미지 생성 튜토리얼의 실습 설정값) · 부산 스튜디오 박정원 · [작업자 시작하기](README.md)로 돌아가기

## 이 가이드북 쓰는 법

이 가이드북은 읽는 책이 아니라 따라 뽑는 실습장입니다. 단계마다 주어진 프롬프트를 그대로 넣어 한 장을 뽑고, 그다음 한 군데씩만 바꿔 가며 결과가 어떻게 달라지는지 직접 봅니다. 앞 단계를 통과해야 다음 단계로 넘어갑니다.

| 단계 | 목표 | 새로 배우는 것 | 통과 기준 |
| --- | --- | --- | --- |
| 0 준비 | 화면과 설정을 맞춘다 | 화면 용어, 표준 설정, 저장 | 설정 점검표 9항목이 모두 맞다 |
| 1 간단한 그림 | 프롬프트대로 한 장을 뽑는다 | 태그, 시드, 강조, 비용 표시 | 바꾼 태그 하나가 그림의 어디를 바꿨는지 말할 수 있다 |
| 2 작가 조합 | 화풍을 고정한다 | 작가 태그, 가중치, 비교 판정 | 다른 시드 4장에서도 눈·손이 무너지지 않는 조합 1개 |
| 3 한 화면에 1명 | 같은 사람을 여러 구도로 뽑는다 | 고정·가변 블록, 샷·앵글·표정·포즈 | 8컷이 모두 같은 사람으로 보인다 |
| 4 한 화면에 2명 | 두 사람을 섞이지 않게 뽑는다 | 캐릭터 칸, 위치, 상호작용 | 3가지 구도에서 두 사람의 특징이 섞이지 않는다 |
| 5 배경과 씬 | 장소 안에 인물을 자연스럽게 놓는다 | 배경 블록, 조명, 컷 카드 | 내 스토리보드의 한 컷을 키이미지로 만든다 |

### 진행 규칙 4가지

1. **한 번에 하나만 바꿉니다.** 두 군데를 함께 바꾸면 무엇이 효과였는지 알 수 없습니다.
2. **비교할 때는 시드를 고정합니다.** 시드가 바뀌면 태그를 바꾸지 않아도 그림이 달라집니다. 고정하는 법은 1단계에서 익힙니다.
3. **모든 실습을 기록합니다.** 아래 기록 양식에 한 줄씩 남깁니다. 기록이 있어야 막혔을 때 원인을 찾고, 물어볼 때도 바로 보여 줄 수 있습니다.
4. **15분 넘게 막히면 묻습니다.** 기록과 그림을 들고 담당자에게 물어보고, 답을 기다리는 동안 다음 실습으로 넘어갑니다.

### 실습 기록 양식

실습 폴더를 하나 만들고 `1단계`, `2단계` … 처럼 단계별 폴더를 둡니다. 파일 이름은 `실습번호_바꾼것.png`로 씁니다. 예: `1-3_cowboy-shot.png`. 본작업의 파일 이름 규칙(`#씬번호_두글자`)은 5단계 마지막 실습부터 씁니다.

| 실습 | 파일 이름 | 시드 | 바꾼 것 (전 → 후) | 결과에서 달라진 점 |
| --- | --- | --- | --- | --- |
| 1-2 | 1-2\_serious.png | 1234567890 | smile → serious | 입꼬리가 내려갔고 눈썹이 일자가 됨. 구도는 그대로 |

### 준비물

- NovelAI 공식 웹 (회사 공용 계정, 안내 메일의 로그인 방법)
- Prompt Desk (태그를 한글로 찾을 때 — 이 폴더의 `PromptDesk_prompt_maker.zip`)
- [키이미지 교재](../docs/03_NovelAI_키이미지_교재.md) 12장 「태그 사전」 (이 가이드북의 태그는 모두 단부루 목록에서 확인한 표기입니다)
- 메모장 하나 (고정 블록을 붙여 두고 복사해 쓰는 곳)

## 0단계 — 화면과 설정 맞추기 (약 30분)

설정은 매번 고민하는 것이 아니라 표대로 한 번 맞춰 두는 것입니다. 이 단계를 끝내면 화면의 어느 칸에 무엇을 넣는지 알고, 무료 조건 안에서 뽑을 준비가 됩니다.

### 화면에서 쓰는 곳만 먼저 익힙니다

NovelAI 화면은 영어입니다. 이번 실습에서 쓰는 것은 아래 표가 전부입니다. 나머지 버튼은 누르지 않습니다.

| 화면 표기 | 우리말 | 쓰는 단계 | 하는 일 |
| --- | --- | --- | --- |
| Prompt (Base Prompt) | 프롬프트 | 1단계부터 | 그릴 것을 영어 태그로, 쉼표로 나눠 적는다 |
| Undesired Content (UC) | 제외 프롬프트 | 1단계부터 | 나오지 않게 할 것. 표준 UC를 붙여 넣는다 |
| Generate | 생성 버튼 | 1단계부터 | 버튼에 이번 생성의 Anlas 비용이 표시된다. 0인지 보고 누른다 |
| Seed | 시드 | 1단계부터 | 같은 조건을 다시 낼 때 쓰는 번호. 비워 두면 매번 랜덤 |
| History | 히스토리 | 1단계부터 | 오른쪽의 생성 목록. 새로고침하면 사라진다 |
| Character Prompts | 캐릭터 칸 | 4단계 | 인물별 프롬프트와 그 인물의 UC |
| AI's Choice · Custom | 위치 자동 · 직접 지정 | 4단계 | 인물의 화면 위치를 직접 정할 때 Custom |
| Number of Images | 생성 장수 | 항상 1 | 2 이상이면 Opus여도 Anlas가 든다 |
| Image2Image · Inpaint · Vibe Transfer · Precise Reference | 이미지 기반 기능 | 쓰지 않음 | 이번 실습 범위 밖. 대부분 Anlas가 든다 |

### 표준 설정 맞추기

아래 값으로 맞춘 뒤 바꾸지 않습니다. 설정이 꼬이면 Reset으로 되돌린 뒤 다시 맞춥니다. Reset 기본값은 우리 표준값과 다릅니다.

| 항목 | 값 |
| --- | --- |
| 모델 | NAI Diffusion V4.5 Full (이름에 Curated가 붙은 모델이 아니다) |
| 해상도 | 1280 × 768 |
| Steps | 28 |
| Prompt Guidance | 5 |
| Prompt Guidance Rescale | 0.5 |
| Sampler · Noise Schedule | Euler Ancestral · Karras |
| Number of Images | 1 |
| Add Quality Tags | 끔 |
| UC Preset | None |
| 저장 형식 | PNG |

**표준 UC** — Undesired Content 칸에 그대로 붙여 넣고, 실습이 끝날 때까지 바꾸지 않습니다.

```text
lowres, bad anatomy, worst quality, low quality, blurry, text, watermark, signature, monochrome, bad hands, extra digits, missing digits, multiple views, character sheet
```

### 저장은 항상 저장 아이콘으로

- 마음에 드는 그림은 생성 직후 저장 아이콘으로 받습니다. 생성물은 서버에 남지 않고, 새로고침하거나 창을 닫으면 사라집니다.
- 우클릭 저장이나 화면 캡처는 쓰지 않습니다. 프롬프트·시드·설정 정보가 빠집니다.
- 저장 아이콘으로 받은 PNG에는 설정이 들어 있습니다. 이 파일을 화면에 끌어다 놓으면 프롬프트·설정·시드가 돌아옵니다. 선택지가 뜨면 설정(메타데이터)을 가져오는 쪽을 고릅니다. Image2Image로 들어가면 Anlas가 듭니다.

### 0단계 설정 점검표

- [ ] 모델이 V4.5 Full이다
- [ ] 해상도가 1280 × 768이다
- [ ] Steps 28 · Guidance 5 · Rescale 0.5 · Euler Ancestral · Karras다
- [ ] Number of Images가 1이다
- [ ] Add Quality Tags를 꺼두었다
- [ ] UC Preset이 None이다
- [ ] 표준 UC를 붙여 넣었다
- [ ] 저장 형식이 PNG다
- [ ] 아무 프롬프트나 넣고 Generate 버튼을 봤을 때 Anlas 표시가 0이다

## 1단계 — 간단한 그림 뽑기 (약 1시간 · 15장 안팎)

목표는 좋은 그림이 아니라, 태그 하나를 바꾸면 그림의 어디가 바뀌는지 눈으로 확인하는 것입니다. 이 단계에서는 일부러 작가 태그를 넣지 않습니다. 작가 태그가 왜 필요한지는 2단계에서 비교해 봅니다. 본작업에서는 작가 태그 없이 뽑지 않습니다.

### 프롬프트는 이렇게 생겼습니다

영어 태그를 쉼표와 한 칸 띄어쓰기로 나열합니다. 문장은 쓰지 않고, 한글도 넣지 않습니다. 태그는 소문자로, 밑줄 대신 띄어쓰기로 씁니다 (`cowboy_shot` → `cowboy shot`).

| 순서 | 무엇 | 이 단계의 태그 |
| --- | --- | --- |
| 1 | 인원 | `1girl, solo` |
| 2 | 품질 | `best quality, masterpiece` |
| 3 | 외형 | `mature female, long hair, brown hair, swept bangs, brown eyes, white shirt, long sleeves` |
| 4 | 구도 | `upper body, straight-on` |
| 5 | 표정·시선 | `smile, looking at viewer` |
| 6 | 배경 | `simple background` |

### 1-1 · 따라 뽑기 (3장)

아래 프롬프트를 Prompt 칸에 그대로 붙여 넣고, Seed는 비워 둔 채 세 번 뽑습니다.

```text
1girl, solo, best quality, masterpiece, mature female, long hair, brown hair, swept bangs, brown eyes, white shirt, long sleeves, upper body, straight-on, smile, looking at viewer, simple background
```

- 프롬프트가 같아도 세 장의 얼굴·자세·화풍이 다릅니다. 시드가 매번 랜덤이기 때문입니다.
- 세 장 중 가장 나은 한 장을 저장 아이콘으로 받아 `1-1_기준.png`으로 저장합니다. 이 그림이 1단계의 기준입니다.

### 1-2 · 시드 고정하고 표정만 바꾸기

1. `1-1_기준.png`를 NovelAI 화면에 끌어다 놓고, 선택지가 뜨면 설정(메타데이터)을 가져옵니다. Seed 칸에 숫자가 들어오면 성공입니다. 이 숫자를 기록표에 적습니다.
2. 프롬프트의 `smile`만 `serious`로 바꿔 뽑습니다.
3. 기준 그림과 나란히 놓고 봅니다. 구도와 얼굴은 거의 남고 표정만 바뀌었으면, 시드가 그림의 뼈대를 붙잡고 있다는 뜻입니다.

### 1-3 · 하나씩 바꾸기 (6장)

시드는 1-2의 숫자 그대로 두고, 매번 기준 프롬프트에서 **한 군데만** 바꿉니다. 한 장을 뽑을 때마다 앞에서 바꾼 것은 원래대로 되돌립니다.

| 실습 | 바꿀 것 | 전 → 후 | 볼 것 |
| --- | --- | --- | --- |
| 1-3a | 머리색 | `brown hair` → `black hair` | 머리색만 바뀌고 얼굴·구도는 남는가 |
| 1-3b | 의상 | `white shirt` → `black sweater` | 상의 형태까지 바뀌는가 |
| 1-3c | 샷 크기 | `upper body` → `cowboy shot` | 보이는 범위가 허벅지까지 늘었는가 |
| 1-3d | 앵글 | `straight-on` → `from side` | 옆모습이 됐는가, 얼굴이 다른 사람처럼 보이는가 |
| 1-3e | 시선 | `looking at viewer` → `looking to the side` | 눈동자만 옮겨갔는가, 고개까지 돌아갔는가 |
| 1-3f | 배경 | `simple background` → `indoors, cafe` | 배경이 생기면서 인물의 크기·색감도 바뀌었는가 |

- 1-3c·1-3d처럼 구도를 크게 바꾸면 같은 시드여도 얼굴이 많이 달라질 수 있습니다. 정상입니다. 이 문제는 2·3단계에서 작가 태그와 외형 태그로 해결합니다.
- 기록표의 ‘결과에서 달라진 점’을 꼭 채웁니다. 이 칸이 1단계의 진짜 결과물입니다.

### 1-4 · 강조와 약화 (2장)

태그의 힘을 숫자로 조절합니다. 형식은 `숫자::태그 ::`이고, 닫는 `::` 앞은 한 칸 띄웁니다. 1.1\~1.5는 강조, 0.5\~0.9는 약화입니다.

1. 기준 프롬프트의 `smile`을 `1.4::smile ::`로 바꿔 뽑습니다. 웃음이 더 커지는지 봅니다.
2. 이번에는 `0.6::smile ::`로 바꿔 뽑습니다. 웃음이 줄어드는지 봅니다.

중괄호 `{smile}`나 `(smile:1.2)` 같은 다른 문법은 쓰지 않습니다. 문법을 섞으면 눈이 깨지는 가장 흔한 원인이 됩니다. Prompt Desk도 설정 탭에서 숫자 강조로 둡니다.

### 1-5 · 비용이 붙는 순간 보기 (누르지 않음)

1. Number of Images를 2로 바꾸고 Generate 버튼의 Anlas 표시를 봅니다. 0이 아닌 숫자로 바뀝니다.
2. **누르지 말고** 1로 되돌립니다. 표시가 다시 0이 되는지 확인합니다.
3. Steps를 29로 바꿔도 같은 일이 생깁니다. 확인한 뒤 25로 되돌립니다.

### 1단계 통과 기준

- [ ] 저장한 PNG를 끌어다 놓아 시드와 프롬프트를 되살릴 수 있다
- [ ] 1-3의 여섯 장에 대해 ‘무엇이 바뀌고 무엇이 남았는지’를 기록표에 적었다
- [ ] 강조·약화를 숫자 문법으로 쓸 수 있다
- [ ] Generate 버튼의 Anlas 표시가 언제 0이 아니게 되는지 말할 수 있다

## 2단계 — 작가 조합 찾기 (약 2시간 · 20장 안팎)

작가 태그는 그림체를 고정하는 태그입니다. 작가 태그가 없으면 1단계에서 본 것처럼 뽑을 때마다 화풍과 얼굴이 흔들립니다. 이 단계에서는 작가를 한 명씩 넣어 성격을 보고, 둘·셋을 섞어 눈·손이 무너지지 않는 조합 하나를 고릅니다.

> 이 단계는 작가 태그가 그림을 어떻게 바꾸는지 보는 눈을 기르는 연습입니다. 본작업에서는 담당자가 정한 확정 태그 세트의 작가를 씁니다.

### 연습용 작가 후보

Prompt Desk 작성 탭의 `★ 동탄set` 버튼을 누르면 Base에 들어오는 작가 6명을 연습 후보로 씁니다. 동탄set의 다른 태그는 가져오지 않고 작가 이름만 가져옵니다.

| 후보 | NovelAI에 넣는 표기 |
| --- | --- |
| A | `artist:ratatatat74` |
| B | `artist:nyte tyde` |
| C | `artist:modare` |
| D | `artist:henriiku (ahemaru)` |
| E | `artist:ssambatea` |
| F | `artist:sho (sho lwlw)` |

- 작가 태그는 `artist:` 뒤에 이름을 붙여 씁니다. 작가에 따라 `artist:`를 뗄 쪽이 더 잘 듣기도 합니다. 2-2에서 한 명이 유독 약하면 `artist:`를 떼고 한 장 더 뽑아 비교합니다.
- NovelAI 프롬프트 칸에 작가 이름을 치면 자동완성 목록에 동그라미가 눹니다. 동그라미가 흐릴수록 모델이 그 작가를 잘 모릅니다. 후보를 넣을 때 동그라미도 함께 봅니다.

### 2-1 · 비교 기준 정하기

1단계의 기준 프롬프트와 1-2의 시드를 그대로 씁니다. 이 단계가 끝날 때까지 프롬프트의 다른 부분은 바꾸지 않고, 작가 자리만 바꿉니다. `1-1_기준.png`가 ‘작가 없음’ 비교 그림이 됩니다.

### 2-2 · 한 명씩 넣어 보기 (6장)

작가는 인원 태그 바로 뒤에 넣습니다. 후보 A를 넣으면 이렇게 됩니다.

```text
1girl, solo, artist:ratatatat74, best quality, masterpiece, mature female, long hair, brown hair, swept bangs, brown eyes, white shirt, long sleeves, upper body, straight-on, smile, looking at viewer, simple background
```

A부터 F까지 작가 자리만 바꿔 여섯 장을 뽑고, 작가 없는 기준 그림과 함께 일곱 장을 나란히 놓고 봅니다. 작가마다 아래 네 가지를 한 줄로 적습니다.

- **눈** — 눈매·동공 모양·크기
- **선** — 굵고 진한지, 가늘고 연한지
- **채색** — 평평한지, 그림자가 진한지, 채도가 높은지
- **오류** — 눈·손가락이 무너졌는지

### 2-3 · 둘·셋 섞기 (4장)

2-2에서 마음에 든 작가 세 명을 고릅니다. 여기서는 세 명을 ① ② ③으로 부릅니다. 작가가 둘 이상이면 품질 태그 뒤에 `-6::artist collaboration ::`을 반드시 함께 넣습니다. 빠지면 화면이 갈라지거나 여러 장이 붙은 시트처럼 나옵니다.

```text
1girl, solo, ①, ②, best quality, masterpiece, -6::artist collaboration ::, mature female, long hair, brown hair, swept bangs, brown eyes, white shirt, long sleeves, upper body, straight-on, smile, looking at viewer, simple background
```

①+②, ①+③, ②+③, ①+②+③ 네 가지를 뽑습니다. 두 작가의 특징이 어떻게 섞이는지, 한쪽이 다른 쪽을 덮어 버리는지 봅니다.

### 2-4 · 가중치로 역할 나누기 (3장)

2-3에서 가장 나은 조합에 가중치를 줍니다. 주 작가 1.2\~1.5, 부 작가 0.6\~0.9, 양념 작가 0.3\~0.5에서 시작합니다. 예를 들어 얼굴·눈매는 ①, 채색은 ②가 마음에 들었다면 이렇게 씁니다.

```text
1girl, solo, 1.3::① ::, 0.7::② ::, best quality, masterpiece, -6::artist collaboration ::, … (뒷부분은 같음)
```

- 한 번에 한 작가의 가중치만 0.1\~0.2씩 바꿔 세 장을 뽑습니다.
- 이름이 숫자로 끝나는 작가(후보 A)는 앞도 한 칸 띄웁니다: `1.3:: artist:ratatatat74 ::`. 붙여 쓰면 모델이 숫자를 가중치로 잘못 읽습니다.
- 한 작가를 2 이상으로 올리지 않습니다. 특징만 남아 그림이 기괴해집니다.

### 2-5 · 다른 시드에서도 되는지 확인 (4장)

한 장에서 좋았던 조합이 우연일 수 있습니다. Seed 칸을 비우고 같은 프롬프트로 네 장을 더 뽑습니다. 네 장 모두에서 눈·손이 무너지지 않고 화풍이 같으면 채택합니다. 두 장 이상에서 눈이 깨지면 그 조합은 버리고 2-3으로 돌아갑니다.

### 조합 판정표

○ 좋음 · △ 애매함 · × 문제 있음으로 적고, 마지막 칸에 유지·조정·폐기 중 하나를 씁니다.

| 조합 (가중치 포함) | 시드 | 눈 | 손 | 같은 얼굴 유지 | 화풍 마음에 듦 | 판정 |
| --- | --- | --- | --- | --- | --- | --- |
| ①+② |  |  |  |  |  |  |
| ①+③ |  |  |  |  |  |  |
| ②+③ |  |  |  |  |  |  |
| ①+②+③ |  |  |  |  |  |  |

### 내 고정 블록 만들기

채택한 조합을 메모장에 아래 형태로 적어 둡니다. 3단계부터는 이 줄을 글자 하나 바꾸지 않고 복사해서만 씁니다. 앞부분이 한 글자만 달라져도 같은 시드에서 다른 그림이 나옵니다.

```text
내 작가 블록: 1.3::① ::, 0.7::② ::, best quality, masterpiece, -6::artist collaboration ::
```

### 2단계 통과 기준

- [ ] 작가 6명의 단독 그림을 보고 각각의 특징을 한 줄씩 적었다
- [ ] 다른 시드 4장에서도 눈·손이 무너지지 않는 조합을 하나 골랐다
- [ ] 작가가 둘 이상일 때 `artist collaboration` 억제를 왜 넣는지 말할 수 있다
- [ ] 내 작가 블록을 메모장에 저장했다

## 3단계 — 한 화면에 1명, 같은 사람으로 여러 컷 (약 2시간 · 20장 안팎)

프롬프트를 고정 블록과 가변 블록 두 덩어리로 나누고, 가변 블록만 바꿔 같은 사람을 8가지 구도로 뽑습니다. 스토리보드의 컷마다 같은 인물이 나와야 하므로, 본작업에서 가장 많이 쓰는 기술입니다.

### 고정 블록과 가변 블록

| 블록 | 들어가는 것 | 규칙 |
| --- | --- | --- |
| 고정 | 인원 · 내 작가 블록 · 캐릭터 외형 | 메모장에서 통째로 복사해 붙인다. 순서·쉼표·띄어쓰기까지 그대로 |
| 가변 | 샷 · 앵글 · 표정 · 포즈 · 시선 · 배경 | 컷마다 이 부분만 바꾼다. 각 항목은 태그 하나씩 |

### 3-1 · 캐릭터 외형 채우기

외형을 빈칸으로 두면 AI가 매번 다르게 채웁니다. 연습 캐릭터는 아래처럼 정했습니다. 1단계의 외형에 눈물점과 하의를 더해 알아보기 쉬운 표시를 만들었습니다.

| 요소 | 연습 캐릭터 | 비워 두면 생기는 일 |
| --- | --- | --- |
| 주체 | `1girl, solo, mature female` | 인원이 늘거나 나이가 흔들린다 |
| 헤어 | `long hair, brown hair, swept bangs` | 앞머리 모양이 컷마다 바뀐다 |
| 눈 | `brown eyes` | 눈 색이 바뀐다 |
| 얼굴 특징 | `mole under eye` | 같은 사람인지 가릴 표시가 없다 |
| 의상 | `white shirt, long sleeves, black skirt, pencil skirt` | 옷이 컷마다 바뀐다 |

등장인물은 모두 명백한 성인으로 씁니다. 나이를 어리게 보이게 하는 태그·체형·복장·장소는 쓰지 않습니다. 애매하면 멈추고 담당자에게 묻습니다.

메모장에 내 작가 블록과 합쳐 고정 블록을 만듭니다.

```text
[고정] 1girl, solo, (내 작가 블록), mature female, long hair, brown hair, swept bangs, brown eyes, mole under eye, white shirt, long sleeves, black skirt, pencil skirt,
[가변] (샷), (앵글), (표정), (포즈), (시선), simple background
```

### 3-2 · 기준 컷 뽑기 (4장)

가변 블록을 `upper body, straight-on, smile, arms at sides, looking at viewer, simple background`로 두고 Seed를 비운 채 네 장을 뽑습니다. 가장 마음에 드는 한 장을 `3-2_기준.png`로 저장하고 시드를 기록합니다. 이 그림이 이 캐릭터의 얼굴 기준입니다.

### 3-3 · 8컷 뽑기

시드는 3-2의 숫자를 그대로 두고, 가변 블록만 아래 표대로 바꿉니다. 샷·앵글·표정·포즈·시선은 컷마다 하나씩만 씁니다. 두 개를 넣으면 구도가 흔들리고 눈이 깨집니다.

| 컷 | 샷 | 앵글 | 표정 | 포즈 | 시선 |
| --- | --- | --- | --- | --- | --- |
| 3-3a | `portrait` | `straight-on` | `light smile` | — | `looking at viewer` |
| 3-3b | `close-up` | `straight-on` | `surprised` | — | `looking at viewer` |
| 3-3c | `upper body` | `three quarter view` | `serious` | `crossed arms` | `looking to the side` |
| 3-3d | `upper body` | `from side` | `closed mouth` | — | `looking ahead` |
| 3-3e | `cowboy shot` | `straight-on` | `smile` | `hand on own hip` | `looking at viewer` |
| 3-3f | `cowboy shot` | `from above` | `shy` | `hand on own chest` | `looking up` |
| 3-3g | `full body` | `straight-on` | `smile` | `standing` | `looking at viewer` |
| 3-3h | `upper body` | `from behind` | `smile` | — | `looking back` |

- **구도가 안 바뀔 때** — 시드가 원래 구도를 붙잡고 있는 것입니다. 그 컷만 Seed를 비우고 4장을 뽑아, 기준 얼굴과 가장 닮은 한 장을 고릅니다. 그 시드를 ‘이 구도용 시드’로 기록해 두면 다음에 같은 구도를 뽑을 때 다시 씁니다.
- **3-3h 뒷모습** — 눈 색 태그가 있으면 뒤돌아 보며 눈을 보여 주려 합니다. 이 컷에서만 고정 블록의 `brown eyes`를 `0.5::brown eyes ::`로 약하게 하고, 기록표에 ‘뒷모습 예외’라고 적습니다.
- **3-3g 전신** — 얼굴이 작아져 눈이 무너지기 쉽습니다. 여러 장 뽑아 눈이 멀정한 것을 고릅니다.

### 3-4 · 5초 대조

8컷을 기준 그림 옆에 하나씩 놓고 다섯 가지를 봅니다. 하나라도 다르면 그 컷은 다시 뽑습니다.

1. 눈 색과 눈매
2. 앞머리 모양
3. 눈물점 (특징점)
4. 의상 색과 모양
5. 얼굴 비율

### 화면 가장자리 여유

1280×768 그림은 영상(16:9)으로 만들 때 위아래가 합쳐 약 6% 잘립니다. 머리 끝이나 손이 위아래 가장자리에 붙은 컷은 채택하지 않습니다.

### 3단계 통과 기준

- [ ] 고정 블록을 메모장에 저장하고 복사해서만 썼다
- [ ] 8컷이 모두 5초 대조 5항목을 통과했다
- [ ] 구도가 안 바뀔 때 시드를 바꿔 해결해 봤다
- [ ] 뒷모습 컷에서 눈 색 태그를 약하게 하는 이유를 말할 수 있다

## 4단계 — 한 화면에 2명 (약 2시간 · 20장 안팎)

두 사람을 한 칸에 적으면 머리색·옷이 서로 번집니다. 그래서 인물마다 캐릭터 칸을 따로 만들고, 장면 전체는 Base에 씁니다. 이 단계에서는 칸 나누기, 위치 정하기, 상호작용 태그를 순서대로 익힙니다.

### 칸마다 넣는 것

| 칸 | 넣는 것 | 넣지 않는 것 |
| --- | --- | --- |
| Base Prompt | 인원(`1girl, 1boy`), 내 작가 블록, 샷·앵글, 두 사람의 관계, 배경 | 한 사람의 머리색·눈색·의상 |
| Character 1 | `girl` + 그 사람의 외형 + 표정·포즈·시선 | 숫자가 붙은 인원 태그(`1girl`) |
| Character 1 UC | 상대(남성)의 특징 — 번짐을 막는 칸 | — |
| Character 2 | `boy` + 그 사람의 외형 + 표정·포즈·시선 | 숫자가 붙은 인원 태그(`1boy`) |
| Character 2 UC | 상대(여성)의 특징 | — |
| Undesired Content | 표준 UC 그대로 | — |

두 번째 연습 캐릭터(남성)는 여성과 머리·옷 색이 겹치지 않게 정했습니다. 색이 겹치지 않아야 번짐이 생겼을 때 바로 눈에 뜩니다.

### 4-1 · 칸 만들고 나란히 서기 (4장)

1. Prompt 칸 아래 **Character Prompts**의 큰 **+** 버튼을 두 번 눌러 캐릭터 칸 두 개를 만듭니다. 위의 칸이 Character 1입니다.
2. 각 칸에 아래 내용을 붙여 넣습니다.

```text
Base           1girl, 1boy, (내 작가 블록), cowboy shot, straight-on, side-by-side, simple background
Character 1    girl, mature female, long hair, brown hair, swept bangs, brown eyes, mole under eye, white shirt, long sleeves, black skirt, pencil skirt, smile, standing, looking at viewer
Character 1 UC 1.4::boy, short hair, black hair, grey jacket ::
Character 2    boy, mature male, short hair, black hair, black eyes, grey jacket, black shirt, black pants, smile, standing, looking at viewer
Character 2 UC 1.4::girl, long hair, brown hair, pencil skirt ::
```

3. 위치는 아직 **AI's Choice** 그대로 둡니다. Seed를 비우고 네 장을 뽑습니다.
4. 칸 순서대로 여성이 왼쪽, 남성이 오른쪽에 서는 경우가 많습니다. 좌우가 바뀐 장이 몇 장인지 기록합니다. 가장 나은 장을 `4-1_기준.png`로 저장하고 시드를 기록합니다.

Prompt Desk에서는 왼쪽의 `캐릭터 1` · `캐릭터 2`에 각각 태그를 넣고 `UC 자동 생성`을 누르면 두 캐릭터 UC가 자동으로 채워집니다. 오른쪽에서 칸별로 `복사`해 NovelAI의 같은 이름 칸에 붙입니다.

### 4-2 · 번짐 일부러 보기 (1\~2장)

4-1의 시드를 고정하고 두 캐릭터 UC를 모두 비운 뒤 뽑습니다. 남성의 머리가 길어지거나 갈색이 되는지, 여성의 옷에 회색 재킷이 섞이는지 봅니다. 확인했으면 캐릭터 UC를 다시 넣습니다. 번짐이 안 보이면 그냥 넘어갑니다.

### 4-3 · 위치 직접 정하고 마주보기 (4장)

1. Character Prompts의 위치 설정을 **AI's Choice에서 Custom**으로 바꾸고, **Character Positions** 버튼을 눌러 위치를 정합니다. V4.5는 가로 5칸 × 세로 5칸 격자에서 칸을 고릅니다.
2. Character 1은 왼쪽에서 두 번째 열·가운데 행, Character 2는 왼쪽에서 네 번째 열·가운데 행에 둡니다. 칸 순서(위→아래)와 위치(왼→오른)가 어긋나지 않게 합니다.
3. 프롬프트의 가변 부분을 마주보기로 바꿉니다.

```text
Base           1girl, 1boy, (내 작가 블록), upper body, from side, facing another, eye contact, simple background
Character 1    girl, (외형 그대로), light smile, looking at another
Character 2    boy, (외형 그대로), closed mouth, looking at another
```

4. 시드를 비우고 네 장을 뽑습니다. 두 사람이 서로를 보고 있는지, 여전히 여성이 왼쪽인지 봅니다. 위치를 고정한 뒤에는 좌우가 바뀌는 일이 줄어야 합니다.

### 4-4 · 상호작용 태그 (4장)

누가 하고 누가 받는지는 캐릭터 칸의 태그 앞에 접두어를 붙여 알려 줍니다. 하는 쪽은 `source#`, 받는 쪽은 `target#`, 서로 하면 양쪽 모두 `mutual#`입니다.

| 실습 | Base 가변 부분 | Character 1 (여성) | Character 2 (남성) |
| --- | --- | --- | --- |
| 4-4a 남성이 여성의 어깨에 손 | `cowboy shot, straight-on, side-by-side` | `target#hand on another's shoulder, smile, looking at viewer` | `source#hand on another's shoulder, smile, looking at viewer` |
| 4-4b 서로 손잡기 | `cowboy shot, straight-on, side-by-side` | `mutual#holding hands, light smile, looking at another` | `mutual#holding hands, light smile, looking at another` |

- 각각 두 장씩 뽑습니다. 상호작용 태그는 늘 듣지는 않습니다. 역할이 뒤바뀜 때가 있고, 그때는 표정·시선처럼 역할을 뒷받침하는 태그를 더하거나 시드를 바꿉니다.
- 한 사람에게 동작은 하나만 줍니다. 동작이 겹치면 팔다리가 엉힙니다.

### 4-5 · 좌우 바꾸기 (2장)

4-3의 프롬프트에서 두 사람의 자리를 바꿉니다. 캐릭터 칸 오른쪽 위의 위·아래 화살표로 남성 칸을 위로 올리고, 위치도 남성을 두 번째 열, 여성을 네 번째 열로 옮깁니다. 칸 순서와 위치를 함께 바꿔야 좌우가 깔끔하게 바뀝니다.

### 4단계 통과 기준

- [ ] 인원 태그는 Base에, `girl`·`boy`는 캐릭터 칸에 넣는 이유를 말할 수 있다
- [ ] 나란히 서기·마주보기·상호작용 3가지 구도에서 두 사람의 머리색·옷이 섞이지 않았다
- [ ] Custom 위치로 좌우를 내 뜻대로 정할 수 있다
- [ ] `source#` · `target#` · `mutual#`을 구분해 쓸 수 있다

## 5단계 — 배경과 함께 자연스러운 씬 (약 3시간 · 25장 안팎)

지금까지는 `simple background`로 인물만 봤습니다. 이 단계에서는 배경을 ‘배경 블록’으로 고정하고, 같은 장소 안에서 인물과 카메라만 바꿉니다. 마지막에는 내 스토리보드의 한 컷을 실제 키이미지로 만듭니다.

### 배경 블록 만드는 법

배경 블록은 장소 하나 + 핵심 가구·구조물 3\~4개 + 시간·조명으로 짜고, 늘 같은 순서로 씁니다. 배경 블록에는 인물의 외형·표정·포즈를 넣지 않습니다.

| 자리 | 연습용 카페 | 다른 예 — 거실 |
| --- | --- | --- |
| 장소 | `indoors, cafe` | `indoors, living room` |
| 핵심 가구 3\~4개 | `window, wooden table, potted plant` | `couch, window, curtains, lamp` |
| 시간·조명 | `sunlight, day` | `night` |

연습에서 쓸 배경 블록을 메모장에 저장합니다.

```text
배경 블록: indoors, cafe, window, wooden table, potted plant, sunlight, day
```

이 단계부터 프롬프트의 `simple background`는 지웁니다. 남겨 두면 배경 태그와 부딪힙니다.

### 5-1 · 배경만 뽑기 (3장)

캐릭터 칸을 모두 지우고, Base 한 칸에 아래처럼 넣습니다. `no humans, scenery`를 맨 앞에 두면 사람 없는 풍경만 나옵니다.

```text
no humans, scenery, (내 작가 블록), indoors, cafe, window, wooden table, potted plant, sunlight, day
```

세 장에서 가구 배치가 어떻게 달라지는지 봅니다. 배경 블록이 만드는 ‘이 카페의 느낌’을 먼저 눈에 익히는 실습입니다.

### 5-2 · 1명 + 배경 (4장)

3단계의 고정 블록 뒤에 가변 블록과 배경 블록을 붙입니다. 한 명일 때는 캐릭터 칸 없이 Base 한 칸에 씁니다.

```text
(3단계 고정 블록), cowboy shot, three quarter view, light smile, sitting, holding cup, looking at viewer, indoors, cafe, window, wooden table, potted plant, sunlight, day
```

네 장 중 가장 자연스러운 한 장을 골라 아래 「자연스러움 점검」으로 봅니다.

### 5-3 · 2명 + 배경 (4장)

4단계의 칸 구성을 그대로 쓰고, 배경 블록은 Base에만 넣습니다. 위치는 4-3처럼 Custom으로 두 번째 열·네 번째 열입니다.

```text
Base           1girl, 1boy, (내 작가 블록), upper body, from side, facing another, indoors, cafe, window, wooden table, potted plant, sunlight, day
Character 1    girl, (외형 그대로), smile, sitting, holding cup, looking at another
Character 2    boy, (외형 그대로), light smile, sitting, looking at another
```

배경의 나무색이나 햇빛이 인물의 머리·옷에 번지지 않는지 봅니다. 번지면 인물 태그가 Base에 섞여 있는지 먼저 확인합니다.

### 5-4 · 같은 장소, 카메라만 바꾸기 (3장)

5-2의 시드를 고정하고 샷 태그만 `wide shot` → `cowboy shot` → `portrait` 순서로 바꿔 뽑습니다. 배경 블록은 한 글자도 바꾸지 않습니다. 세 장이 같은 카페로 보이면 성공입니다. 스토리보드에서 한 씬의 컷들을 이렇게 만듭니다.

### 5-5 · 시간·조명 바꾸기 (2장)

5-2의 시드를 고정하고 배경 블록의 마지막 `sunlight, day`만 `sunset`, 그다음 `night`로 바꿉니다. 창밖과 인물 얼굴의 빛이 함께 바뀌는지 봅니다. 조명은 씬 단위로만 바꾸고, 같은 씬 안에서는 늘 같은 단어를 씁니다.

### 자연스러움 점검

| 볼 것 | 이런 게 보이면 | 이렇게 한다 |
| --- | --- | --- |
| 크기 | 사람에 비해 테이블·의자가 너무 크거나 작다 | 다른 시드로 다시 뽑는다 |
| 닿는 곳 | 의자에 앉았는데 몸이 떠 있거나, 컵이 손에서 떨어져 있다 | 다시 뽑는다. 두 번 이상 반복되면 포즈 태그를 하나로 줄인다 |
| 빛 | 창은 왼쪽인데 얼굴의 밝은 쪽이 오른쪽이다 | 채택하지 않는다. 같은 씬의 다른 컷과 빛 방향을 맞춘다 |
| 배경 번짐 | 배경의 색·물건이 옷이나 머리에 섭였다 | 2명 이상은 인물을 캐릭터 칸에, 배경은 Base에만 둔다 |
| 흰 여백 | 배경이 비고 하얗게 나온다 | `simple background`가 남았는지 본다. 그래도 비면 `-1::simple background ::`를 더한다 |
| 위아래 여유 | 머리 끝·손이 위아래 가장자리에 붙었다 | 샷을 한 단계 넓힌다 |

### 5-6 · 내 스토리보드의 한 컷 만들기

마지막 실습은 실제 작품입니다. Figma 스토리보드에서 인물이 한두 명이고 장소가 분명한 컷을 하나 고릅니다.

1. **인물 고정 블록** — 대본에 나오는 인물의 외형을 3-1 표처럼 채워 고정 블록을 만듭니다. 모든 인물은 명백한 성인으로 씁니다.
2. **배경 블록** — 그 씬의 장소를 위 표의 형식으로 만듭니다. 학교·교실처럼 미성년자로 보일 여지가 있는 장소가 나오면 멈추고 담당자에게 묻습니다.
3. **컷 카드** — 뽑기 전에 아래 양식을 채웁니다. 채운 칸이 그대로 가변 블록이 됩니다.

```text
컷 #__      인물 __명
샷  ____________      앵글  ____________
인물 1  표정 ________  포즈 ________  시선 ________
인물 2  표정 ________  포즈 ________  시선 ________
관계·상호작용  ____________
배경 블록  ____________________________
```

4. **뽑기와 점검** — 4장 안팎으로 뽑고, 3-4의 5초 대조와 위의 자연스러움 점검을 모두 통과한 한 장을 고릅니다.
5. **본작업 이름으로 저장** — 이 그림부터는 본작업 규칙대로 `#씬번호_두글자.png`(예: `#03_AA.png`)로 저장하고 씬 폴더에 넣습니다.

### 5단계 통과 기준

- [ ] 배경 블록을 고정한 채 카메라만 바꿔 같은 장소로 보이는 3컷을 만들었다
- [ ] 2명 + 배경 컷에서 배경이 인물에 번지지 않았다
- [ ] 자연스러움 점검 6항목을 통과한 컷이 있다
- [ ] 내 스토리보드의 한 컷을 컷 카드로 정리하고 키이미지로 만들었다

## 막혔을 때 — 증상별 해결표

결과가 이상하면 다른 자료를 찾기 전에 이 표부터 봅니다. 여기에 없거나 15분 넘게 풀리지 않으면 기록표와 그림을 들고 담당자에게 묻습니다. 더 자세한 표는 키이미지 교재 10장 「문제 해결표」에 있습니다.

| 증상 | 먼저 볼 것 | 해결 | 단계 |
| --- | --- | --- | --- |
| Generate 버튼의 Anlas가 0이 아니다 | 생성 장수 · Steps · 해상도 · 이미지 기반 기능 | 0단계 표준 설정으로 되돌린다. 0이 될 때까지 누르지 않는다 | 0 |
| 뽑은 그림이 사라졌다 | 새로고침하거나 창을 닫았다 | 되돌릴 수 없다. 다음부터 저장 아이콘으로 바로 받는다 | 0 |
| 태그를 넣어도 반응이 없다 | 철자 · 밑줄 · 단부루 목록에 있는 표기인지 | Prompt Desk에서 한글로 검색해 나온 표기를 쓴다 | 1 |
| 표정이 안 바뀐다 | UC에 감정·표정 단어가 있는지 | UC에서 뺀다. 그래도 약하면 `1.2::표정 ::` | 1 |
| 같은 시드인데 전혀 다른 그림이 나온다 | 프롬프트 앞부분이나 해상도가 바뀌었는지 | 고정 블록을 메모장에서 다시 붙인다 | 1·3 |
| 눈·동공이 찌그러진다 | 같은 뜻 태그가 여러 개인지, 강조 문법을 섞었는지, 시선 태그가 둘 이상인지 | 하나만 남기고 숫자 문법만 쓴다. 계속 깨지면 작가 조합을 바꾼다 | 2·3 |
| 화면이 갈라지거나 여러 장이 붙어 나온다 | 작가가 둘 이상인데 `-6::artist collaboration ::`이 빠졌는지 | 품질 태그 뒤에 넣는다 | 2 |
| 그림체가 뽑을 때마다 다르다 | 작가 태그가 있는지, 고정 블록을 손대지 않았는지 | 내 작가 블록을 복사해 넣는다 | 2·3 |
| 컷마다 다른 사람 같다 | 외형 빈칸 · 고정 블록 오타 | 3-1 표를 채우고 고정 블록을 원본과 대조한다 | 3 |
| 샷·앵글을 바꿔도 구도가 안 바뀐다 | 시드가 원래 구도를 붙잡고 있다 | 시드를 비우고 4장 뽑아 가장 닮은 얼굴을 고른다 | 3 |
| 뒷모습인데 얼굴이 돌아본다 | 눈 색 태그 | 그 컷만 `0.5::눈색 ::`으로 약하게 | 3 |
| 전신 컷에서 눈이 뭉개진다 | 얼굴이 너무 작다 | 여러 장 뽑아 고르거나 샷을 한 단계 좁힌다 | 3 |
| 두 사람의 머리색·옷이 섞인다 | 캐릭터 UC가 비었는지, Base에 한 사람의 외형이 들어갔는지 | 상대 특징을 캐릭터 UC에 넣고, 외형은 캐릭터 칸으로 옮긴다 | 4 |
| 좌우가 바뀐다 | 칸 순서와 Custom 위치가 어긋났는지 | 위 칸 = 왼쪽으로 맞춘다 | 4 |
| 사람 수가 틀리다 | 인원 태그 위치 | `1girl, 1boy`는 Base에만, 캐릭터 칸은 `girl`·`boy` | 4 |
| 하는 쪽·받는 쪽이 뒤바뀐다 | `source#`·`target#`을 바꿔 넣었는지 | 맞게 넣고, 역할을 뒷받침하는 표정·시선 태그를 더한다 | 4 |
| 배경이 하얗게 비어 나온다 | `simple background`가 남았는지, 배경 태그가 있는지 | 배경 블록을 넣고 `-1::simple background ::` | 5 |
| 배경 색·물건이 인물에 번진다 | 2명 이상인데 인물 태그가 Base에 있는지 | 인물은 캐릭터 칸, 배경은 Base | 5 |
| 실사처럼 나온다 | — | UC에 `realistic, photorealistic, 3d`를 더한다 | 전체 |
| 손가락이 무너진다 | 표준 UC가 들어 있는지 | 여러 장 뽑아 괜찮은 것을 고른다. 고치는 방법은 다음 단계에서 배운다 | 전체 |

## 부록 — 진도표와 자주 쓰는 태그

### 진도표

단계를 마치면 기록표와 그림 폴더를 담당자에게 보여 주고 확인을 받습니다. 확인을 받은 뒤 다음 단계로 넘어갑니다.

| 단계 | 마친 날 | 보여 줄 것 | 확인 |
| --- | --- | --- | --- |
| 0 준비 |  | 설정 점검표 |  |
| 1 간단한 그림 |  | 1-3 여섯 장과 기록표 |  |
| 2 작가 조합 |  | 조합 판정표와 내 작가 블록 |  |
| 3 한 화면에 1명 |  | 8컷과 고정 블록 |  |
| 4 한 화면에 2명 |  | 4-1 · 4-3 · 4-4 그림 |  |
| 5 배경과 씬 |  | 5-4 세 컷과 내 스토리보드 한 컷 |  |

### 자주 쓰는 태그

모두 단부루 목록에서 확인한 표기입니다. 한 분류에서 컷마다 하나만 고릅니다. 더 많은 태그는 키이미지 교재 12장과 Prompt Desk 검색으로 찾습니다.

| 분류 | 태그 |
| --- | --- |
| 샷 (좁은 → 넓은) | `close-up` · `portrait` · `upper body` · `cowboy shot` · `full body` · `wide shot` |
| 앵글 | `straight-on` · `three quarter view` · `from side` · `from behind` · `from above` · `from below` |
| 시선 | `looking at viewer` · `looking at another` · `looking to the side` · `looking down` · `looking up` · `looking back` · `closed eyes` |
| 표정 | `smile` · `light smile` · `laughing` · `serious` · `surprised` · `sad` · `angry` · `shy` · `blush` · `closed mouth` · `open mouth` |
| 자세 | `standing` · `sitting` · `lying` · `kneeling` · `leaning forward` |
| 팔·손 | `arms at sides` · `crossed arms` · `hand on own hip` · `hand on own chest` · `hand on own cheek` · `waving` · `holding cup` · `holding phone` |
| 2인 관계 | `side-by-side` · `facing another` · `face-to-face` · `eye contact` · `back-to-back` |
| 2인 상호작용 | `holding hands` · `hug` · `hug from behind` · `hand on another's shoulder` · `head on another's shoulder` (캐릭터 칸에 `source#` · `target#` · `mutual#`을 붙여 씁니다) |
| 시간 | `day` · `morning` · `evening` · `sunset` · `night` |
| 조명 | `sunlight` · `backlighting` · `sidelighting` · `moonlight` · `city lights` |
| 장소 | `indoors` · `outdoors` · `bedroom` · `living room` · `kitchen` · `office` · `cafe` · `restaurant` · `street` · `park` · `beach` |
| 가구·구조물 | `window` · `curtains` · `bed` · `couch` · `chair` · `table` · `desk` · `potted plant` · `bookshelf` · `lamp` · `door` · `stairs` |
| 배경 처리 | `simple background` · `white background` · `blurry background` · `depth of field` |

단부루 목록에 없어 쓰지 않는 표기가 있습니다. `from front` 대신 `straight-on`, `looking away` 대신 `looking to the side`, `side by side` 대신 `side-by-side`, `sofa` 대신 `couch`, `golden hour` 대신 `sunset`을 씁니다.

### 근거

설정값·문법·표준 UC는 부산 스튜디오 「NovelAI 키이미지 교재」 2·3·5·6·8·12장을 따랐습니다. 캐릭터 칸·위치·상호작용 접두어는 NovelAI 공식 문서를 다시 확인했습니다.

- [NovelAI 공식 문서 — Multi-Character Prompting](https://docs.novelai.net/en/image/multiplecharacters)
- [부산 스튜디오 — NovelAI 키이미지 교재](../docs/03_NovelAI_키이미지_교재.md)
