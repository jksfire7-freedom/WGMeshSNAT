[README.md](https://github.com/user-attachments/files/36078804/README.md)
# WGMeshSNAT v1.0.0.0

WireGuard Mesh VPN + **1:1 SNAT 공인 IP 할당**. 두 개의 독립 프로그램으로 구성됩니다.

| 프로그램 | 실행 파일 | 역할 | 데이터 폴더 |
|---|---|---|---|
| Mesh 노드 관리자 | `WGMeshSNAT.exe` (`mesh_node_gui.py`) | VPN 접속(클라이언트 / Exit Node / 서브넷 라우터 / 릴레이 후보), SNAT 공인 IP 바인딩 | `C:\ProgramData\WGMeshSNAT\Node` |
| 코디네이션 서버 관리자 | `WGMeshSNATCoord.exe` (`coord_server_gui.py`) | 계정, Mesh IP(DHCP), L3 라우터 공인 대역, 1:1 SNAT 매핑, 릴레이, TLS | `C:\ProgramData\WGMeshSNAT\Coordinator` |

업데이트 저장소: `jksfire7-freedom/WGMeshSNAT` (각 프로그램은 자기 exe 자산을 내려받습니다. SHA-256 검증, 자동 실행 없음)

## SNAT 동작 방식
1. 외부 **L3 라우터**가 공인 대역(예: `203.0.113.0/28`)을 이 네트워크로 라우팅합니다. (NAT/라우팅 자체는 L3 라우터에서 구성)
2. 대역을 코디네이션 서버에 등록합니다: 서버 프로그램의 **SNAT 공인 IP** 탭, 또는 `POST /api/routes` (관리자 토큰 필요, `request_post_api_routes_public_ip.json` 참고).
3. 노드가 접속하면 서버가 대역에서 **중복 없이 공인 IP 1개**를 계정에 고정 할당합니다. 오프라인이어도 예약이 유지되고, 대역이 소진되면 *오프라인 계정의 예약만* 회수합니다(접속 중인 노드는 절대 빼앗지 않음).
4. 노드는 그 `/32` 를 로컬 인터페이스에 바인딩합니다(연결 해제/종료/비정상 종료 후 재시작 시 반드시 제거). 옵션으로 공인 IP 를 WireGuard Endpoint 로 광고합니다.
5. 같은 사설 LAN 에 있거나 직접 연결이 안 되는 노드는 **릴레이 경유**(WireGuard 허브-스포크: 중앙 릴레이 또는 외부 도달 가능한 겸용 노드)로 자동 전환합니다. 경로 정책: `auto_fallback` / `relay_preferred` / `direct_only`.

`/api/routes` 예:
```
curl -X POST https://<서버>:8443/api/routes -H "Authorization: Bearer <토큰>" -H "Content-Type: application/json" -d @request_post_api_routes_public_ip.json
```
## 제외 주소 · 수동 지정 · 충돌 보고
- **제외(예약) 주소**: L3 라우터 인터페이스, VRRP/HSRP, 기존 장비가 쓰는 주소를 IP / CIDR / 범위(`203.0.113.2-5`)로 등록하면 자동 할당에서 건너뜁니다. 이미 그 주소를 받은 계정은 회수되어 다음 생존 신호(≤60초)에 새 주소를 받습니다. GUI(SNAT 공인 IP 탭) 또는 `/api/routes` 의 `exclude` / `unexclude` 로 관리하고, 대역 현황 표에는 제외 개수가 반영됩니다.
- **자동 할당 + 수동 수정**: 기본은 자동 할당이며, 매핑 표에서 계정을 골라 **"IP 수동 지정"** 으로 원하는 공인 IP 를 지정할 수 있습니다(`/api/routes` 의 `assign` 도 가능). 등록된 대역의 호스트 주소여야 하고(네트워크/브로드캐스트 제외) 제외 목록에 없어야 합니다. 접속 중인 다른 계정이 쓰는 주소는 거부하고, 오프라인 계정의 예약 주소는 확인 후에만 가져옵니다. 수동 지정은 자동 회수 대상이 아니며 "자동 할당으로 되돌리기"로 해제합니다.
- **노드의 충돌 보고**: 노드가 SNAT IP 를 바인딩할 때 Windows 중복 주소 탐지(DAD)가 `Duplicate` 를 표시하면 바인딩을 되돌리고 서버에 보고(`POST /api/snat/report`)합니다. 서버는 그 주소를 **자동 제외**로 등록하고 새 주소를 즉시 돌려주며, 노드는 새 주소로 다시 바인딩합니다(최대 3회). 자기에게 할당된 주소만 보고할 수 있고 계정당 시간당 3회로 제한되어 주소 풀을 고갈시킬 수 없습니다. 자동 제외 항목은 GUI 에서 확인/삭제할 수 있습니다.
- 한계: DAD 는 같은 L2 세그먼트의 중복만 탐지합니다. L3 라우터 뒤 다른 곳에서 쓰는 주소는 제외 목록으로 직접 등록해야 합니다.

`snat_required`(기본 켜짐): 공인 대역이 없거나 소진되면 등록을 거부합니다. 끄면 SNAT IP 없이도 접속됩니다.

## v11.1.2.0 에서 가져온 기능
계정 관리(scrypt, 사용 기한, 대역폭, 클라이언트 전용 30분/1Mbps 제한) · TLS + 자체 서명 인증서 + 지문 신뢰(TOFU) · 양자내성 PSK(ML-KEM-768) · Exit Node 자동 선택/Failover · 서브넷 경로 자동 선택 · Kill Switch · MagicDNS · 접속 중 신규 피어 실시간 추가 · 계정 백업/복원(JSON+SHA-256, v11 백업 파일도 복원) · 업데이트 · 트레이/종료 정리 · 정렬/검색 표 · 관리자/Windows 11 확인 · 중복 실행 방지.

## 기존 SNAT 프로토타입 대비 수정/개선
- 문서용 대역(TEST-NET) 허용, 멀티캐스트/예약 대역 거부.
- 노드 설정에 누락돼 있던 PrivateKey 반영.
- `/api/routes` 인증 추가(관리자 토큰, 실패 횟수 제한). 토큰은 서버 프로그램에서 확인/재발급.
- SNAT IP 를 인터페이스에서 제거하지 않던 문제 수정(상태 기록 + 크래시 복구).
- 릴레이 Endpoint 교체 방식을 AllowedIPs 기반 허브-스포크로 교체.
- 방화벽 규칙 접두사 분리(`WGMeshSNAT_N_` 노드 / `WGMeshSNAT_C_` 서버), 뮤텍스/설정 키 분리.

## 빌드 / 테스트
```
build_all.bat                 # dist\WGMeshSNAT.exe, dist\WGMeshSNATCoord.exe
python tests/run_all.py       # Linux/Windows, GUI 는 offscreen
```
`version_info.txt`(노드)는 요청하신 값 그대로입니다. 서버 exe 는 구분을 위해 `version_info_coord.txt`(InternalName/OriginalFilename = `WGMeshSNATCoord`)를 사용합니다.

## 알려진 한계
- Windows 전용 동작(netsh / WireGuard 서비스 / New-NetIPAddress / QoS)은 테스트에서 가짜 객체로 대체했으며, 실제 Windows 11 + L3 라우터 환경에서의 검증은 별도로 필요합니다.
- 릴레이 경유 경로는 터널을 재구성하므로 전환 중 수 초간 통신이 끊깁니다.

## 계정 관리 ↔ SNAT 공인 IP 통합
- **"SNAT 공인 IP" 탭의 1:1 매핑 표는 모든 계정을 표시**합니다(아직 공인 IP 가 없으면 `-` / 미할당). 계정 추가·삭제·기한/대역폭 수정·암호 변경·차단/허용·백업 복원 직후 계정 표와 SNAT 표가 **함께 즉시 갱신**됩니다.
- **"계정 관리" 표에도 `SNAT 공인 IP`, `SNAT 방식`(자동/수동/미할당) 열**이 추가되어 한 화면에서 확인할 수 있습니다.
- 계정을 삭제하면 그 계정의 SNAT 공인 IP 할당도 DB 에서 함께 삭제(CASCADE)되어 주소가 즉시 반환됩니다.
- **계정 백업 파일에 SNAT 1:1 할당(수동/자동)과 제외 목록이 함께 저장**되며, 복원 시 같이 복원됩니다(대체: 제외 목록도 교체, 병합: 없는 항목만 추가, 이미 다른 계정이 쓰는 공인 IP 는 건너뜀). SNAT 항목이 없는 이전 백업 파일도 그대로 복원할 수 있고, 형식 검증과 SHA-256 무결성 검사는 동일하게 적용됩니다.
