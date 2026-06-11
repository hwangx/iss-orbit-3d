# ISS 3D orbit simulator

지구 자전·공전(계절)·밤낮·지상 경로를 반영한 ISS 궤도 3D 시각화.

**Live: https://hwangx.github.io/iss-orbit-3d/**

- 궤도 요소: Celestrak TLE (NORAD 25544). 실측 추적이 아닌 시뮬레이션 — epoch에서 멀어질수록 오차 누적
- 텍스처: NASA Blue Marble / Earth at Night (three-globe 예제 이미지, CDN)
- `index.html` — WebGL 실사 지구 (인터넷 필요) · `iss_orbit_3d.html` — 의존성 없는 오프라인 버전
