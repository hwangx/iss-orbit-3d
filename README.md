# ISS 3D orbit simulator

지구 자전·공전(계절)·밤낮·지상 경로를 반영한 ISS 궤도 3D 시각화.

**Live: https://hwangx.github.io/iss-orbit-3d/**

- 위치 계산: SGP4 (satellite.js). 궤도 자료: CelesTrak (NORAD 25544) — 2시간에 한 번 이하로 자동 갱신하고, 받지 못하면 내장 자료를 쓴다
- 텍스처(`textures/`): 지구 낮·밤 — NASA Blue Marble / Earth at Night (three-globe 예제 이미지) · 구름 — [Solar System Scope](https://www.solarsystemscope.com/textures/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), 옅은 부분을 투명하게 바꿔 사용)
- 지명과 좌표(ISS 시점의 도시·나라·바다 이름): [Natural Earth](https://www.naturalearthdata.com/) (퍼블릭 도메인)
- ISS 시점의 세밀한 땅 그림: NASA GIBS (Blue Marble Shaded Relief and Bathymetry) — We acknowledge the use of imagery provided by services from NASA's Global Imagery Browse Services (GIBS), part of NASA's Earth Science Data and Information System (ESDIS).
- `index.html` — WebGL 실사 지구 (인터넷 필요) · `iss_orbit_3d.html` — 의존성 없는 오프라인 버전 (간이 계산식)
