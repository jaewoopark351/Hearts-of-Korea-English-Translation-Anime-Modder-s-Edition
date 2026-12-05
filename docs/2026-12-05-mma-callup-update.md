# 2026-12-05 병무청·다섯 차례 추가 소집 영어 반영

작성: **2026-12-05 (Asia/Seoul)**. 상태: **영어 2파일·30값 반영 및 정적 대조 완료 / 사람의 혼합5회·상실 경계·저장 판독/재로드·AI5수락과 종료 후 대기 확인 / 최신 한국어·영어 수락/보류/후속 안내 UI 및 설정 복구 확인 / 수정한5회 전용 완료 안내 UI는 미검증**.

병무청 I·II의 이름과 통지문, 「국민 총동원령」 설명, 다섯 차례 추가 소집의 사건·선택지·효과 안내를 영국 영어로 반영했다. 기존 표시값 **6개**를 고치고 새 파일에 **24키**를 추가했다. 같은 날 앞선 [공산·파시즘 중점 9파일·269키 작업](2026-12-05-ideological-focus-update.md)과 별도 후속이며, 앞선 UI·저장 결과를 이 새 사건의 검증으로 재사용하지 않는다.

## 원본과 적용 범위

| 자료 | 위치와 역할 |
|---|---|
| 영어 작업 저장소 | `C:/hoi/Hearts of Korea English Translation Anime Modder's Edition`, `main`, HEAD `8f12d08001b99758dbb725fbf4476b6a61447909`. 이전 번역·문서의 미커밋 변경을 보존한 상태에서 시작 |
| 일반판 한국어 원본 | `C:/hoi/hearts_of_korea`, `feat/korean-focus-expansion-ai`, HEAD `c67b3f58ce03fd8a2b40b6a279efdb9fa568f71c` 및 이번 미커밋 구현 |
| 요청·동작 계약 | 원본 [통합 계획10절](../../hearts_of_korea/docs/HOK_KOREAN_COMMUNIST_FASCIST_REWARD_PROSE_PLAN.md#military-manpower-agency-callup-plan). 문서화 초안과 후속 적용을 구분 |
| 실제 효과·조건·검증 | 원본의 [병무청 구현 기록](../../hearts_of_korea/docs/incidents/2026-12-05-military-manpower-administration-callups.md). 실행별 소스·구성·진단·정상 기간·UI·저장과 후속 결과의 기준 |
| 이번 시작 설정 기준 | 원본 측 `baseline/user-config/`·`config-index.json`에 설정·등록 pointer8개를 보존했다. 이 백업의 `settings.txt`·`pdx_settings.txt` 언어는 모두 **`l_korean`**이다. 실제 영문 검증의 별도 `l_english` 프로필 및 이전 대화·10월 영문 실행과 구분하며 원래 언어가 영어였다고 단정하지 않음 |
| 한국어 편집 입력 | 원본 `src/runtime/presentation/localisation/shared/HOK_KOR_fascist_mobilization/`의 `focus_text/001.part`·`national_spirit_text/002.part`, 원본 [새 사건 Korean 파일](../../hearts_of_korea/localisation/korean/HOK_KOR_mma_callup_l_korean.yml) |
| 번역 지침 | [AGENTS.md](../AGENTS.md)와 [영어 의미 번역 스킬](skills/hok-english-localisation-review/SKILL.md). 한국어·연결 조건·선택·공유 안내를 함께 대조 |

기존 두 조각은 본체 Korean·English 채널의 한국어 본문으로 조립된다. 새 본체 사건 현지화도 두 채널에 같은 한국어를 제공하며, 실제 영어는 아래 번역 파일이 제공한다. 번역 저장소에 gameplay·callback·아이콘·descriptor·설정을 복사한 작업이 아니며 RT56는 이번 기준 소스와 적용 대상이 아니다.

| 실제 영어 파일·범위 | 이번 변경 |
|---|---|
| [동원 모듈](../localisation/english/HOK_KOR_fascist_mobilization_l_english.yml) | 기존 6값: 병무청 I/II 이름·설명 4개, 별도 숙련인력 설명의 기관명, 「국민 총동원령」 설명 |
| [추가 소집 사건](../localisation/english/HOK_KOR_mma_callup_l_english.yml) | 신규 24키: `HOK_KOR_MMA.1`~`.5` 제목·본문 10개, 공통 수락·보류·무효 통지 선택 3개, 시작·선택·후속·완료·무효 안내 6개, 1/5~5/5 회차 안내 5개 |

시작 시 앞선 번역 9파일의 현재 바이트를 외부에 보존했다. 동원 모듈 외의 8파일은 그대로 유지했고, 동원 모듈에서도 이번 6값과 기여 주석 외의 바이트·기존 키·버전·순서·줄끝을 보존했다. 기존 표시 ID와 새 event/helper 식별자는 번역하지 않았다.

## 표현과 규칙의 대응

기관 이름은 [공식 영문 표기](https://www.mma.go.kr/eng/Duties.do?mc=mma0000845)에 맞춰 **Military Manpower Administration I/II**로 옮겼다. 명칭·기관 마크는 요청된 연출이며 이 이름 확인을 1930년대 실제 기관의 존재 근거로 삼지 않는다. I·II 설명은 `You are liable for call-up to active military service.`로 시작하여 신분증·통지서·지정 일시의 건조한 안내와 원문의 국가 연설을 함께 전달한다.

| 표현·사용처 | 전달한 의미 |
|---|---|
| `call-up notice`, `reporting date`, `entry into service` | 의무 소집·입영 통지와 지정 일시. 자원입대나 새 부대 생성으로 바꾸지 않음 |
| `Do not proceed with this round of call-ups.` | 이번 차수의 추가 징병을 생략. 안내에서 보류도 회차를 소비함을 명시하여 같은 회차의 단순 일정 연기로 오해하지 않게 함 |
| `Discard the invalid notice.` | 더 이상 유효하지 않은 통지를 닫음. 이 선택이 추가 인력·새 예약을 만들지 않는다고 설명하며, 중복 창을 닫으면 유효한 전체 계획이 끝난다고 암시하지 않음 |
| `final additional call-up` | 이 다섯 차례 추가 소집 계획의 마지막. 국가의 일반 징병까지 끝낸다는 의미가 아님 |
| `programme`, `mobilisation`, `honour` | 표준 영국식 표기. 기존 `National Salvation Army`와 별도 숙련인력 이름 유지 |

첫 사건은 중점 완료 **90일 후**, 다음 사건은 각 선택 처리 **90일 후**이며 최대 **5회**다. 수락당 인력 **100,000**, 전수락 합계 **500,000**, 보류의 회차 소비를 그대로 전달한다. 정부 또는 II 상실의 영구 종료·복귀 재시작 없음은 시작·후속 안내와 II 설명에 남겼다. 별도 무효 통지 안내는 “이 선택으로 지급·새 예약 없음”만 설명한다. 회차별 예비역·입영 연기는 서사 소재이며 실제 개인 기록을 추가로 계산한다는 설명을 넣지 않았다.

열린 창의 A/B 선택지 목록은 정부 상실 뒤에도 남는 실제 관측에 따라, 기존24키 중 `HOK_KOR_mma_callup_accept_tt`·`defer_tt`·`next_tt`·`complete_tt` 네 툴팁을 후속 수정했다. 수락·보류 안내는 **유효한 소집 계획에서만** 적용됨을 밝히고, 후속·완료 안내는 **이미 처리됐거나 종료된 계획의 통지는 어느 선택지를 눌러도 추가 인력·새 예약 없이 닫힘**을 설명한다. 별도 무효 선택지는 최초 표시 때의 대체 경로이며 이미 열린 A/B 창이 자동으로 제3버튼으로 바뀐다는 보장은 없다. 기존 선택지를 누를 때 helper가 자격을 재검사하여 무효 지급·예약을 막는다. 새 키·동적 UI·추가 버튼·보상 변경은 없으며 총24키를 유지한다.

계획은 「국민 총동원령」 완료 보상의 두 II 지급 분기 뒤에서 한 번 시작한다. II를 보유했다는 사실만으로 시작하지 않으며, 적용 전 중점을 완료한 구저장에 자동 소급 시작하는 startup/load 이관도 없다. 5회 완료는 이 추가 사건만 끝내고 II의 상시 효과를 유지한다. 정부·II 상실로 끝난 계획은 복귀해도 재개하지 않고 이미 지급한 인력을 회수하지 않는다. 시작·대기·처리 상태와 사건 큐의 구분은 원본의 [D20 호출 경로](../../hearts_of_korea/docs/architecture/content-flow.md#d20-mma-callup-sequence)와 [국가 상태·예약 설명](../../hearts_of_korea/docs/architecture/load-and-lifecycle.md#mma-callup-lifecycle-20261205)을 따른다. 이는 소스의 동작 계약이며 실제 저장 복원과 별개다.

한국어 II 설명의 중점명 꺾쇠가 실제 화면에서 물음표로 표시된 후, 원문은 `국민 총동원령 중점 완료 후`라는 문장으로 정리되었다. 영어에는 해당 괄호가 없었으며, `Completing the National Mobilisation Order focus ...`로 중점임을 명확히 대응했다. 이후 한국어 PID19696의 전체 재시작에서 물음표 없이 수정 문구가 표시되고 태극·병무청 마크와 기존 수치가 유지됨을 확인했다. 한국어 수정 확인과 아래 실제 영문 화면 검증은 구분한다.

2026-12-05 그림 후속: 아래 보병 행군 그림의 관측은 **교체 전 검증 이력**이다. 승인된 AI 생성 그림은 한국 청년3명과 입영통지서 장면이며, 본체 원본 `src/artwork/HOK_KOR/mma_callup/korean_youth_enlistment_notice.png`에서 기존 `gfx/event_pictures/HOK_KOR/mma_callup/report_event_korean_war_march.dds` 한 장만 교체하는 범위다. sprite `GFX_HOK_KOR_mma_callup_event_march`와 사건1~5·현지화는 유지한다. 영어 번역 저장소에는 이 texture/GFX/sprite 덮어쓰기나 관련 `replace_path`가 없다. 새 그림의 적용·UI 결과는 원본 [구현 기록의 최신 후속](../../hearts_of_korea/docs/incidents/2026-12-05-military-manpower-administration-callups.md)을 따르며, 앞선 기능·저장·AI 검증 수치를 새 그림의 검증으로 세지 않는다. 이번 영어 측 작업은 읽기와 이 문단 추가뿐이며 결과 기록은 `C:/hoi/test/mma-callup-art-20261205-01/english-review/`에 둔다.

## 확인과 검증 대기

| 층 | 이 기록의 확인 범위 |
|---|---|
| 원문·영어 | 최신 한국어 문장·정신 제거·회차 소비·소집 시점·무효 상태를 대조하고 영어만 따로 재독. 두 파일 30값의 이름·행위자·조건·수치를 확인 |
| 파일 보존 | 기존 모듈의 정확히6값과 기여 주석, 비대상 바이트·키·버전·순서·BOM·CRLF 보존. 이전 다른8번역 파일의 해시 동일 |
| 신규24키 | 최신 Korean과 키·버전·색상 토큰·명시 숫자·개행 escape 대조. UTF-8 BOM·`l_english:`·CRLF 유지 |
| 원본 소스 검사 | 담당자의 `source-validation.json` **25확인·0실패**는 원본 코드·참조 검사 결과. 번역 30값이나 실제 UI의 검증 항목 수로 합산하지 않음 |
| 합성 강제 엔진 | 담당자의 `forced-01` **50확인·0실패**는 강제381 보상·helper·합성 팝업 상태의 결과. 실제 열린 영문 창이나 자연90일의 증거가 아님 |
| 한국어 중점 완료·첫 두 회차 | 담당자의 PID568 기록은 선행만 합성 완료한 뒤 최종 중점을 UI로 시작·완료한 관측이다. UI 표시는35일이지만 미사용 진행분이 포함되어 정확35일 경과 실측과 구분한다. 생산 started `1936.2.4.1`→첫 shown `5.5.1`→수락 `7.13.8`→둘째 shown `10.11.8`→보류·3회 예약 `11.1.1`로 기록되었다. 첫 사건은 두 달 넘게 미응답 상태로 유지되었고 후속 사건이 겹치지 않았다. 한정된 상태 watch가 있는 관측이며 정상 정치 입구부터의 전체 진행이나 진단 없는 저장이라는 보증은 아님 |
| 실제 영문 재시작·저장 불러오기 | 담당자는 PID15632, 실제 HOK→외부 English Translation **두 모드**, no-debug 전체 재시작, checksum `3003`에서 두 회차 처리 저장을 불러왔다. 병무청 **II**의 영문 이름·설명·마크·기존 수치를 확인했다. 이 관측은 해당 새 시험 저장의 재로드이며 모든 구저장이나 전체 저장 수명 검증은 아님 |
| 영문3/4회와 실제 수락 | 저장에 남은3회 예약이 실제90일 뒤 사건으로 표시되었고, 3·4회 영문 본문·선택지와 새 보병 행군 그림을 확인했다. 3회 수락의 UI 인력은 **1.32M→1.42M**, 4회는 **1.96M→2.06M**으로 관측되었다. 4회 비교는 `1937.9.6.22`의 같은 일시정지 시점이다. UI의 축약 수치와 합성 강제 검사에서의 정밀 지급 검증은 구분한다 |
| 영문5회 보류·완료 후 관측 | 담당자는 `1937.12.25.5`에 5회 보류를 선택했고 전후 UI 인력 **2.35M**이 동일함을 확인했다. 이후 `1938.4.15.1`까지 **90일을 넘겨** 진행하며 추가 병무청 사건이 없고 II 아이콘이 유지되는 것을 확인했다. 이는 이번 혼합 선택 경로의 실제 UI 관측이며 모든 선택 조합의 전체 UI 검증은 아님 |
| 최종 저장 판독 | 새 `KOR_1938_04_15_01_temp.hoi4`와 외부 `saves/normal-completed.hoi4`는 **72,075,887바이트**, SHA-256 `19df0615da861a7ef6468e5ca602621ad0045ede48524dd70558348c1e73c19e`로 대응한다. 담당자의 `normal-completed-readback.json` **19확인·0실패**에서 회차5/처리5/수락3, shown/resolved1..5, `1937.12.25.5`의 ended/completed, II 유지/I 없음, 남은 MMA 예약·응답대기·popup0을 확인했다. 전역 발동 이력은 보이는 `.1`~`.5`와 숨은 `.11`~`.15`의 정확히10개이며 진단 사건 ID·6회차는 없다. 앞선 두 회차 저장의 원본·사본 해시와 원본 수정시각, 시작·1/2회차 표식 날짜도 보존됐다. 저장의 수락 합계3과 회차별 UI 선택 증거는 별개다. 선행 합성·관측용 on_action 표식은 남아 있어 진단 이력이 전혀 없는 저장이라고 표현하지 않음 |
| 한국어 재시작 표시 수정 | 새 PID19696 전체 재시작에서 II 설명의 수정 문구가 물음표 없이 표시되고 태극·병무청 마크와 기존10%/30%/30% 수치가 유지됨을 확인했다. 최초 괄호 오류 화면과 구분하며 `ui-evidence/korean-spirit-II-corrected-restart.png`를 원본 측 증거로 사용 |
| 열린 통지의 자격 상실·후속4키 | 최초 관측에서 담당자는 5월6일17시에 자격을 잃은 열린 창의 기존 A를 선택하여 UI 인력 **371.31K 전후 동일**, 추가 지급 없이 통지가 닫힘을 확인했다. A/B 목록이 남는 이 관측을 무효 버튼 자동 전환 성공으로 기록하지 않는다. 이후 최신 한국어와 영어의 기존4키를 조건부 안내로 수정했다. 기존 정상5회 화면은 수정 후 안내의 증거가 아님 |
| 최신 한국어 툴팁 UI | PID22748·한국어·checksum `9302`의 전체 재시작에서 수정한 **수락·보류·후속 안내3종**이 화면 안에 읽히고 조건·수치가 맞음을 확인했다. **5회 전용 `complete_tt`는 정적 대조만 완료**, 실제5회 툴팁 UI는 확인하지 않았다. 이 한국어 관측을 수정된 영어4문구의 UI 통과로 옮기지 않음 |
| 미응답 재로드·정부 상실과 복귀 | 4월13일 미응답 저장을 불러온 뒤 `1936.4.17.24`의 정부 상실·복귀 차단3확인이 통과했다. `1936.5.5.1`에는 무효 상태의 기존 B에서도 새 조건 안내가 표시됐고, 선택 뒤 UI 인력 **368.70K 전후 동일**로 통지가 닫혔다. 종료 저장을 실제 UI로 다시 불러온 뒤 `1936.7.16.24`까지 상실 후90일을 넘겨 추가 지급·예약·재시작이 없는 것을 확인했으며 후속4확인이 통과했다. 정부 변경은 외부 LOSS fixture 주입이며 일반 정치 진행에서 정부를 잃은 재현과 구분 |
| 종료 저장 판독 | `KOR_1936_05_05_01_temp.hoi4`의 외부 사본 `saves/loss-ended.hoi4`는 **71,392,348바이트**, SHA-256 `8d5c4e6e45578aa65f33e10b1e000076a0475ca1627054a56d33c95f96cee232`다. `loss-ended-readback.json` **18확인·0실패**: ended/stopped_government `1936.4.17.24`, 완료 표식 없음, 회차1/처리0/수락0, II 있음/I 없음, pending·미래 예약·popup·응답대기0. 최초 미응답의 시작·shown1 날짜와 `.1/.11` 발동 이력도 보존했다. 무효 B를 닫은 것을 정상 한 회차 처리로 세지 않음 |
| 완료 저장의 실제 재로드·새 저장 | 같은 PID22748에서 앞선 `1938.4.15.1` 완료 저장을 실제 UI로 불러와 `1938.5.7.22`까지 진행했다. **한국어 HOK+LOSS 두 모드이며 실제 영문 번역은 비활성**이었다. 새 `KOR_1938_05_07_22_temp.hoi4`의 외부 `saves/normal-completed-reloaded.hoi4`는 **74,581,178바이트**, SHA-256 `c4bda44e2c6bc772fa82dca10f271b1e155c59847c5b57f47654bc1160a8ab83`다. `normal-completed-reloaded-readback.json` **17확인·0실패**에서 이전 MMA13표식의 값·날짜, 변수5/5/3, 정확10생산 event 이력, ended/completed·II·예약/미응답0이 동일함을 확인했다. LOSS 표식·변수도 생기지 않았으며 이전 완료 저장의 해시·크기·수정시각은 그대로다. 이를 영문 활성 조건의 최종 저장 재로드라고 표현하지 않음 |
| 예약 대기 중 상실·원래 due 통과 | PID19928은 **한국어 HOK+loss-pending fixture 두 모드**의 별도 실행이며 AI 시험이 아니다. checksum `f955`·DLC38에서 `1936.1.10.24`의 원래90일 예약 대기 중 정부 상실과 같은 batch 복귀·II 재보유 뒤 영구 종료를 확인했고, `1936.4.1.24`에 원래 due를 넘겨도 popup·새 예약·재시작·처리/수락 증가가 없었다. 독립 `agent-log-review/loss-pending-review.md`·JSON은 `runtime-results/loss-pending-01/`의 **6 PASS·0 FAIL**, 정확한 예상 순서·누락/추가/중복0·END1회를 확인했다. fixture가 BEGIN을 기록하지 않아 BEGIN0은 예상값이다. 새 MMA 관련 오류0이지만 기존 오류18행은 남았다. 초기381 직접 완료와 정부 변경은 합성이며 생산 예약 추가·가속이나 엔진 큐 직접 삭제의 증거, 통지서 그림·툴팁 UI 확인으로 바꾸지 않음 |
| AI의 실제5수락·종료 후 대기 | PID14248·영어·checksum `dcb5`·DLC38, 실제 HOK→외부 English→AI fixture **세 모드**에서 플레이어 SWI, `-noai` 없이5속도로 진행했다. 선행·381 완료만 합성하고 생산90일 예약과 AI 응답을 기다렸다. 일일 관측의 처리/수락 누계는 `1936.4.1.24` 1/1→`6.30.24` 2/2→`9.28.24` 3/3→`12.27.24` 4/4→`1937.3.27.24` 5/5였다. 다섯째의 tick451에서 completed/ended·II 유지, `1937.6.26.24` tick542·이후91일의 cap에서5/5/5·여섯째 없음·응답대기/예약/popup0을 확인했다. 이는 일일 관측 시각이며 정확한 선택 시각의 별도 계측은 아니다. 독립 `agent-log-review/ai-review.md`·JSON은 고정 `runtime-results/ai-01/`의 **3 PASS·0 FAIL**, 정확한 기대 순서·누락/추가/중복0·BEGIN/END 각1·신규 MMA 경고0을 확인했다. **한 실행 안의 assertion3개**이며 AI3회 실행이나 전체 정치 경로의 자연 진행이 아님 |
| 최신 영어 툴팁 UI | AI 로그를 먼저 고정한 뒤 같은 PID14248에서 미응답 `KOR_1936_04_13_24_temp.hoi4`를 UI로 불러왔다. `1936.4.13.24`의 일시정지·인력310.74K 상태에서 최신 **accept/defer/next3종**의 유효 조건·100,000·90일·상실 영구 종료·이미 처리/종료된 통지의 무지급/무예약 닫기 안내가 모두 화면 안에 표시됐다. `ui-evidence/english-final-tooltip-accept.png`·`english-final-tooltip-defer.png`를 문서 작성자도 읽어 확인했다. 선택 클릭·새 저장은 없으며 별도 `runtime-results/english-final-tooltips/`를 AI 고정 로그와 혼합하지 않는다. **수정한5회 전용 `complete_tt` UI는 미관측이며 정적 대조만 완료** |
| 설정·기존 저장·소유 프로세스 복구 | 원본 측 `restoration.json`의 `configByteIdentical=true`로 설정·등록 pointer8개를 시작 바이트와 동일하게 복원했다. 원래 언어는 두 설정 모두 `l_korean`이다. 기존211저장은 크기·수정시각 나노초 기준 변경0이며 이번 신규5저장만 남겼다. 담당자는 `owned-debug-helper-cleanup.json`에 기록한 작업 소유 HOI4 부모의 Notepad stub18개만 종료했고 원래 Notepad7124·Notepad++17508·Steam24216은 보존했다. HOI4 프로세스가 없고 `ui-evidence/restored-steam-play.png`에서 녹색 Play가 표시됨을 확인했다. 외부 helper/fixture 파일 삭제나 업로드까지 수행했다는 뜻은 아님 |
| 남은 한계 | 수정한5회 전용 완료 안내의 실제 UI, 실제 영문 활성 조건의 최종 완료 저장 재로드, 전수락/전보류 모든 조합의 사람 UI, 전체 정치 입구부터의 자연 진행·임의 구저장·다른 DLC·멀티플레이는 이번 근거로 보증하지 않는다. AI 전역 error23행은 기존18행과 스페인2·일본 월간3의 재발이며 신규 MMA 경고0과 구분한다. 이번 스페인·일본 경고의 근본 원인은 미확정이다. PID19928을 AI로 연결했던 이전 표시는 위 예약 상실 실행으로 정정했고, AI 완료는 PID14248의 독립 보고서를 기준으로 삼음 |

위 실행 관측은 원본 작업 담당자가 공유한 실제 결과를 반영한 것이며 이 문서 작성자가 새 게임을 재현한 결과는 아니다. 앞선 영어4툴팁 수정과 이번 문서 전용 갱신을 구분하며 이번 갱신은 생산 현지화를 바꾸지 않았다. 게임·설정·launcher·저장은 조작하지 않았다. 원본의 [실행 기록](../../hearts_of_korea/docs/incidents/2026-12-05-military-manpower-administration-callups.md)에 실제 후속 결과가 추가되면 그 소스·언어·조건을 대조하여 이 표를 갱신한다. 조용한 로그나 올바른 키가 모든 화면·저장·다른 DLC·멀티플레이를 보증하지 않으며, 구저장 자동 소급이나 RT56 지원 완료를 주장하지 않는다.

## 자료 위치와 이전 기록 보존

모든 새 번역 자료는 `C:/hoi/test/hok-english-translation-anime/mma-callup-20261205-01/`에 있다.

| 외부 경로 | 역할 |
|---|---|
| `baseline.json`·`source-before/` | 이전 작업의 미커밋 번역을 포함한 시작9파일과 해시·사본. 현재 저장소 파일이 작업 원본이고 이 사본은 증거 |
| `source-korean/` | 번역 기준 Korean 증거. `HOK_KOR_mma_callup_l_korean-r2.yml`은 무효 통지 정정 후, `HOK_KOR_mma_callup_l_korean-r3-stale-options.yml`은 열린 창4툴팁 수정 후 기준이며 최초 사본과 구분 |
| `translation-review.json` | 기존6값의 이전/현재 영어·한국어, 비대상 바이트와 이전 다른8파일 보존 확인 |
| `new-locale-review.json`·`new-locale-values.json` | 신규24키의 최종 대응·보호 토큰·인코딩·해시와 적용 값 |
| `history/pre-cancelled-wording-fix/` | 무효 통지 정정 전 중간 번역·검토 사본. 최종 적용값으로 사용하지 않음 |
| `history/before-stale-option-tooltip-fix/` | 열린 창4툴팁 정정 전 영어·문서·24키 대응 보고서와 전체 English 하위 현지화 해시 기준. 이전 실제 UI 근거를 새4문구 검증과 구분 |
| `stale-option-review.json`·`stale-option-values.json` | 후속4키의 원문·영어·공통 호출자·정적 보존과 수정 직후의 UI 대기 기록. 기존24키 대응 보고서도 최신 원문으로 갱신했으며 실제 후속3툴팁 UI 결과는 이 문서와 최종 보고서에서 구분 |
| `documentation-before/` | 이번 링크 등록 전의 기존 README 두 파일. 앞선 문서 변경을 보존한 기준 |
| `documentation-history/before-english-rounds-3-4/` | 실제 영문 재로드·3/4회 관측 반영 전의 문서3개와 현지화 해시 기준. 이전 검증 대기 상태를 최종 관측과 구분 |
| `documentation-history/before-english-round-5-completion/` | 5회 보류·완료 후90일 초과 관측을 반영하기 전 문서3개와 전체 English 하위 현지화의 해시 기준 |
| `documentation-history/before-final-save-readback/` | 최종 저장19확인과 한국어 재시작 표시 수정 결과를 반영하기 전 문서3개와 전체 English 하위 현지화의 해시 기준. AI3회 실행이라는 이전 오기를 보존하고 이번 판정과 구분 |
| `documentation-final-save-review.json` | 이번 문서 갱신의 출처·확정/대기 구분, 비대상 문서 내용·현지화 바이트 보존 및 상대 링크 확인 |
| `documentation-history/before-korean-tooltips-and-save-reloads/`·`documentation-korean-tooltips-save-reloads-review.json` | 한국어 새 안내3종과 종료/완료 저장 재로드 반영 전 문서3개·전체 English 하위 현지화 해시, 갱신 후 출처·단계·보존 확인. 이전 “재로드 대기”를 후속 한국어 재로드와 구분 |
| `documentation-history/before-loss-pending-result/`·`documentation-loss-pending-review.json` | 예약 대기 중 상실6확인 반영 전 문서와 현지화·README 해시 기준, 독립 고정 로그 보고서 대조. 이전 PID19928 역할 표기와 현재 AI PID14248을 구분 |
| `documentation-history/before-final-ai-and-english-tooltips/`·`documentation-final-review.json` | AI 독립3확인·최신 영어3툴팁 UI·복구 반영 전 문서3개와 전체 English 하위 현지화 해시, 최종 출처·확인 단계·보존·링크 대조. 이전 검증 대기 기록을 최종 결과와 구분 |
| 원본 작업 루트 `C:/hoi/test/mma-callup-20261205-01/` | 별도 원본 구현·소스 검사·엔진 실행·아이콘·다크 D20 구조도 자료. 번역 전용 자료와 혼합하지 않음 |

JSON 매핑·보고서·증거 사본을 보존했으며, 이 번역 작업에서 실행 가능한 일회성 helper 파일은 만들지 않았다. 기존 문서·자료를 삭제하거나 이전269키 결과를 새 사건의 통과 결과로 다시 세지 않는다. 커밋·푸시·패키징·업로드·공개 배포는 수행하지 않았다.
