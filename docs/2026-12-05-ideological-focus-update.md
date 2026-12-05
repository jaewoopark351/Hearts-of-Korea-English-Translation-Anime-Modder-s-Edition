# 2026-12-05 공산주의·파시즘 중점 영어 반영

작성: **2026-12-05 (Asia/Seoul)**. 상태: **영어 반영·정적 대조 및 대표 영문 UI·새 저장 재로드 확인 / 전체 269키 UI·기존 저장 호환은 미검증**.

일반판 한국어 원본의 공산주의·파시즘 중점 이름과 선언·연설풍 설명, 연결 국민정신·결정·범주 및 신규 정치력 정신을 영국 영어로 반영했다. 영어 **9파일·269키**가 대상이다. 기존 값 261개를 갱신하고 새 정신 4개의 이름·설명 8키를 추가했다. 숫자는 변경·신규 표시값의 수이며 중점 개수나 게임 검증 항목 수가 아니다.

같은 날 앞서 수행한 [병기창 사건·뉴스 신규 9키 반영](2026-12-05-source-update.md)과 별도 작업이다. 그 기록의 52파일·3,179키 및 당시 UI 관측은 앞선 소스와 조건에 한정한다. 이번 중점 설명·정신의 화면 확인 결과로 재사용하지 않는다.

## 원본과 작업 기준

| 자료 | 위치·역할 |
| --- | --- |
| 영어 번역 작업 저장소 | `C:/hoi/Hearts of Korea English Translation Anime Modder's Edition`, branch `main`, 시작 HEAD `8f12d08001b99758dbb725fbf4476b6a61447909`; 시작 작업 트리 깨끗함 |
| 기준 한국어 원본 | `C:/hoi/hearts_of_korea`, branch `feat/korean-focus-expansion-ai`, HEAD `c67b3f58ce03fd8a2b40b6a279efdb9fa568f71c` 및 이번에 승인·반영 중인 미커밋 구현 |
| 요구·현재 효과·검증 범위 | 원본의 [공산주의·파시즘 보상·문구 계획](../../hearts_of_korea/docs/HOK_KOREAN_COMMUNIST_FASCIST_REWARD_PROSE_PLAN.md); 문서화 단계와 후속 구현·실행 기록을 구분 |
| 한국어 현지화 편집 원본 | 원본 저장소의 `src/runtime/presentation/localisation/shared/` 조각. [런타임 소스 안내](../../hearts_of_korea/docs/HOK_RUNTIME_SOURCE_LAYOUT.md)와 `src/runtime_manifest.json`에 따라 본체 한국어·English 채널 출력을 조립 |
| 실제 영어 | 이 저장소의 `localisation/english/`; 원본 본체의 English 채널에 유지되는 한국어 본문과 역할이 다름 |
| 번역 지침 | [AGENTS.md](../AGENTS.md), [영어 의미 번역 스킬](skills/hok-english-localisation-review/SKILL.md), [기존 재벌 용어 기록](2026-11-09-chaebol-terminology.md) |

원본 효과 구현과 영어 번역은 같은 사용자 요청에 연결된 별도 저장소 작업이다. 이 번역 저장소에는 중점 보상·정신 modifier·AI·지도·이미지·descriptor·의존성 변경을 복사하지 않았다. RT56는 이번 번역의 기준 소스가 아니며, 이번 일반판 문구를 RT56에 적용하거나 두 판의 지원 상태를 통합하지 않았다.

## 적용 파일과 의미

아래 경로는 `localisation/english/` 기준이다. 같은 공유 파일을 공산·파시즘 합계에 다시 더하지 않는다.

| 파일 | 변경·신규 값 | 대응 내용 |
| --- | ---: | --- |
| `korea_focus_l_english.yml` | 93 | 공산 44·파시즘 49: 원본 정치 중점의 이름·설명, 국군정보사령부의 공유 설명 |
| `HOK_KOR_communist_policy_l_english.yml` | 34 | 노농 참여·협동조합·국가 생산정책, 연결 정신·사업 설명 |
| `HOK_KOR_communist_governance_l_english.yml` | 27 | 노농 협약·생산계획·후속 내정사업과 범주 설명 |
| `HOK_KOR_communist_development_l_english.yml` | 26 | 기술보급·공동 자금 공개·중앙계획과 현장 집행 |
| `HOK_KOR_fascist_procurement_l_english.yml` | 15 | 군수산업의 국가 복무·생산 감독, 결정 2개와 범주 설명 |
| `HOK_KOR_fascist_staff_l_english.yml` | 12 | 국가의 결단을 실행할 참모진·작전·보고 체계 |
| `HOK_KOR_fascist_mobilization_l_english.yml` | 14 | 병역 통지서·소집령·입영일, 국민동원과 생산전선의 숙련인력 |
| `HOK_KOR_fascist_followup_l_english.yml` | 40 | 새 질서의 군정·삼군 통합군수·행정/건설 재건예산 |
| `HOK_KOR_political_mobilization_l_english.yml` | 신규 8 | 노농대표의 위임·조합연대의 신임·생산전선의 동원력·중앙계획의 집행력: 독립 정신 4개의 이름·설명 |
| 합계 | **269** | 기존 공산 131 + 파시즘 130 + 신규 8 |

공산 설명은 노동자·농민의 단결과 참여, 해방과 계급의 언어를 살리고 여운형의 협동·공개·신임과 박헌영의 당·계획·집행을 구분했다. 파시즘 설명은 국가의 단일한 의지, 굴욕 극복, 국가의 영광과 조국의 부름을 전면에 두었다. 병역 소재는 동원 정책에 구체적으로 배정했고, 다른 정책까지 같은 병무 농담으로 바꾸지 않았다.

원본의 새 효과는 해당 소스의 자동 툴팁이 표시한다. 번역 본문은 공산 네 중점의 일시 정치력 150이나 파시즘 명부의 정치력 100을 계속 약속하지 않는다. 신규 정신은 공산정부 상실 시 제거되며 공산 복귀만으로 자동 복원되지 않는 규칙을 명시한다. 기존 사업의 정치력 150·90일 효과·90일 대기·동시 실행 제한·취소·미환급과 정신의 교체·제거 안내는 유지했다. 이 문구 대조는 실제 보상 지급이나 기간 경과 검증과 별개다.

## 이름과 연결 표시

- 표시 이름을 바꾸고 기존 현지화 키·중점/정신 ID를 유지했다. `KOR_armed_forces_intelligence_command`의 이름은 `Armed Forces Intelligence Command`로 유지한다. 설명 키는 원본 중점과 국민정신이 공유하므로 두 화면에 같은 새 설명이 적용된다.
- 연구 보너스의 `name`에 중점 키를 재사용하는 파시즘 네 곳을 확인했다: `HOK_KOR_nrsc_delivery_schedules`, `HOK_KOR_nrsc_field_report_system`, `HOK_KOR_nrsc_skilled_worker_exemptions`, `HOK_KOR_nrsc_joint_dispatch_records`. 새 중점명이 연구 혜택 이름에도 쓰이며 연구 보상의 크기·횟수·분야는 번역으로 바꾸지 않았다. 공산의 연결 연구 이름과 별도 전자공학 보너스 문자열도 해당 모듈 대장에 구분했다.
- 결정 해금·배타 선택·정신 교체를 설명하는 수기 이름을 새 표시명과 맞췄다. 관련 없는 왕정·민주·공통 정책이나 기존 UI를 이번 문체 작업으로 다시 쓰지 않았다.

| 표현 | 선택 근거 |
| --- | --- |
| `National Salvation Army` | 설정상의 구국군 이름을 유지. 실제 한국군 기관명으로 대체하지 않음 |
| `Supreme Council for National Reconstruction` | 기존 국가재건최고회의 번역을 이어 조직의 정체성을 유지 |
| `corporate oligarchs` / `conglomerates` | 재벌 인물·경제 권력집단과 주문을 받는 기업집단을 구분. 내부 `jaebeol`·`chaebol` ID는 보존 |
| `military call-up notice`, `reserve call-up order`, `reporting date` | 병역 통지서·예비군 소집령·입영일의 실제 역할을 전달. 새 면제·부대 생성 효과를 추가하지 않음 |
| `Joint Service Logistics` | 삼군 통합군수를 간결한 군사 용어로 옮기고 본문에서 육·해·공군을 명시 |
| `National Reconstruction Building Budget` | 행정예산과 물리적 건설·수리 예산을 구분 |
| `mobilisation`, `organisation`, `labour`, `armoury`, `fulfil` | 표준 영국 영어 사용. 기존 인명·기관 이름의 확립된 표기는 별도로 유지 |

영어만 읽는 재독과 한국어 문장별 대조를 수행했다. 새 정신의 대표·집행 의미를 제목에서 더 명시하는 후보도 검토했지만, 현재 실제 제목과 본문을 기준으로 기록하며 미적용 후보를 적용 결과로 쓰지 않는다.

## 확인한 검증과 남은 범위

실제 UI·효과·저장·설정 복원과 최종 로그의 실행별 근거는 원본의 [최종 구현·실행 검증 기록](../../hearts_of_korea/docs/incidents/2026-12-05-korean-ideological-focus-rewards-prose.md)을 따른다. 아래 UI 결과는 담당자의 실제 관측에 근거하며, 이 문서 작성자가 스크린샷을 새로 재현한 결과는 아니다. 강제 보상 진단과 대표 정상 중점 진행·저장 관측을 서로 다른 증거로 유지한다.

| 층 | 이번 기록의 결과 |
| --- | --- |
| 원문·의미 | 현재 한국어와 연결된 중점·정신·결정·연구 이름을 대조. 정책의 목적·행위자·강조·규칙을 구분하고 영어 단독 재독 수행 |
| 공유 중점 파일 | 공산 44·파시즘 49 합계 93키 반영. 키 집합과 비대상 표시값 보존을 보고서와 실제 파일 해시로 확인 |
| 공산 모듈 3개 | 변경 87키. BOM·헤더·키/버전/순서·줄끝 보존 및 규칙 문단 대조 결과는 `final-preservation-summary.json`에 기록 |
| 파시즘 모듈 4개 | 변경 81키. 키/버전/순서, 비대상 값·바이트, BOM·헤더·줄끝·보호 토큰·문단·규칙 수치 검사 오류 0 |
| 신규 정신 | 8키의 한국어·영어 문장별 의미와 제거/복원 규칙, BOM·English 헤더 확인. 기존 정신과 독립된 ID를 영어에서도 유지 |
| 대표 파시즘 중점 영문 UI | 원본 작업 담당이 실제 HOK·외부 영어·선행 seed 3모드에서 `Issue Call-up Notices`의 본문, 35일 표시, 인력 +175,000·정치력 지급 없음을 확인. UI로 시작해 시간 경과·완료 팝업을 관측했으며 선행조건은 강제로 해금한 상태 |
| 신규 정신 영문 UI·새 저장 재로드 | 진단모드를 비활성화한 실제 HOK+English Translation 2모드 재시작에서 여운형 새 정신의 영어 이름·설명·일일 정치력과 보유 상태를 확인. 1936.2.22.9 저장을 불러와 3.3.1까지 진행하고 별도 새 시험 저장을 생성. 이는 해당 새 저장의 한정된 지속 보존 확인 |
| 재로드 로그 제한 | 저장의 `fired_event_names`에 남은 `HOK_IDEOLOGY_NORMAL.1/.2/.3` 정의 부재로 Malformed token 경고가 발생. 현재 활성 probe 없음과 저장에 진단 이력 존재를 구분한다. 저장·continue·로그 이름 변경 errno 2도 남아 무오류 실행이나 진단 흔적 없는 저장으로 표현하지 않음 |
| 정상 진행·저장·기타 구성 | 대표 중점·새 저장 확인은 전체 정치 입구부터의 자연 진행, 모든 269키의 UI, 구저장 호환·자동 소급, 장기 균형·다른 DLC·멀티플레이·RT56 검증으로 확대하지 않음 |

초기 공통 영문 파일의 SHA-256은 `07fb1e39aa8872be931f788c80c6e7ef26e4e0bfef050b87c90f85de604aba9f`, 93키 반영 후는 `27e86495cacaa32676f7abdf7e4717f489daae6c75332aa63ed48f29d3ec9595`였다. 읽기 통합 검토에서 실제 파일이 후자와 일치했고 UTF-8 BOM과 `l_english:` 헤더, 헤더 직후 기여 주석을 확인했다. 다른 모듈의 후속 표현 정리는 각 최종 보고서의 해시를 따른다.

이 결과는 이번 변경 문구와 기록한 소스에 한정한다. 앞선 병기창 뉴스의 마지막 줄 겹침, 긴 도입 사건, 정보국 설명·산둥 장문 툴팁의 기존 표시 문제를 해결한 기록이 아니다. Workshop 게시물의 현재 파일이나 전체 모드의 표시·호환성을 이번 로컬 번역 검토로 보증하지 않는다.

## 증거 위치와 일회성 코드 정리

모든 새 번역 백업·대장·검사 결과는 `C:/hoi/test/hok-english-translation-anime/ideological-focus-20261205-01/` 아래에 두었다. 번역 저장소에는 실제 영어와 이 유지 문서만 두며 시험 파일을 넣지 않았다.

| 외부 위치 | 역할 |
| --- | --- |
| `root/source-before/localisation/english/korea_focus_l_english.yml` | 공유 파일 수정 전 원본 백업. 초기 해시와 일치 확인 |
| `root/shared-focus-translation-review.json` | 공유 93키의 이전/현재 영어와 비대상 값·키 보존 결과 |
| `root/new-spirit-translation-review.json` | 신규 4정신·8키 한국어/영어 및 의미 검토 |
| `communist/source-before/`, `translation-coverage.json`, `final-preservation-summary.json` | 공산 모듈 수정 전 사본, 대응 대장과 최종 보존 확인. `korea_focus_communist_mapping.json`은 공유 파일 반영 입력 |
| `fascist/backups/`, `coverage-summary.json`, `validation-report.json` | 파시즘 모듈 수정 전 사본, 범위·용어·제외/미확인과 보존 검사. `korea_focus_fascist_mapping.json`은 공유 파일 반영 입력 |
| `fascist/temporary-code-cleanup.json`, `root/temporary-code-cleanup.json` | 이번 번역의 일회성 코드 제거 결과. 백업·검토 결과·매핑은 보존 |
| `C:/hoi/test/ideological-focus-20261205-01/` | 별도 원본 구현·현지화 조각·검증 자료. 영어 번역의 전용 시험 경로와 혼합하지 않음 |
| 위 원본 작업 루트의 `runtime-results/normal-fascist-english/`, `clean-english-reload-final/`, `log-review/` | 대표 영어 중점과 진단 비활성 2모드 재로드 로그, 독립 정규화 비교. 새 정신 보존과 저장 내 fixture 이력 경고를 분리 |

공유 파일을 반영한 일회성 `root/apply_shared_focus_translation.py`는 목적과 생성 위치를 읽고, 공유 보고서 및 수정 전 백업의 존재·93키 결과·초기 SHA-256 일치를 확인한 뒤 **그 파일 하나만** 삭제했다. 삭제 전 스크립트 SHA-256은 `2e10d6eac6eb976619a1ec9c4dc17beb19f8f8400e8b173910495db648ea3f26`이며 결과는 `root/temporary-code-cleanup.json`에 있다. 파시즘 번역 일회성 코드 3개 제거도 별도 기록했다. 과거 시험 폴더나 원본 작업 자료를 삭제하지 않았다.

이번 문서 마감은 영어 문서만 수정했으며 실제 현지화·원본 코드·게임 설정을 다시 바꾸지 않았다. 커밋·푸시·패키징·업로드·공개 배포는 수행하지 않았다.
