# 미먼 → PlayMCP(카카오) MCP 서버 — 작업 핸드오프

> 목표: 기존 미먼(공기질 노출 분석기)을 **카카오 PlayMCP에 출품**할 수 있도록 MCP 서버로
> 노출. 웹 프론트/REST API는 그대로 두고 MCP 계층만 얹는 방식.
> 최종 갱신: 2026-07-10

## 1. 현재 상태 — 한눈에

| 항목 | 상태 |
|---|---|
| MCP 엔드포인트 (Render) | ✅ 라이브 `https://mimeon.onrender.com/mcp` (뒤 슬래시 `/mcp/`도 동작) |
| MCP tool 6종 | ✅ 배포됨 (`get_started` 추가됨) |
| 카카오 지오코딩 (`강남역`→좌표) | ✅ 작동 (`KAKAO_REST_API_KEY` 필요) |
| PlayMCP 규격 (Streamable HTTP/stateless/annotations) | ✅ 충족 |
| 랭킹 영구 저장 (Render 디스크) | ✅ **해결됨** (아래 3번 참고) |
| 서버 안정성 (DB 오류로 안 죽음) | ✅ 수정됨 |
| **tool description에 서비스명 포함** | ✅ **해결됨 — 이번 세션** (아래 9번) |
| **카카오클라우드 배포 (예선 접수 필수)** | ⬜ **미완 — 최우선 할 일** (아래 10번) |
| **PlayMCP 콘솔에 실제 등록** | ⬜ 미완 (카카오클라우드 엔드포인트로) |
| MCP Inspector 사전 점검 | ⬜ 권장 (미실행) |

> ⚠️ **1차 예선 반려됨 (2026-07-10).** 두 가지 사유: (a) tool description에 서비스명 누락 → **해결 완료**,
> (b) **카카오클라우드에 배포된 엔드포인트 필수** → **미해결, 최우선**. Render URL로는 접수 불가. 9·10번 참고.

## 2. 아키텍처 / 핵심 결정

- **웹 프론트엔드·기존 REST API·service 로직은 무변경.** MCP는 별도 채널로 공존.
- MCP 서버는 **FastMCP**로 작성해 기존 FastAPI 앱의 `/mcp`에 마운트. lifespan 결선은
  [backend/app/main.py](../backend/app/main.py).
- **Stateless** (PlayMCP 권장, no session). `mcp.http_app(path="/", stateless_http=True)`.
- **결과는 정제된 마크다운 텍스트**로 반환 (API 원본 X, 크기 최소화 — PlayMCP 권장).
- **지오코딩은 서버에서**: 채팅엔 지도 UI가 없으므로 `address`("강남역")를 카카오 Local API로
  좌표 변환. 최상위 후보 자동선택 + 어떤 곳으로 해석했는지 결과에 명시(투명성). 좌표도 병행 지원.
- **시간/자연어 파싱은 호스트(카카오) LLM 담당** — 우리 tool은 정수(start_hour/end_hour) 스키마 +
  검증만. 우리 서버는 LLM을 호출하지 않음.
- 버전 정합: `fastapi 0.115→0.139`, `fastmcp 2.14.7` 추가. (starlette 1.3.x 충돌 해소)

## 3. 랭킹 영속화 이슈 — 해결 경위 (중요)

- 증상: Render 재배포마다 랭킹 데이터 소실.
- 원인: `MIMEON_DB_PATH` 환경변수가 **`/var/data`(디렉터리)** 로 잘못 설정 → SQLite가 폴더를
  DB로 열려다 `unable to open database file` → **startup 크래시 루프**.
- 조치:
  1. [main.py](../backend/app/main.py) lifespan에서 `init_ranking_db()` 실패를 **비치명적** 처리
     (DB 문제로 서버 전체가 죽지 않음).
  2. 진단 엔드포인트 **`GET /api/diag`** 추가 → 실제 DB 경로·쓰기가능·영구디스크 여부 확인.
  3. Render 대시보드 Environment 탭에서 `MIMEON_DB_PATH`를 **`/var/data/mimeon.db`(파일)** 로 수정.
- 확인된 최종 diag 결과: `effective_db_path=/var/data/mimeon.db`, `db_dir_writable=true`,
  `on_persistent_disk=true`, `ranking_error` 없음. → **5GB 영구 디스크에 정상 저장.**

## 4. MCP Tool 5종

| Tool | readOnly | 설명 |
|---|---|---|
| `get_started()` | ✅ | 미세먼지/치매 키워드 첫 반응 안내 문구 (대화 초입에 먼저 호출) |
| `get_air_quality(address\|lat\|lon, data_term)` | ✅ | 장소명/주소(또는 좌표)→최근접 측정소 실시간 공기질 |
| `get_air_quality_by_station(station_name, data_term)` | ✅ | 측정소명으로 실시간 공기질 |
| `analyze_dementia_risk(locations)` | ✅ | 생활공간(≤3)→20년 누적 치매위험 리포트 (+랭킹 CTA) |
| `get_clean_air_ranking(limit)` | ✅ | 클린에어 랭킹 조회 — 공기 깨끗한 지역·참여자 순위 |
| `submit_to_ranking(nickname, locations)` | ❌ | 분석 후 닉네임으로 랭킹 등록 (좌표 비공개) |

- 정의: [backend/app/mcp_server.py](../backend/app/mcp_server.py)
- 지오코딩: [backend/app/services/geocode.py](../backend/app/services/geocode.py)
- 스모크 테스트: `backend/scripts/mcp_smoke_test.py` (포트만 맞춰 실행)

## 5. 환경변수 (Render + 로컬 `.env`)

| 키 | 용도 | 비고 |
|---|---|---|
| `AIRKOREA_API_KEY` | 에어코리아 공기질 | 기존 |
| `KAKAO_REST_API_KEY` | 서버 지오코딩 | **프론트 JS 키와 다른 REST API 키** (카카오 콘솔→앱키→REST API 키) |
| `MIMEON_DB_PATH` | 랭킹 DB 경로 | **반드시 `/var/data/mimeon.db`** (파일). `/var/data`(폴더)로 넣으면 안 됨 |
| `VITE_KAKAO_MAP_KEY` | 프론트 지도 JS 키 | 기존 |
| `CORS_ORIGINS` | | 기존 |

- `kakao/map_api.txt`의 키는 **JS 키**(브라우저 전용, 서버 지오코딩엔 못 씀).

## 6. 다음에 할 일 (우선순위)

0. **🔴 최우선: 카카오클라우드로 MCP 서버 이전** — 10번 섹션 참고. Render 엔드포인트로는 예선 접수 불가.
1. **PlayMCP 개발자 콘솔에 등록** — 새 MCP 서버 등록 → endpoint는 **카카오클라우드 URL** (Render 아님).
   - 등록 전 **MCP Inspector**로 점검: `npx @modelcontextprotocol/inspector` → Streamable HTTP.
   - tool/서버 이름에 "kakao" 금지(현재 없음). 카카오가 prefix 자동 부여.
   - 심사 통과 후 **가시성을 '전체 공개'로 변경** → [Player 예선 참여] 버튼 클릭(1회만 가능).
2. **실사용 후 피드백 반영** (사용자가 직접 써보는 중):
   - 시간 파싱 정확도 — 호스트 LLM이 "9시~6시"를 잘 못 바꾸면 description 강화 or 하이쿠 폴백.
   - 지번주소가 엉뚱한 POI로 가면 → address형 입력은 주소검색 우선하도록 `geocode.py` 조정.
   - 마크다운이 카카오톡에서 밋밋하면 → **위젯(widget) JSON**으로 리치 카드화 (PlayMCP 지원).
3. **랭킹 생존 테스트** — 실제 등록→Render 재배포→조회로 영구저장 최종 확인 (운영 보드 오염 주의).
4. (선택) `GET /api/diag` 는 운영 진단용 — 필요 없어지면 제거.

## 7. 로컬 개발/검증 메모

```bash
cd backend
./.venv/Scripts/python.exe -m uvicorn app.main:app --port 8000
# 다른 터미널:
PYTHONIOENCODING=utf-8 PYTHONUTF8=1 ./.venv/Scripts/python.exe scripts/mcp_smoke_test.py  # 포트 수정
```
- Windows 콘솔은 cp949라 한글/이모지 출력 시 `PYTHONIOENCODING=utf-8 PYTHONUTF8=1` 필요.
- 배포: `git push origin main` → Render 자동 재배포. 빌드 수 분 + Free/Starter 콜드스타트 10~30초.

## 8. 이번 작업 커밋

```
1b692ca fix: 랭킹 DB 초기화 실패가 서버 전체를 죽이지 않도록 방어
e1169b8 fix: 영속화 진단 엔드포인트 추가 + stateless_http 위치 정리
4d45a68 feat: MCP 랭킹 tool 추가 — 클린에어 랭킹 조회·등록
43b2581 feat: PlayMCP용 MCP 서버 추가 — 공기질·치매위험 tool 3종 + 카카오 지오코딩
```

## 9. 1차 반려 대응 — tool description 서비스명 (2026-07-10, 해결)

- **반려 사유**: PlayMCP 심사 시스템이 각 tool의 description에 **정확한 서비스명 문자열**
  `미먼 - 미세먼지 영향 종합 레포트` 가 포함됐는지 검사. 기존엔 `미먼(Mimeon)`으로만 표기되어 반려됨.
  (반려된 6개 tool: get_started / get_air_quality / get_air_quality_by_station /
  analyze_dementia_risk / get_clean_air_ranking / submit_to_ranking)
- **조치**: [mcp_server.py](../backend/app/mcp_server.py)의 6개 tool docstring 첫머리에
  `[미먼 - 미세먼지 영향 종합 레포트]` 를 삽입. `grep` 으로 6회 등장 확인 완료.
- **주의**: 아직 커밋/배포 안 함. 카카오클라우드 이전(10번)과 함께 배포 후, 갱신된 description을
  심사 시스템이 다시 읽도록 **서버 재배포 필수**.

## 10. 카카오클라우드 배포 요건 (2026-07-10, 미해결 — 최우선)

> 출처: [공모전 공지](https://b.kakao.com/views/PlayMCP/AGENTIC_PlAYER_10), 공식 가이드 kko.to/player10
> (노션, 로그인 리다이렉트로 전문 미열람 — **다음 세션에서 이 노션의 'MCP 서버 생성' 섹션 먼저 확인**)

- **핵심 요건**: 예선은 **카카오클라우드에서 생성된 MCP 서버 엔드포인트**로만 접수 인정.
  공지 원문: *"PlayMCP 심사 승인을 받았더라도, 카카오클라우드 엔드포인트가 아닌 다른 방식의
  신청은 참가 대상에서 제외될 수 있습니다."* → **현재 Render 배포로는 실격.**
- 인당 최대 **2개** 서버, 공모전 용도 한정. 예선 참가자에 카카오클라우드 지원(크레딧) 제공 예정
  (구체 금액 미명시, 소진 시 별도 공지).
- **예선 접수 4단계**:
  1. 카카오클라우드에서 MCP 서버(엔드포인트) 생성 — 공식 노션 가이드 절차대로
  2. PlayMCP 개발자 콘솔 '새 MCP 서버 등록'에 엔드포인트 입력 (개발 중=임시 등록 / 완성=등록 및 심사 요청)
  3. 심사 통과 후 가시성 **'나에게만 공개' → '전체 공개'** 변경
  4. 페이지 하단 **[Player 예선 참여]** 클릭 (제출 1회만 가능)
- **이전 방법 후보** (앱은 FastMCP/Python + Streamable HTTP, 컨테이너로 이전):
  - **A. 카카오클라우드 VM + Docker** (가장 간단, 추천): VM 생성→Docker→기존 이미지 실행→공인 IP+HTTPS 노출
  - **B. Kubernetes Engine(k8se) + Container Registry**: 이미지 push→K8s 배포→LoadBalancer 노출 (오버스펙)
  - ⚠️ 노션 가이드가 특정 서비스를 지정했을 수 있으니 **가이드 확인 후 방식 확정**할 것.
- **환경변수 이전 필요** (5번 표): `AIRKOREA_API_KEY`, `KAKAO_REST_API_KEY`, `MIMEON_DB_PATH`(파일 경로),
  `CORS_ORIGINS` 등. 랭킹 DB는 카카오클라우드에서도 **영구 볼륨**에 저장되도록 경로 확인 필요.
- **다음 세션 시작점**: (1) kko.to/player10 노션 'MCP 서버 생성' 섹션 확인 → 서비스(VM/K8s) 확정,
  (2) repo에 Dockerfile 유무 점검 후 카카오클라우드용 배포 준비, (3) 배포 후 9번 description 반영 확인.
