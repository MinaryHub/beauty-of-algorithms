<p align="center"><img src="./icons/icon-192.png" width="96" height="96" alt="The Beauty of Algorithms icon" /></p>

# 알고리즘의 미학 — The Beauty of Algorithms

> **English:** an interactive, zero-dependency exhibition of twenty-four beautiful algorithms. The site opens in English by default; switch to Korean with the **EN / 한국어** toggle, the `L` key, or `?lang=ko`.

세상에 알려진 가장 아름다운 **24가지 알고리즘**을 직접 만지고, 변형하고, 실시간으로 체험할 수 있는 **무의존성(Zero-Dependency) 인터랙티브 웹 전시관**입니다.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/knoxxr/beauty-of-algorithms)

---

## 특징

- **단일 정적 파일 (`index.html`)**: 외부 CDN·프레임워크 의존성 없이 순수 HTML5 Canvas, CSS, JavaScript만으로 60fps 렌더링
- **실시간 인터랙션**: 자유 곡선 그리기(푸리에), 장애물/출발·도착점 드래그(A*), 화학 물질 브러시(튜링 패턴), 씨앗 추가/이동(보로노이), 프랙탈 클릭 확대(만델브로트), 글라이더 발사(생명 게임), 수동 붕괴(WFC) 등
- **다크 / 라이트 테마 전환**: 헤더 버튼으로 테마를 실시간 전환하며 모든 캔버스 팔레트가 즉시 동기화
- **한/영 전환 (기본 영어)**: 헤더의 **EN / 한국어** 스위치나 `L` 키로 즉시 전환하며, 선택은 브라우저에 기억됩니다. `?lang=ko`로 한국어 페이지를 바로 열 수 있습니다
- **URL 딥링크 지원**: `?tab=fourier`, `?tab=pendulum`, `?tab=wfc` 등으로 특정 전시관 바로 열기 가능 (작품을 옮길 때마다 주소가 함께 갱신)

### 전시관으로서의 경험

- **아이콘**: 반지름 2인 원이 반지름 5인 원 둘레를 굴러갈 때 한 점이 그리는 에피트로코이드(`icons/icon.svg`). 1번 전시관 푸리에 원궤적과 같은 "도는 원들의 합" 원리로 그린 꽃 모양으로, 파비콘·홈 화면 아이콘·헤더 로고로 쓰입니다

- **작품 썸네일 벽**: 24개 작품이 살아 있는 화면의 썸네일로 걸린 전시 벽(데스크톱 12열, 휴대폰에서는 가로로 넘기는 줄). 썸네일은 `thumbs/*.webp`
- **다섯 가지 아름다움의 원리**: 조화 · 창발 · 기하학 · 카오스 · 질서. 원리 칩을 누르면 해당 원리를 품은 작품만 강조되고, 전시 투어도 그 작품들만 순회합니다
- **박물관 작품 설명판**: 작품 번호, 창안자·연도, 원리 태그, 그리고 푸리에·튜링·망델브로·푸앵카레·데이크스트라 등이 남긴 실제 문장을 제사(題詞)로 함께 전시
- **씨앗 → 개화 대조표**: 각 알고리즘의 단순한 규칙(예: `z ← z² + c`)과 그 규칙에서 피어나는 복잡성(끝없는 자기유사 우주)을 나란히 보여줍니다
- **빛 번짐(Bloom)**: 작품을 1/4 해상도로 복제해 흐리게 스크린 합성한 레이어. 원본 픽셀에는 영향을 주지 않아 잔상·누적 효과가 그대로 유지됩니다 (다크 테마)
- **감상 모드**: UI를 모두 숨기고 전체 화면으로 작품만 감상. 작품이 바뀔 때마다 미술관 캡션이 천천히 떠올랐다 사라집니다
- **전시 투어**: 24초마다 다음 작품으로 넘어가며, 매 작품을 처음 상태부터 다시 펼쳐 보여줍니다
- **작품 저장**: 지금 이 순간의 캔버스를 빛 번짐과 서명(작품명·창안자)을 담은 PNG로 저장
- **단축키**: `←` `→` 작품 이동 · `Space` 재생/정지 · `R` 초기화 · `F` 감상 모드 · `T` 전시 투어 · `B` 빛 번짐 · `S` 작품 저장 · `L` 한/영 전환

---

## 24대 알고리즘 갤러리

| 01. 푸리에 원궤적 (Fourier Epicycles) | 02. 보이드 군집 (Craig Reynolds' Boids) |
| :---: | :---: |
| ![Fourier Epicycles](./screenshots/01-fourier-epicycles.png) | ![Boids Flocking](./screenshots/02-boids-flocking.png) |
| 모든 닫힌 곡선을 회전하는 원들의 합으로 분해·재구성 (직접 그리기 지원) | 분리·정렬·응집 단 3개 규칙에서 창발하는 군집 비행과 실시간 힘 벡터 |

| 03. A* 탐색 파동 (A* Pathfinding) | 04. 튜링 반응-확산 (Gray-Scott PDE) |
| :---: | :---: |
| ![A* Pathfinding](./screenshots/03-astar-pathfinding.png) | ![Reaction-Diffusion](./screenshots/04-turing-reaction-diffusion.png) |
| 가중치 `w`로 다익스트라 ↔ A* ↔ 탐욕 탐색 파동을 실시간 비교 | 두 화학 물질의 확산 방정식으로 산호·세포분열·지문 무늬 생성 |

| 05. 정렬의 선율 (Symphony of Sorting) | 06. 보로노이 & 로이드 이완 (Voronoi & Lloyd) |
| :---: | :---: |
| ![Symphony of Sorting](./screenshots/05-sorting-symphony.png) | ![Voronoi & Lloyd](./screenshots/06-voronoi-lloyd.png) |
| 퀵·병합·힙·기수 정렬을 방사형 색상환과 펜타토닉 사운드로 시각화 | 보로노이 분할, 쌍대 들로네 삼각분할, 로이드 이완을 통한 결정 정렬 |

| 07. 만델브로트 & 줄리아 집합 (Fractals) | 08. 콘웨이 생명 게임 (Game of Life) |
| :---: | :---: |
| ![Mandelbrot & Julia](./screenshots/07-mandelbrot-julia.png) | ![Conway's Game of Life](./screenshots/08-conway-game-of-life.png) |
| 클릭 확대 만델브로트 탐험 및 실시간 복소 상수 `c` 줄리아 집합 변형 | 잔광 효과로 감상하는 고스퍼 글라이더 건, 펄사, R-펜토미노 |

| 09. 파동 함수 붕괴 (Wave Function Collapse) | 10. L-시스템 프랙탈 (L-Systems) |
| :---: | :---: |
| ![Wave Function Collapse](./screenshots/09-wave-function-collapse.png) | ![L-System Fractals](./screenshots/10-lsystem-fractal.png) |
| 중첩 엔트로피와 AC-3 제약 전파로 트루셰 아치·회로·미궁을 절차적 생성 | 문자열 치환 문법으로 드래곤 커브·힐베르트 곡선·프랙탈 나무 생성 |

| 11. 이중 진자 나비효과 (RK4 Chaos) | 12. 최소 신장 트리 (Prim & Kruskal MST) |
| :---: | :---: |
| ![Double Pendulum Chaos](./screenshots/11-double-pendulum-chaos.png) | ![Minimum Spanning Tree](./screenshots/12-minimum-spanning-tree.png) |
| 0.025° 차이로 투하한 18개 이중 진자의 룬게-쿠타(RK4) 카오스 발산 | 프림(씨앗 성장)과 크루스칼(전역 병합)이 동일한 최적 비용에 수렴 |

| 13. 황금각 잎차례 (Vogel's Phyllotaxis) | 14. 쿠라모토 동기화 (Kuramoto Fireflies) |
| :---: | :---: |
| ![Golden-Angle Phyllotaxis](./screenshots/13-golden-angle-phyllotaxis.png) | ![Kuramoto Synchronization](./screenshots/14-kuramoto-fireflies.png) |
| 씨앗마다 137.508°씩 돌기만 해도 빈틈없는 피보나치 나선 해바라기 — 0.04°만 어긋나도 붕괴 | 서로의 박자에 살짝 맞추는 반딧불이 수백 마리가 임계 결합을 넘는 순간 하나의 맥박으로 |

| 15. 모래더미 모형 (Abelian Sandpile) | 16. 로렌츠 끌개 (Lorenz Attractor) |
| :---: | :---: |
| ![Abelian Sandpile](./screenshots/15-abelian-sandpile.png) | ![Lorenz Attractor](./screenshots/16-lorenz-attractor.png) |
| "4알이면 무너진다" 한 줄의 규칙이 그리는 네 겹 만다라와 크기 없는 눈사태 | 1e‑5 차이로 출발한 궤적들이 나비 날개 양쪽으로 갈라지는 3D 기묘한 끌개 |

| 17. 유클리드 리듬 (Euclidean Rhythms) | 18. 점균 네트워크 (Physarum Networks) |
| :---: | :---: |
| ![Euclidean Rhythms](./screenshots/17-euclidean-rhythms.png) | ![Physarum Networks](./screenshots/18-physarum-networks.png) |
| 유클리드 호제법으로 트레시요·싱킬로·서아프리카 종 리듬을 만드는 소리 나는 만다라 | 수만 마리 에이전트의 흔적이 잎맥·거품·도쿄 철도망 같은 수송망으로 자라남 |

| 19. 랭턴의 개미 (Langton's Ant) | 20. 울람 나선 (Ulam's Prime Spiral) |
| :---: | :---: |
| ![Langton's Ant](./screenshots/19-langtons-ant.png) | ![Ulam Spiral](./screenshots/20-ulam-prime-spiral.png) |
| 약 1만 걸음의 혼돈 끝에 스스로 "고속도로"를 짓기 시작하는 개미와 다색 변형 규칙 | 나선으로 적은 정수에서 소수만 밝히면 떠오르는 대각선, 오일러 n² + n + 41 강조 |

| 21. 펜로즈 타일링 (Penrose P3 Rhombs) | 22. 확산 제한 응집 (DLA) |
| :---: | :---: |
| ![Penrose Tiling](./screenshots/21-penrose-tiling.png) | ![Diffusion-Limited Aggregation](./screenshots/22-diffusion-limited-aggregation.png) |
| 두 마름모만으로 평면을 채우되 결코 반복하지 않는 5회 대칭 — 장식 곡선이 닫힌 고리로 | 무작위로 걷다 달라붙는 입자들이 산호·번개·서리 같은 프랙탈(D ≈ 1.7)로 |

| 23. 담금질 기법 (Simulated Annealing TSP) | 24. 클라드니 도형 (Chladni Figures) |
| :---: | :---: |
| ![Simulated Annealing](./screenshots/23-simulated-annealing.png) | ![Chladni Figures](./screenshots/24-chladni-figures.png) |
| 뜨거울 땐 나쁜 선택도 받아들이며 식어 가는 외판원 경로가 결정처럼 굳어짐 | 진동판 위 모래 수만 알이 움직이지 않는 마디선으로 모여 소리의 모양을 그림 |

---

## 실행 및 Vercel 배포

### 로컬 실행

별도 빌드 과정이 필요 없습니다. `index.html`을 브라우저에서 바로 열거나 정적 서버로 실행하세요.

```bash
npx serve .
```

### Vercel 배포

1. 상단의 **Deploy with Vercel** 버튼을 클릭하거나 [Vercel Dashboard](https://vercel.com/new)에서 이 저장소를 Import하세요.
2. 또는 Vercel CLI로 바로 배포할 수 있습니다:

```bash
npx vercel --prod
```
