<p align="center"><img src="./screenshots/overture.webp" alt="서곡: 빛 알갱이가 해바라기의 황금각 배열로 모인 첫 화면" /></p>

# 알고리즘의 미학 — The Beauty of Algorithms

> **English:** an interactive, zero-dependency exhibition of twenty-four beautiful algorithms. The site opens in English by default; switch to Korean with the **English / 한국어** switch, the `L` key, or `?lang=ko`.

세상에 알려진 가장 아름다운 **24가지 알고리즘**을 직접 만지고, 변형하고, 실시간으로 체험할 수 있는 **무의존성(Zero-Dependency) 인터랙티브 웹 전시관**입니다.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/knoxxr/beauty-of-algorithms)

---

## 관람 순서

1. **서곡**: 첫 화면에서 빛 알갱이 수만 개가 푸리에 원궤적, 황금각 해바라기, 로렌츠 끌개, 클라드니 도형, 펜로즈 타일링, 부다브로트, L-시스템, DLA의 형상을 차례로 지나갑니다. 알갱이는 늘거나 줄지 않고 규칙만 바뀝니다. 그림 파일이 아니라 브라우저가 알고리즘을 직접 돌려 얻은 좌표입니다. 화면을 누르면 다음 형상으로, 작품 이름을 누르면 그 작품의 전시실로 갑니다
2. **전시실**: 작품 하나가 화면을 채웁니다. 아래에 명제표와 24점의 필름 스트립이, 옆에 조작 패널과 해설이 있습니다. `N` 키로 해설을 접으면 작품이 벽 전체를 씁니다
3. **전시 벽**: 24점이 도판으로 걸려 있습니다. 조화 · 창발 · 기하학 · 카오스 · 질서 가운데 하나를 고르면 그 원리를 품은 작품만 남고, 전시 투어도 그 작품들만 돕니다

![전시실: 보로노이와 로이드 이완](./screenshots/room.webp)

## 특징

- **빌드도 의존성도 없음**: `index.html` 하나에 모든 코드가 들어 있습니다. HTML5 Canvas, WebGL2, CSS, JavaScript만 쓰고 외부 CDN이나 프레임워크는 부르지 않습니다. 글꼴과 도판도 저장소 안에 있습니다
- **직접 만지는 작품**: 자유 곡선 그리기(푸리에), 장애물과 출발·도착점 옮기기(A*), 화학 물질 붓(튜링 패턴), 씨앗 추가와 이동(보로노이), 클릭 확대(만델브로트), 글라이더 발사(생명 게임), 수동 붕괴(WFC) 등
- **밤과 낮**: 다크 테마에서는 빛이 더해지고, 라이트 테마에서는 같은 알갱이가 종이 위의 잉크가 됩니다. 선택은 브라우저에 기억됩니다
- **한/영 전환 (기본 영어)**: **English / 한국어** 스위치나 `L` 키로 전환합니다. `?lang=ko`로 한국어 페이지를 바로 열 수 있습니다
- **딥링크**: `?tab=fourier`, `?tab=pendulum`, `?tab=wfc` 등으로 특정 작품을 바로 엽니다
- **작품 설명**: 창안자와 연도, 원리, 단순한 규칙과 거기서 피어나는 것의 대조, 푸리에·튜링·망델브로·푸앵카레·데이크스트라 등이 남긴 문장
- **감상 모드**: 조작 화면과 캔버스 안 계기판까지 숨기고 작품만 전체 화면으로 봅니다
- **전시 투어**: 24초마다 다음 작품으로 넘어가며, 매 작품을 처음부터 다시 펼칩니다
- **빛 번짐(Bloom)**: 작품을 흐리게 겹친 별도 레이어입니다. 원본 픽셀은 바뀌지 않습니다 (다크 테마)
- **작품 저장**: 지금 이 순간의 캔버스를 작품명과 창안자를 넣은 PNG로 저장합니다
- **배려**: 화면에 보이지 않는 작품은 그리지 않습니다. `동작 줄이기` 설정에서는 서곡이 정지 화면으로 바뀌고, WebGL2가 없으면 도판이 대신 걸립니다
- **단축키**: `←` `→` 작품 이동 · `Space` 재생/정지 · `R` 초기화 · `F` 감상 모드 · `T` 전시 투어 · `N` 해설 접기 · `B` 빛 번짐 · `S` 작품 저장 · `L` 한/영 전환

---

## 24대 알고리즘 갤러리

| 01. 푸리에 원궤적 (Fourier Epicycles) | 02. 보이드 군집 (Craig Reynolds' Boids) |
| :---: | :---: |
| ![Fourier Epicycles](./plates/fourier.webp) | ![Boids Flocking](./plates/boids.webp) |
| 모든 닫힌 곡선을 회전하는 원들의 합으로 분해·재구성. 안쪽 원들이 그리는 밑그림까지 함께 보임 | 분리·정렬·응집 단 3개 규칙에서 창발하는 군집 비행과 실시간 힘 벡터 |

| 03. A* 탐색 파동 (A* Pathfinding) | 04. 튜링 반응-확산 (Gray-Scott PDE) |
| :---: | :---: |
| ![A* Pathfinding](./plates/astar.webp) | ![Reaction-Diffusion](./plates/turing.webp) |
| 가중치 `w`로 다익스트라 ↔ A* ↔ 탐욕 탐색 파동을 실시간 비교 | 두 화학 물질의 확산 방정식으로 산호·세포분열·지문 무늬 생성 |

| 05. 정렬의 선율 (Symphony of Sorting) | 06. 보로노이 & 로이드 이완 (Voronoi & Lloyd) |
| :---: | :---: |
| ![Symphony of Sorting](./plates/sorting.webp) | ![Voronoi & Lloyd](./plates/voronoi.webp) |
| 퀵·병합·힙·기수 정렬을 방사형 색상환과 펜타토닉 사운드로 시각화 | 보로노이 분할, 쌍대 들로네 삼각분할, 로이드 이완을 통한 결정 정렬 |

| 07. 만델브로트 & 줄리아 집합 (Fractals) | 08. 콘웨이 생명 게임 (Game of Life) |
| :---: | :---: |
| ![Mandelbrot & Julia](./plates/fractal.webp) | ![Conway's Game of Life](./plates/life.webp) |
| 클릭 확대 만델브로트 탐험 및 실시간 복소 상수 `c` 줄리아 집합 변형 | 잔광 효과로 감상하는 고스퍼 글라이더 건, 펄사, R-펜토미노 |

| 09. 파동 함수 붕괴 (Wave Function Collapse) | 10. L-시스템 프랙탈 (L-Systems) |
| :---: | :---: |
| ![Wave Function Collapse](./plates/wfc.webp) | ![L-System Fractals](./plates/lsystem.webp) |
| 중첩 엔트로피와 AC-3 제약 전파로 트루셰 아치·회로·미궁을 절차적 생성 | 문자열 치환 문법으로 드래곤 커브·힐베르트 곡선·프랙탈 나무 생성 |

| 11. 이중 진자 나비효과 (RK4 Chaos) | 12. 최소 신장 트리 (Prim & Kruskal MST) |
| :---: | :---: |
| ![Double Pendulum Chaos](./plates/pendulum.webp) | ![Minimum Spanning Tree](./plates/mst.webp) |
| 0.025° 차이로 투하한 60개 이중 진자. 한 줄기 흰빛이 갈라지며 무지개를 장노출로 그림 | 프림(씨앗 성장)과 크루스칼(전역 병합)이 동일한 최적 비용에 수렴 |

| 13. 황금각 잎차례 (Vogel's Phyllotaxis) | 14. 쿠라모토 동기화 (Kuramoto Fireflies) |
| :---: | :---: |
| ![Golden-Angle Phyllotaxis](./plates/phyllotaxis.webp) | ![Kuramoto Synchronization](./plates/kuramoto.webp) |
| 씨앗마다 137.508°씩 돌기만 해도 빈틈없는 피보나치 나선 해바라기 — 0.04°만 어긋나도 붕괴 | 서로의 박자에 살짝 맞추는 반딧불이 수백 마리가 임계 결합을 넘는 순간 하나의 맥박으로 |

| 15. 모래더미 모형 (Abelian Sandpile) | 16. 로렌츠 끌개 (Lorenz Attractor) |
| :---: | :---: |
| ![Abelian Sandpile](./plates/sandpile.webp) | ![Lorenz Attractor](./plates/lorenz.webp) |
| "4알이면 무너진다" 한 줄의 규칙이 그리는 네 겹 만다라와 크기 없는 눈사태 | 1e‑5 차이로 출발한 궤적들이 나비 날개 양쪽으로 갈라지는 3D 기묘한 끌개 |

| 17. 유클리드 리듬 (Euclidean Rhythms) | 18. 점균 네트워크 (Physarum Networks) |
| :---: | :---: |
| ![Euclidean Rhythms](./plates/euclid.webp) | ![Physarum Networks](./plates/physarum.webp) |
| 유클리드 호제법으로 트레시요·싱킬로·서아프리카 종 리듬을 만드는 소리 나는 만다라 | 수만 마리 에이전트의 흔적이 잎맥·거품·도쿄 철도망 같은 수송망으로 자라남 |

| 19. 랭턴의 개미 (Langton's Ant) | 20. 울람 나선 (Ulam's Prime Spiral) |
| :---: | :---: |
| ![Langton's Ant](./plates/langton.webp) | ![Ulam Spiral](./plates/ulam.webp) |
| 약 1만 걸음의 혼돈 끝에 스스로 "고속도로"를 짓기 시작하는 개미와 다색 변형 규칙 | 나선으로 적은 정수에서 소수만 밝히면 떠오르는 대각선, 오일러 n² + n + 41 강조 |

| 21. 펜로즈 타일링 (Penrose P3 Rhombs) | 22. 확산 제한 응집 (DLA) |
| :---: | :---: |
| ![Penrose Tiling](./plates/penrose.webp) | ![Diffusion-Limited Aggregation](./plates/dla.webp) |
| 두 마름모만으로 평면을 채우되 결코 반복하지 않는 5회 대칭 — 장식 곡선이 닫힌 고리로 | 무작위로 걷다 달라붙는 입자들이 산호·번개·서리 같은 프랙탈(D ≈ 1.7)로 |

| 23. 담금질 기법 (Simulated Annealing TSP) | 24. 클라드니 도형 (Chladni Figures) |
| :---: | :---: |
| ![Simulated Annealing](./plates/annealing.webp) | ![Chladni Figures](./plates/chladni.webp) |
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

---

## 폴더

| 위치 | 내용 |
| --- | --- |
| `index.html` | 전시 전체: 화면, 24개 작품, 서곡 |
| `plates/`, `thumbs/` | 실제 작품 화면을 찍은 도판(1200×750)과 필름 스트립용 축소판 |
| `fonts/` | Old Standard TT, 고운바탕 (SIL Open Font License 1.1, 라이선스 전문 포함). `index.html`에 쓰인 글자만 남긴 서브셋이므로, 문구를 바꾸면 새 글자는 시스템 글꼴로 보입니다 |
| `icons/` | 파비콘과 홈 화면 아이콘. 반지름 2인 원이 반지름 5인 원 둘레를 구를 때 한 점이 그리는 에피트로코이드 |
