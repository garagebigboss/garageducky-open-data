<!-- Public version of KHEG_MAP_VERIFICATION.md (V6 map verification notes, Korean). One quotation from the operator's 2007 master plan was replaced by its facts in our own words (REDACTIONS.json). -->
# KHEG Map Verification (V6)

생성: 2026-12-09 01:04 EST. 공항: Herlong Recreational (HEG/KHEG), ARP 30.27778583, -81.80594555, 표고 85.9 ft.

## 1. 비교 방식

- **위치 기준**: FAA NASR(2026-11-26)의 측량된 활주로 끝점(2022-07-07 측량)과 ARP.
- **정합 검증**: 지리참조된 USDA NAIP 영상(2023-01-27, 0.6 m 전체 / 0.3 m 세부)에서 포장 단면을 자동으로 측정했습니다(활주로 20 m 간격, 유도로 10 m 간격).
- **명칭**: 운영기관 JAA 마스터플랜(2007)을 썼습니다. FAA Chart Supplement와 d-TPP 공항 스케치는 축척이 없어서 배치 확인용으로만 썼고, 지도 위에 겹치지 않았습니다.
- 좌표계: +proj=tmerc +lat_0=30.27778583 +lon_0=-81.80594555 +k=1 +x_0=0 +y_0=0 +ellps=GRS80 +units=m +no_defs. transverse Mercator centred on the ARP; x east, y true north, metres; scale error < 0.01 % within the field.

## 2. 활주로

| 활주로 | 공표 길이×폭 | NASR 끝점 간 거리 - 공표 길이 | NAIP 방위 편차 | NAIP 중심선 편차 중앙값 | NAIP 포장 폭 중앙값 | 상태 |
|---|---|---|---|---|---|---|
| 07/25 | 4001×100 ft | -0.6 ft | +0.01° | 0.65 m | 31.8 m | VERIFIED |
| 11/29 | 3500×100 ft | -0.3 ft | -0.02° | 0.25 m | 31.5 m | VERIFIED |

활주로 관계: 포장 교차 False, 연장 중심선 교점은 RWY 11 끝에서 서쪽으로 152.5 m, RWY 11 끝과 07/25 중심선 사이 수직거리 107.9 m, 포장 간격 81.8 m. JAA 2007 요지: 물리적으로 교차하지 않지만 간격이 좁고 안전구역이 겹쳐 운영상 교차 활주로로 취급 [원문 인용 삭제, REDACTIONS.json].

## 3. 유도로

| Feature | 명칭 | 명칭 상태 | 지오메트리 상태 | NAIP 폭 중앙값 | NAIP 중심 편차 중앙값 |
|---|---|---|---|---|---|
| TWY_A | A | VERIFIED | VERIFIED | 12.3 m | 0.45 m |
| TWY_B | B | VERIFIED | VERIFIED | 11.4 m | 0.45 m |
| TWY_C | C | VERIFIED | VERIFIED | 12.0 m | 0.6 m |
| TWY_D | D | VERIFIED | VERIFIED | 12.0 m | 0.75 m |
| TWY_E | E | VERIFIED | VERIFIED | 9.9 m | 0.3 m |
| TWY_CONN_RAMP_B_NORTH | - | UNKNOWN | HIGH_CONFIDENCE_INFERRED | - m | - m |
| TWY_CONN_SOUTH_OF_RWY_AT_B | - | UNKNOWN | VERIFIED | 11.4 m | 0.75 m |
| TWY_CONN_RWY11 | - | UNKNOWN | HIGH_CONFIDENCE_INFERRED | - m | - m |
| TWY_CONN_WEST_RAMP | - | UNKNOWN | HIGH_CONFIDENCE_INFERRED | 15.9 m | 0.3 m |
| TWY_CONN_EAST_RAMP | - | UNKNOWN | HIGH_CONFIDENCE_INFERRED | 18.0 m | 0.75 m |
| TAXILANE_S | - | UNKNOWN | UNKNOWN | - m | - m |

- TWY A 서쪽 끝: OSM과 영상의 최대 편차가 7.5 m여서, 0.3 m 영상의 도색 중심선으로 다시 디지타이즈했습니다. (painted centreline digitised on NAIP 0.3 m (2023-01-27); OSM vertices 0-3 replaced)
- TWY B 위치: RWY 25 시단에서 1620 ft (JAA: approximately 1,800 ft (with existing fillets)), 길이 578 ft (JAA: approximately 500 ft).
- TWY A와 활주로 중심선 간격 중앙값: 160.8 m (JAA: 500 ft = 152.4 m).
- 유도로 명칭 A–E: FAA 차트에는 표기가 없고, OSM에는 ref 태그가 없습니다. 운영기관 문서(2007, 그림 출처 2005)로 VERIFIED 처리했습니다. 더 최신 자료에서 반대 근거는 찾지 못했습니다.

## 4. Ramp / Run-up / Holding Position

| Apron | 면적 (OSM) | JAA 2007 면적 | NAIP 포장 비율 (내부) |
|---|---:|---:|---:|
| West Ramp | 24266 m² | 11706 m² | 0.975 |
| East Ramp | 13761 m² | 12542 m² | 0.915 |

| Run-up | 면적 | NAIP 포장 비율 | OSM-유도로 틈 | 상태 |
|---|---:|---:|---:|---|
| RUNUP_RWY07 | 1026 m² | 0.978 | 2.73 m (보정) | HIGH_CONFIDENCE_INFERRED |
| RUNUP_RWY25 | 934 m² | 1.0 | 1.05 m (보정) | HIGH_CONFIDENCE_INFERRED |
| RUNUP_RWY29 | 1013 m² | 0.975 | 4.55 m (보정) | HIGH_CONFIDENCE_INFERRED |

- Holding position: HOLD_RWY07_TWY_A_END — 활주로 중심선까지 198 ft, 표시 폭 12.3 m, 방향 , HOLD_RWY0725_TWY_B — 활주로 중심선까지 198 ft, 표시 폭 11.4 m, 방향 . 실선 2줄은 유도로 쪽, 점선 2줄은 활주로 쪽입니다. 0.3 m 영상에서 확인했습니다.
- Run-up: JAA는 RWY 7, 25, 29에 전용 Run-up area가 있다고 적었습니다(RWY 11은 없음). 영상에서 해당 위치에 포장 패드가 보이고 OSM에도 'Run-Up Area' 태그가 있습니다. FAA 차트에는 표시가 없어서 **HIGH_CONFIDENCE_INFERRED**로 분류했습니다(넓은 포장이 있다는 사실만으로 확정하지 않음).
- Ramp: West/East Ramp 명칭과 포장은 VERIFIED입니다. 4946T가 실제로 쓰는 계류 위치는 확인할 수 없어서, 영상 속 출발 지점은 **예시**입니다.

## 5. 미확인 / 추정 / 단순화

- Taxiway designators come from the operator's 2007 master plan (Figure 2-12 dated 2005); current FAA charts publish no taxiway names. Not contradicted by any newer source found.
- The RWY 07 run-up pad location is inferred (paved pad in NAIP 2023 + OSM tag + JAA statement that RWY 7 has a dedicated run-up area); its use in practice is not published.
- Holding position markings are positioned from NAIP 2023 imagery; sign legends could not be read.
- Imagery is dated 2023-01-27; any construction after that date is not represented.
- Closed runway outlines are approximate (digitised by eye on 0.6 m imagery).
- Building footprints are from OSM and only visually checked.
- Runway markings are simplified (centreline, designators); threshold bars and edge lights are not drawn.
- 단순화: 활주로 시단 바, 등화, 표지판은 그리지 않았습니다. 유도로 포장은 OSM 중심선에 NAIP 측정 폭을 버퍼로 준 형태라 필렛 모양이 근사치입니다.
- 사용하지 않음: 라이선스가 확인되지 않은 상용 위성지도(Google/Bing/Apple 등). 지도 패널은 모두 벡터로 렌더링했고, 외부 이미지를 영상에 넣지 않았습니다.

## 6. Owner 확인 (지도 미리보기 D/E에 ①②③으로 표시)

1. ① 4946T가 실제로 쓰는 Ramp / tie-down 위치 (현재 West Ramp 안의 예시 지점)
2. ② RWY 07 Run-up pad의 실제 사용 여부와 위치
3. ③ (선택) 현재 TWY A 표지 명칭 — Ramp 출구 부근
