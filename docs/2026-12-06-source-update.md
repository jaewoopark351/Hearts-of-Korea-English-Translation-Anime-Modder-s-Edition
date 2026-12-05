# 2026-12-06 원본 문구 업데이트 대조

상태: **일반판 기존78값 최신 원문 대조·1값 의미 교정 / 전체 현지화 정적 검사 통과 / RT56 한 값 후속 교정·표적 검사 완료 / 이번 게임 실행 없음**.

이번 요청 시작 시 영어2파일에 대응한78값의 미커밋 변경이 이미 있었다. 해당 번역을 보존하며 최신 한국어와 연결 사용처·화자·이름을 독립 검토했다. 새 키 추가·삭제는 없으며, 이번 일반판 검토에서 직접 고친 영어는 `KOR_revenge_yimjin_desc` 한 값이다.

## 기준과 적용 범위

| 자료 | 확인한 기준 |
| --- | --- |
| 영어 번역 | `main`, HEAD `7631e8fd8e8a2c4d8dd62c97f51e525e661d4e2f` 및 기존 영어2파일의 미커밋 번역 |
| 일반판 한국어 | `C:/hoi/hearts_of_korea`, HEAD `4399eb29f71babcb74b777f79db587d1e229d892` 및 현재 미커밋 문구 개편. 읽기 전용 |
| RT56 | 조사 시작 HEAD `b078f66d`의 별도 저장소. 조사 중 관련 현지화·조각·새 prose 이식의 외부 변경을 감지했으므로 이를 이번 검토자가 작성한 것으로 세지 않음 |
| 지침 | [AGENTS.md](../AGENTS.md), [영어 의미 번역 스킬](skills/hok-english-localisation-review/SKILL.md) |

| 영어 파일 | 변경 원문 | 대조 내용 |
| --- | ---: | --- |
| [korea_focus_l_english.yml](../localisation/english/korea_focus_l_english.yml) | 64 | 공산·파시즘 중점 제목36개, 비동맹 왕정 설명28개 |
| [HOK_KOR_royal_followup_l_english.yml](../localisation/english/HOK_KOR_royal_followup_l_english.yml) | 14 | 왕실 후속 중점 설명. 즉위 전후 화자와 공유 진입 조건 구분 |
| 합계 | **78** | 제목36·설명42, 신규0·삭제0 |

한국어의 원본 계획·후속 구현은 [비동맹 설명 기록](../../hearts_of_korea/docs/HOK_KOREAN_NONALIGNED_FOCUS_PROSE_PLAN.md)과 [공산·파시즘 기록](../../hearts_of_korea/docs/HOK_KOREAN_COMMUNIST_FASCIST_REWARD_PROSE_PLAN.md)을 대조했다. 계획의 최초 제안과 실제 파일을 구분하며 현재 한국어를 번역 기준으로 사용했다.

## 의미·용어와 교정

`KOR_revenge_yimjin_desc`의 원문은 이전 **야마토 민족**을 **야마토**로 바꿨다. 영어에 남은 `the Yamato people`을 `Yamato`로 고쳤다. 모드의 일본 국호 사건은 야마토를 일본의 또 다른 이름으로 설명하며, 해당 중점의 전쟁 목표도 `JAP`를 대상으로 한다. 국가 환유를 유지하고 원문이 제거한 민족집단 특정은 남기지 않는다. 야마토를 다른 나라 이름이나 새로운 역사 설명으로 바꾸지는 않았다.

나머지77값은 현재 영어를 보존했다. 제목36개를 연결 본문·정신·해금·연구 이름과 비교해 옛 제목 수기 참조 잔존을 발견하지 못했다. 왕정 설명은 황권·복고의 정당화, 강제 공채·형벌부대의 강압과 풍자, 제국의 적대적 논조를 보존한다. 공용 진입·입헌 공유·즉위 전후 조건에 없는 이름·완료 시점·새 효과를 덧붙이지 않았다. 영어만 따로 재독했고 추가 필수 교정이나 미해결 해석은 발견하지 못했다.

- `Border Defence Council`: 비변사의 기관 역할을 의미로 전달하는 기존 용어. [국가유산청의 영문 명칭](https://www.heritage.go.kr/heri/cul/culSelectDetail.do?VdkVgwKey=11%2C01520000%2C11&pageNo=1_1_1_1)을 대조하고 일반 철자는 영국 영어를 따른다.
- `Wuzi treatise on warfare`: 오자병법이 인명이 아닌 병서임을 문장 안에서 설명한다. [Chinese Text Project 원전 안내](https://ctext.org/wu-zi)를 명칭 근거로 확인했다.
- `Sapodae Militia`, `Imperial Family Appreciation Society`, `Deoksu Palace Council`, `Korean-Ming Empire`: 같은 모드의 기존 명칭과 연결 표시를 유지한다. 사포대 설명에서 간도의 치안·방위 역할을 전달하며, 무술민변·황제 칭호·인물 관계는 대체역사 설정대로 옮긴다.
- 새 제목 중 소련을 가리키는 문맥은 원문·기존 사용처에 맞춰 유지했다. 검토 중 발견한 `SOU`는 바닐라의 `SOV` 별칭으로 확인돼 오류로 보고하거나 코드를 수정하지 않았다.

## 검증과 RT56

일반판 한국어·영어는 각각 **54파일·3,211고유키**다. 기존 읽기 전용 검사 도구를 `python -B`로 재사용했다. 파일·키 누락/추가·중복·경로·버전 차이, BOM·헤더·문법·한글 잔존, 보호 토큰·개행·동적 대괄호 차이는 모두0이다. 기존 색상 순서 후보3키와 자연어 대괄호 후보1키는 이전과 같은 항목이다. 변경 범위의 숫자 후보1개는 한국어 `빌헬름 2세`와 영어 `Wilhelm II`로 확인했다.

RT56는 조사 도중 외부 이식이 진행됐고 이후 해당 한국어78키가 일반판 최신 원문·버전과 모두 같아졌다. 야마토 한 값의 교정을 별도 검토 후속 계층으로 반영하고 기존 선택 영어 사본·잠금을 보존했다. 새 review·현재 prose·앞선 alignment의 출력/원장 검사6종과 표적 fixture/보존30확인이 통과했고 조립은227출력·12,609조각·0 stale이다. 실제 변경은 영어1값·소유 조각1값·원장1행·현재 source-index1행으로 한정했다. [RT56 후속 구현 기록](../../hearts_of_korea_Road_to_56/docs/implementation/2026-12-06-yamato-english-review.md)에 생성 코드·입력·검증을 구분한다.

최종 독립 대조에서 이번78키의 한국어·영어·버전·보호 토큰이 모두 대응하며, 양쪽에서 한국어가 같은 공통2,917키도 영어 불일치0이다. RT56는 영어53파일·2,975고유키와 기존 장비13중복을 유지한다. RT56 전용 주 ID·조건이나 일반판 전용 키를 서로 가져오지 않았다. 별도 메모리 계약11확인도 정확한 선조/최종·역변환·멱등성과 미등록 변경 거부를 통과했다. 이전 역사 계층이나 전체 RT56의 게임 검증으로 확대하지 않는다.

이번에는 게임·런처 설정·등록·저장을 조작하지 않았다. 실제 표시·로드 순서·동적 치환·색상·긴 설명 잘림, 효과·저장·DLC·멀티플레이는 새로 확인하지 않았다. 기존 게임 실행 기록을 새78문구의 UI 증거로 재사용하지 않는다. 커밋·푸시·업로드는 이번 요청 범위에서 실행하지 않는다.

근거는 `C:/hoi/test/hok-english-translation-anime/2026-12-06-source-update/`에 보존한다. `before.json`·`source-delta.json`, `focus-context.json`, `semantic-review.json`, `title-review.json`·`royal-review.json`, `localisation-validation.json`, `preservation-report.json`, `rt56-comparison.json`·`rt56-review-contract.json`과 `rt56/yamato-review-fix/`의 생성/보존 기록을 구분한다. `translation-before/`는 이번 검토 시작의 기존 번역 사본이며 `documentation-before/`는 수정한 기존 안내의 사본이다. 새 일회성 검사 코드·임시 모드·계측은 생성하지 않는다.
