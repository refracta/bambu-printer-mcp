안녕하세요. 바쁜 날마다 이 MCP 덕분에 프린터 앞에서 보내는 시간을 많이 줄일 수 있었습니다. 이 저장소를 만들고 꾸준히 관리해 주셔서 정말 감사합니다.

최근 근무지에 Bambu Lab H3C를 도입했습니다. 기존 버전에서는 H3C의 상태와 노즐 랙을 볼 수 있었지만, 슬라이싱과 출력에 필요한 `bambu_model`로는 선택할 수 없었습니다. 그래서 H3C와 AMS-3H를 지원하도록 수정하고, 제가 사용하는 H3C에서 흰색 바탕에 검정 십자가 올라가는 시편 한 개를 실제로 출력했습니다.

**실기에서 두 색상 출력과 노즐 교환, 파일 전송, 카메라, AMS-3H 원격 건조를 확인했습니다.** 건조는 MCP로 직접 시작하고 정지했으며, 구역 온도와 상태를 읽어 가열과 냉각을 확인했습니다.

## 구현한 기능

- H3C(`N10`, 일련번호 접두사 `32X`)를 설정·검색·슬라이싱·LAN 출력에 추가했습니다. P3C의 상태 조회 전용 처리와 H2C의 기존 출력 경로는 유지했습니다.
- Studio가 만든 H3C 슬라이스에서 선택한 플레이트의 압출기, 논리 노즐 그룹, 필라멘트 순서를 읽습니다. 출력 직전과 업로드 직후에 새 MQTT 보고로 랙 보정, 노즐 장착·직경·유량, 필라멘트 결합과 온도를 다시 확인합니다.
- AMS-3H의 로컬 슬롯 0~8을 출력용 트레이 28~36에 연결했습니다. 필라멘트 조회·추천, 자동 매칭, 진행률에서 같은 번호를 사용합니다. 노즐 교체 직후 트레이 보고가 늦으면 압출기의 현재 공급 슬롯을 우선합니다.
- `get_printer_status`에서 노즐별 사용 시간·교환 횟수·마모 보고값과 구역별 온습도·건조 상태를 볼 수 있습니다. 기존 `set_ams_drying`, `reread_ams_rfid`, `set_ams_slot`에 AMS-3H 경로를 추가했습니다. 건조 정지는 업로드가 끝나기 전에 전송할 수 있고 대기 중인 시작 요청을 취소합니다.
- 카메라 스냅샷과 스트리밍을 지원합니다. FFmpeg가 RTSPS 입력에서 `tls_verify` 옵션을 지원하지 않는다고 명시할 때만 한 번 재시도합니다. 투명 릴레이를 통한 FTPS에는 프린터 주소를 고정하는 선택 설정을 추가했습니다.

## 실제 장비에서 확인한 결과

| 항목 | 환경 및 관찰 결과 |
| --- | --- |
| 하드웨어 | Bambu Lab H3C 1대, AMS-3H 1대. H3C 펌웨어 `01.01.03.00`, n10a 모듈 `02.00.32.82` |
| 실행 환경 | Linux/WSL, Node.js 24.2.0, Windows Bambu Studio `02.09.02.63` |
| 슬라이스 | H3C 전용 프리셋, 0.4 mm Standard 핫엔드 2개, 0.20 mm 레이어, 총 14층 |
| 재료 | PLA Basic 흰색·검정, 슬라이서 예상 사용량 합계 0.80 g |
| LAN 전송 | FTPS 루트에 업로드한 뒤 MQTT `project_file`로 선택한 플레이트 전송 |
| 출력 | 전송한 작업명과 일치하는 `RUNNING` 확인, 11층에서 검정으로 전환, 14/14층·100%·`FINISH`. 카메라로 흰색 바탕과 검정 십자 확인 |
| 파일·카메라 | 별도 테스트 파일 업로드·목록 조회·다운로드 후 SHA-256 일치 및 삭제 확인. RTSPS 스냅샷과 연속 프레임 확인 |
| AMS-3H 건조 | MCP에서 45°C로 설정해 37.0 → 39.2°C 상승 확인. 약 55초 뒤 MCP로 정지하고 38.7°C로 하강 확인 |

### 두 색상 시편의 슬라이서 미리보기와 출력 타임랩스

<img width="240" alt="흰색 바탕에 검정 십자를 올린 PLA 시편의 슬라이서 미리보기" src="https://github.com/user-attachments/assets/7cd71a0b-4e22-4896-b54e-5f3016ea8a8f" />

https://github.com/user-attachments/assets/a44805ee-ed16-4424-8140-159def81bd80

<details>
<summary>플레이트 헤더, 실제 슬롯 매핑과 노즐 교환 기록</summary>

이 시편의 플레이트 헤더에는 `filament_map = 1,1`, `physical_extruder_map = 0`, `filament_nozzle_map = 1,0`이 기록됐습니다. 실제 출력에 사용한 두 노즐은 아래와 같습니다.

| 필라멘트 | 논리 그룹 | `ams_slots` | `ams_id` / `slot_id` | 도크에 있을 때의 노즐 ID |
| --- | ---: | ---: | --- | ---: |
| 흰색 | 1 | 36 | 32 / 8 | 24 |
| 검정 | 0 | 28 | 32 / 0 | 16 |

헤드에 장착된 노즐은 두 경우 모두 `id=0`으로 보고됐습니다. 교환 전후 `addr_id`는 8에서 0으로, `snow`는 8200에서 8192로 바뀌었습니다. 이 때문에 현재 노즐 ID나 배열 순서로 슬롯을 추정하지 않고 도크 주소와 실제 공급 슬롯을 함께 확인합니다.

</details>

<details>
<summary>AMS-3H 건조 구역과 MCP 실기 시험</summary>

H3C의 `zone_info`에서 구역 0은 두 칸짜리 건조 구역, 구역 1은 일곱 칸짜리 보관 구역으로 보고됐습니다. 건조 구역의 로컬 슬롯 5·7은 본체 6·8번, 출력 트레이 33·35에 해당합니다. 두 칸에 각각 PLA Wood와 PLA Matte를 장착했습니다.

`set_ams_drying`에 아래 인자를 사용했습니다.

| 동작 | MCP 인자 |
| --- | --- |
| 시작 | `{"action":"start","ams_id":32,"zone_id":0,"temperature":45,"duration_hours":12}` |
| 정지 | `{"action":"stop","ams_id":32}` |

- 시작 후 약 10초 만에 `checking`에서 `drying / heating`으로 바뀌었습니다. `get_printer_status`에서 목표 45°C, 남은 시간 719분, 센서 온도 변화를 확인했습니다. 온도는 37.0°C에서 39.2°C로 올랐습니다.
- 12시간은 타이머 설정값입니다. 시작 약 55초 뒤 원격으로 정지했고, 정지 응답은 `confirmed: true`였습니다. 이후 세 차례 연속으로 `off / off`와 0분을 확인했고 온도는 38.7°C로 내려갔습니다.
- 같은 조건에서 Bambuddy 1.3.2가 전송한 시작·정지 JSON과 MCP가 생성한 JSON을 비교했습니다. 요청별 `sequence_id`를 맞추면 두 명령의 모든 필드가 일치합니다.

</details>

## 재현 및 회귀 테스트

기준 커밋은 [upstream `9c9768d`](https://github.com/DMontgomery40/bambu-printer-mcp/commit/9c9768ddd60f09074d023d6a158d709427a1884b)입니다. 장비가 없어도 아래 명령으로 축약된 장비 보고와 G-code를 사용한 회귀 테스트를 실행할 수 있습니다.

```sh
npm ci
npm run build
node --test tests/h3c-printer-state.test.mjs tests/safety/h3c-print-file.test.mjs tests/ams-3h.test.mjs
node --test --test-name-pattern='H3C' tests/safety-dispatch.test.mjs tests/counterpart.test.mjs tests/filament-inventory.test.mjs
```

- `npm test`에서 1,766건이 통과했고 70건은 건너뛰었습니다. 실패는 없었습니다.
- `node --test tests/behavior.test.mjs`에서 148건이 통과했고 6건은 건너뛰었습니다. 실패는 없었습니다. 일부 테스트는 별도 CAD 런타임, 운영체제 또는 설치된 프로필이 필요합니다.
- TypeScript와 문서 사이트 빌드를 확인했습니다. 최종 파일 검사기로 실기 출력에 사용한 3MF도 다시 검증했습니다. RFID 재읽기와 수동 슬롯 등록, 일시정지·재개·취소는 모의 전송으로 검증했습니다.

## 지원 범위와 참고 자료

H3C에 AMS-3H를 직접 연결하고 같은 직경·유량의 노즐을 사용하는 LAN 출력 구성을 지원합니다. 혼합 직경·유량, TPU285, 외부 스풀, AMS-B, 네이티브 플러그인과 브리지 출력은 이 경로에서 지원하지 않습니다. H2C의 기존 건조 명령은 이번에 실기 검증하지 않았습니다.

- [Bambu Studio의 AMS-3H 트레이 매핑](https://github.com/bambulab/BambuStudio/blob/211e4497b37cabce91e8cc64bf078f20ea7ec844/src/slic3r/GUI/DeviceCore/DevFilaSystem.cpp#L945-L946)과 [노즐 상태 해석](https://github.com/bambulab/BambuStudio/blob/211e4497b37cabce91e8cc64bf078f20ea7ec844/src/slic3r/GUI/DeviceCore/DevNozzleSystem.cpp#L1148-L1235)을 참조했습니다.
- [건조 구역 판별](https://github.com/bambulab/BambuStudio/blob/211e4497b37cabce91e8cc64bf078f20ea7ec844/src/slic3r/GUI/DeviceCore/DevFilaSystem.h#L220-L243)과 [건조 시작·정지 명령](https://github.com/bambulab/BambuStudio/blob/211e4497b37cabce91e8cc64bf078f20ea7ec844/src/slic3r/GUI/DeviceCore/DevDryer.cpp#L260-L305)은 Studio 소스를 기준으로 삼았습니다. 건조 명령 형식은 [Bambuddy의 구현](https://github.com/maziggy/bambuddy/blob/b7d894b57c0a373f66dc0de49680865b02b3aae5/backend/app/services/bambu_mqtt.py#L7365-L7396)과도 대조했습니다.

추가로 확인하고 싶은 장비 보고나 재현 조건이 있다면 알려 주세요. 제가 사용하는 H3C에서 확인해 보겠습니다. 감사합니다.
