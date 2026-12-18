> **화면 ID·화면명 지정:** 기획서/디자인 URL을 받은 화면 명명·재검수 작업은 [screen-naming.md](screen-naming.md)를 먼저 따른다. 최상위 화면 프레임의 한국어 공식 화면명·상태명·공통 명칭과 아래 내부 레이어/그룹 명명 규칙을 구분한다.
>
> 작업 방식·토큰 절약·검수 운영은 [AGENTS.md](AGENTS.md)를 따른다. 디자인 작업은 아래 읽기 지도의 공통 필수 절과 해당 패턴만 조회한다. 전체 문서를 매 화면마다 다시 읽지 않는다.
>
> **읽기 지도:** 공통은 1장·2장·3.0절, 헤더는 3.0.1·3.0.2, 입력/조회는 3.0.3 및 3.1의 공통 조합·명명 규칙, 상세 패턴은 P01~P28에서 선택한다. 로컬 작업은 `python3 scripts/read_design_rules.py --list`로 절 목록을 확인하고 `--section 3.0 --section P06`처럼 필요한 절만 읽는다.
>
> **재사용 자산:** [component-map.json](design-system/component-map.json), [화면 복제 스크립트](scripts/figma/clone-screen.js). 스크립트 실행법과 검수 범위는 [scripts/figma/README.md](scripts/figma/README.md)를 따른다.

본 문서는 Figma 기반 UI/UX 디자인 시스템의 변수, 서체, 레이아웃 규격, 컴포넌트 간격 및 12장 레이어 명명·그룹핑 규칙을 정리한 가이드입니다.

---

## 1. 개요 및 디자인 시스템 환경

- **디자인 시스템 경로**:
  [MO 디자인 라이브러리 v0.97 배포준비](https://www.figma.com/design/09eGMNTNnkE0CTxPdr7lnk/MO-%EB%94%94%EC%9E%90%EC%9D%B8-%EB%9D%BC%EC%9D%B4%EB%B8%8C%EB%9F%AC%EB%A6%AC-v0.97-%EB%B0%B0%ED%8F%AC%EC%A4%80%EB%B9%84-?m=auto&node-id=0-1&t=hdIDoEVSSEiSca7d-1)
- **적용 원칙**:
  - **참조 화면 링크 기록 정책**: 사용자가 전달하는 예시·원본·참조 화면 URL은 조회에만 사용하고 이 MD에는 추가하지 않습니다. 화면 생성에 필요한 구조·간격·토큰·variant·컴포넌트 key와 사용자 확정 규칙을 텍스트로 기록합니다. 디자인 시스템 라이브러리 경로는 유지합니다.
  - 화면 생성 및 레이어 구성 시 **오로지 디자인 시스템에 정의된 변수(Variable/Token) 값**만 사용합니다 (색상, 서체, 간격, 라운드 등).
  - 임의의 하드코딩 수치 또는 분리(Detach) 인스턴스 사용을 엄격히 금지합니다.

---

## 2. 서체(Typography) 규칙

- **한글 및 일반 UI 텍스트**: `KBFG Text`
- **숫자 전용 표현 (금액, 날짜, 수치 등)**: `Pretendard`
- **Title / Section 원본 스펙**: `Title/xl∙18∙Bold`를 사용합니다. P08의 데이터 없음·있음 참조에 잘못 적용된 Title / Section 스펙은 무시합니다. 이전 참조의 제목 높이나 서체 관찰값보다 이 사용자 확정 스펙을 우선합니다.

---


### 2.1 복수 TextList / Unordered의 그룹 간격

- 복수 `TextList / Unordered`는 실제 세로 Auto Layout의 `TextList Group`으로 묶는다. **본문 설명 섹션에 독립적으로 배치하는 목록은 항목 간격 8px (`spacing/md`)**을 적용한다.
- `Infobox` 내부 목록과 약관·테이블에 붙는 보조 안내 목록은 항목 간격 **4px (`spacing/xs`)**을 적용한다. 별도 패턴의 간격 규칙이 있으면 해당 패턴을 따른다.
- 목록 간격은 `TextList Group`의 `itemSpacing`에 적용한다. 테이블과 하단 목록 묶음 사이의 간격은 16px (`spacing/xl`)이다.


### 2.2 단일 안내 항목의 Text 구성

- **안내 박스의 안내 항목이 하나이면 기획서의 bullet을 그대로 복제하지 않고 일반 Text로 구성한다.** Infobox / FullWidth의 Contents → Slot-Contents 안에 H / padding0 / gap0의 Text 래퍼를 넣고, 그 안에 안내문 TEXT를 Fill W·Hug H로 배치한다.
- 이때 TextList / Unordered, 마커, 마커용 왼쪽 padding을 추가하지 않는다. 일반 안내문은 KBFG Text의 해당 본문 스타일과 LEFT 정렬을 유지하고 줄바꿈에 맞춰 Hug로 계산한다.
- 이 규칙은 안내 박스에서 단일 안내 문장을 표현할 때 적용한다. 여러 항목인 경우 기존 TextList Group과 항목 gap4 규칙을 따른다. 약관의 필수 마커 등 의미가 있는 다른 컴포넌트 구조를 일괄 제거하지 않는다.

### 2.3 부분 강조 문구의 변수 바인딩

- 문장 안에서 금액·기한·핵심 문구만 강조할 때는 편집 전 원문과 강조 범위를 확인한다. 범위별 색상·굵기 바인딩과 주변 본문 바인딩을 읽고, 문구나 서체를 바꾼 뒤 최종 문자열에서 같은 의미의 범위를 다시 찾는다.
- 강조 범위에 지정된 서체 굵기 변수와 의미에 맞는 색상 변수를 각각 적용한다. KBFG Text Bold를 사용하는 범위는 `font-weight/bold`를 연결한다. `setRangeFontName` 등으로 서체를 바꿨다면 마지막에 `setRangeBoundVariable`로 `fontWeight`를 다시 바인딩한다. 색상 변수는 `setBoundVariableForPaint`가 반환한 페인트를 `setRangeFills`로 해당 범위에 적용한다.
- 저장된 텍스트의 강조 범위에서 `getRangeBoundVariable`로 굵기 변수, `getRangeFills`의 `boundVariables.color`로 색상 변수를 확인한다. 강조 범위 앞뒤의 문구와 바인딩도 기존 상태와 대조한다.

## 3. 화면 레이아웃 및 영역 규격

- **추가 조합 간격:** 최하단 CTA↔Accordion은 48px (`spacing/7xl`). 계좌 Accordion은 `variant=boxData`, 슬롯 내부 Container 간격32px, Title / Section↔다음 콘텐츠16px을 적용합니다. Title / Page 아래 Infobox / Solid↔박스 UI와 ConsentGroup 상호 간격은20px입니다. 상세는 P12~P15를 따릅니다.


- **팝업 너비:** 일반 Popup은 1200px을 기본으로 사용하며, 자동 로그아웃 안내처럼 짧은 안내형은 400px 소형 구성을 사용할 수 있습니다. 실제 Popup 인스턴스와 Header/Body/Footer 슬롯을 유지하고, 내부 간격·medium CTA 규격은 6장 P07을 따릅니다.


- **집중형 입력 프로세스의 우측 단계 패널:** 해당 UI를 사용하는 화면에서는 `StepIndicator / Vertical` 패널을 `## BODY` 내부의 오른쪽 열에 둡니다. 참조 3열 구성은 LNB 316px / 본문 664px / 단계 패널 316px, 열 간격 32px (`spacing/5xl`), BODY padding 상하 48px·좌우 40px입니다. 상세 구조와 상태는 6장 P04를 따릅니다.


### 3.0 일반 PC 화면의 기본 크기 (2026-11-10 사용자 확정)

- **최상위 화면 프레임: Width 1920px 고정, Height 유동(Hug contents).**
- **`## BODY`: Width 1440px 고정, Height Hug contents.** 화면 전체 폭1920을 따라 Fill로 늘리지 않는다.
- 최상위 화면은 Vertical Auto Layout으로 구성하고 `## BODY`를 가로 중앙에 정렬한다. 1920 화면에서 BODY 좌우 바깥 여백은 각각240px이며, BODY 내부 padding 좌우40px과 구별한다.
- `## HEADER`와 `## FOOTER`의 바깥 영역은 화면 폭을 채우고, 내부 콘텐츠는 해당 라이브러리 정렬 규격을 유지한다.
- 화면과 BODY 높이는 실제 콘텐츠에 따라 계산한다. 기존 참조 기록의 전체 화면 폭1440은 당시 관찰값이며, 신규 제작·수정에는 **화면1920 / BODY1440**을 우선 적용한다.
- Popup 등 별도 규격을 가진 컴포넌트에는 해당 규격을 적용한다.

#### LNB 옆 메인 콘텐츠의 조건부 너비

- `## BODY`의 `Container 1`(LNB)은 폭316px 고정이며, LNB와 `Container 2`의 간격은32px이다.
- **`Container 2` 우측에 단계 패널 등 별도 영역이 배치되지 않으면 `Container 2`의 Width는 Fill container로 설정한다.** 664px로 고정하거나 우측에 빈 열·숨김 영역의 폭을 남기지 않는다.
- BODY1440·좌우 padding40·LNB316·gap32인 2열 구성에서 메인 콘텐츠의 계산 폭은 **1012px**이다. 1012는 결과값이며 Fixed로 입력하지 않고 실제 Fill로 설정한다.
- 우측에 폭316px의 별도 패널이 노출되는 3열 구성에서는 메인 콘텐츠의 계산 폭이664px이다. 기존 본문664 기록은 이러한 3열 구성에 한정하며, 2열 화면의 기본 고정 폭으로 적용하지 않는다.
- `Container 2` 하위의 제목·Table·콘텐츠 래퍼는 가용 폭을 따라 Fill을 유지한다. 표는 라벨 열의 기준 고정 폭을 유지하고 값 열이 남은 폭을 Fill로 채우도록 한다. 높이는 Hug contents를 유지한다.
- **Fill 기준은 레이어 이름에 종속되지 않는다.** 기존 화면에서 메인 콘텐츠가 `Main`으로 명명되어 있거나 BODY 안의 가로 Container에 중첩되어 있어도 동일하게 가용 폭을 Fill로 채운다. 적용을 위해 기존 Container의 개수·부모·순서·역할을 임의로 바꾸지 않는다.
- LNB 없이 `Main + 우측 단계 패널`로 구성된 집중형 화면은 `Main=Fill`, 우측 패널316px 고정, 두 영역 간격32px을 적용한다. BODY1440·좌우 padding40에서는 Main의 계산 폭은1012px이다. 1012를 고정 폭으로 입력하지 않는다.
- 우측 패널이 숨겨지거나 제거되면 Main은 남은 전체 콘텐츠 폭으로 확장한다. LNB가 없는 이 구성의 계산 폭은1360px이며, 비노출 패널을 위한 빈 열이나 추가 gap을 남기지 않는다. 실제로 노출되는 우측 단계 패널은 기획에 따라 유지한다.

### 3.0.1 HEADER의 Breadcrumbs Area 구조·padding·정렬 (2026-11-10 사용자 확정)

Breadcrumbs는 아래의 **화면 전체 폭 배경 영역 → 중앙 고정 폭 래퍼 → 실제 Breadcrumbs 인스턴스** 구조로 사용한다.

```text
## HEADER                              V / Fill W·Hug H
├─ GNB / Channel
└─ Breadcrumbs Area                    H / Fill W·Hug H
   │                                   primary CENTER / counter CENTER
   │                                   padding 상하16·좌우40 / gap0
   └─ Breadcrumbs                      사용자 정의 래퍼 FRAME
      │                                V / Fixed W1440·Hug H
      │                                primary MIN / counter MIN
      │                                padding 상하0·좌우40 / gap0
      └─ Breadcrumbs                   실제 컴포넌트 INSTANCE
                                       H / Hug W·Hug H
                                       primary MAX / counter CENTER
                                       padding0 / gap4
```

| 요소 | Width / Height | Padding (상·우·하·좌) | Align |
|---|---|---|---|
| Breadcrumbs Area | Fill / Hug | 16 / 40 / 16 / 40 | H: primary CENTER, counter CENTER |
| Breadcrumbs 래퍼 FRAME | Fixed1440 / Hug | 0 / 40 / 0 / 40 | V: primary MIN, counter MIN |
| 실제 Breadcrumbs INSTANCE | Hug / Hug | 0 / 0 / 0 / 0 | H: primary MAX, counter CENTER |

- 화면1920 기준 Area는1920, 래퍼는1440으로 중앙에 놓인다. 래퍼의 x=240은 중앙 정렬의 결과이며 좌표로 고정하지 않는다. 실제 Breadcrumbs는 래퍼 왼쪽 padding40에서 시작하므로 화면 기준 시작점은280으로 BODY 내부 콘텐츠의 왼쪽 기준선과 일치한다.
- **Area의 좌우 padding40과 중앙 래퍼의 좌우 padding40을 모두 유지한다.** Area는 남은 폭 안에서1440 래퍼를 중앙 정렬하므로, 두 padding을 단순히 더해 실제 시작점이 화면 왼쪽80이라고 해석하지 않는다.
- 실제 Breadcrumbs 인스턴스는 가로 Hug를 유지한다. 내부 primary MAX는 인스턴스 내부 정렬 속성이며, 경로 전체를 화면 오른쪽으로 보내는 배치 규칙이 아니다. 바깥 래퍼의 MIN 정렬로 왼쪽에 배치한다.
- Area는 높이를48로 고정하지 않는다. 현재 경로 높이17 + 상하 padding16×2로 **높이49**이며, 래퍼와 Area 모두 Hug로 계산한다. 실제 인스턴스 폭258은 현재 경로 문구의 결과로, 고정하지 않는다.
- Area 배경은 `surface/neutral/tertiary-muted`를 사용한다. 안쪽 래퍼는 fills=[]로 배경을 중복하지 않는다.
- 실제 Breadcrumbs는 기존 라이브러리 인스턴스와 내부 `IconButton + slot-depth`를 유지한다. 인스턴스 내부 gap4와 슬롯 gap4를 보존하며 Detach하지 않는다. 경로 문구·단계 수는 각 화면 기획에 따른다.
- 이 규칙은 HEADER의 경로 영역 규칙이다. BODY의 Main/Container 2 Fill 및 우측 단계 패널 정책과 구별한다.

#### 확인한 변수·컴포넌트

| 용도 | 현재 바인딩 이름 / 값 | key |
|---|---|---|
| Area 좌우 padding | `spacing/6xl` / 40 | `9f3a6e1ca84e9627129a8315526a0ebd5bc65412` |
| Area 상하 padding | `spacing-xl` / 16 | `f6ed9bcb1199b98acebb4a8e1a34b9cec6379707` |
| 래퍼 좌우 padding | `spacing-5xl` / 40 | `4566df02bcaf74d199c2b8870a36049bd036affa` |
| Area 배경 | `surface/neutral/tertiary-muted` | `95125509c3b477bfe6aab61ecc3b3092bd863eec` |
| Breadcrumbs | 실제 컴포넌트 | `e6d42619270a362ad38550ac016f3c7dc408fd83` |

변수명이 서로 다른 토큰 체계에 속하므로 이름만 보고 값을 혼동하지 않는다. 위 값·실제 바인딩을 기준으로 적용하며 참조 화면 링크는 기록하지 않는다.

### 3.0.2 검증된 기존 화면의 헤더·푸터 재사용 (2026-11-11 사용자 확정)

- **신규 화면의 `## HEADER`와 `## FOOTER`는 검증된 기존 기준 화면에서 복제하여 재사용하는 것을 기본으로 한다.** 매번 새로 조립하거나 동일한 구조·컴포넌트·토큰을 반복 조회하지 않는다.
- 실제 컴포넌트 인스턴스 연결, 내부 계층, 텍스트 스타일, 변수 바인딩, padding·gap·align을 유지한다. 인스턴스를 Detach하거나 시각적으로 비슷한 요소로 다시 만들지 않는다.
- 개인/기업 채널, 로그인 상태 등 해당 화면에 필요한 variant만 변경한다. Breadcrumbs의 경로 문구 등 화면별 내용은 기획에 맞게 변경하되 기존 구조와 스타일을 유지한다.
- **서체·크기·굵기·행간·자간을 임의로 덮어쓰지 않는다.** 메뉴 문구를 바꾸는 과정에서 일부 메뉴에만 다른 텍스트 스타일을 적용하지 않는다. 선택 상태는 해당 컴포넌트의 variant로 처리한다.
- 화면 전체 폭1920 및 기존 중앙 콘텐츠 폭 규칙을 유지한다. HEADER 내부 Breadcrumbs Area는 3.0.1의 구조·padding·align을 함께 재사용한다.
- 제작과 상세 검수의 중심은 새로 구성하는 `## BODY`에 둔다. 재사용한 헤더·푸터는 대상 화면의 채널·로그인 상태·가로 정렬·잘림·서체 유지 여부를 한 번 확인하고, 문제가 없으면 반복 검수하지 않는다. 수정한 부분이 있으면 그 영향 범위만 추가 확인한다.
- 이 방식으로 반복적인 조회·조립·검수에 드는 토큰과 작업 시간을 줄이고, 공통 영역의 스타일 불일치를 예방한다.
- 적합한 검증 기준 화면이 없거나 필수 규칙과 충돌하면 기존 디자인 시스템 컴포넌트로 구성하고 필요한 검수를 수행한다. 재사용 기준으로 삼는 화면의 링크는 이 MD에 추가하지 않는다.

### 3.0.3 와이어프레임의 입력·데이터 영역을 테이블로 변환 (2026-11-11 사용자 확정)

- **테이블 기본 규칙의 명시적 예외:** 개별 입력에 대응하는 행 라벨·항목 제목이 기획에 명확하지 않아 라벨/값 열 구성이 부자연스러운 경우, 억지로 Table Header를 만들지 않고 P25의 `섹션 제목·설명 + Container 내부 입력 조합`을 사용한다. 상위 섹션 제목이 있다는 이유만으로 입력별 라벨도 있는 것으로 간주하지 않는다. 행 라벨이 명확한 일반 입력·데이터는 기존 Table 원칙을 유지한다.

- **와이어프레임에서 박스·카드 형태로 표현되더라도 입력 폼과 입력된 데이터가 노출되는 영역은 기본적으로 `Title / Section + Table` 형식으로 제작한다.** 기획상의 필드·값·편집 가능 여부·선택 상태·액션은 보존하고 박스 외형을 그대로 복제하지 않는다.
- 실제 `Table` Auto Layout을 Grid로 구성하고 라벨 열은 해당 표의 기준 고정 폭, 값·입력 영역은 Fill을 적용한다. 입력 컨트롤은 실제 디자인 시스템 인스턴스로 셀 내부에 배치한다. 여러 입력값·버튼은 셀 안에서 Auto Layout으로 조합한다.
- 제목↔Table gap20, 독립 정보 섹션 사이 gap48을 적용한다. Table의 행 높이는 셀 콘텐츠에 맞게 Hug로 계산하고 같은 행의 셀 높이를 맞춘다.
- **고객정보수정 화면의 ‘기본정보’ 제목 밑 설명은 기본정보 테이블 하단의 `TextList / Unordered`로 배치한다.** Table↔설명16, 설명은 size14를 사용한다. 복수 설명은 실제 `TextList Group`으로 묶고 gap4를 적용한다.
- 분할된 기획안이 하나의 화면을 뜻하면 정보 순서를 유지해 하나의 세로 화면으로 합친다. ‘이전에 이어서/다음에 이어서’와 같은 기획 문서 연결 표시는 실제 UI에 넣지 않는다.

### 3.0.4 입력 폼의 공통 래퍼 — Container와 Grid

- 신규 입력·선택 섹션과 기존 화면의 폼 래퍼를 전환할 때는 KBDS PC `Container` 인스턴스 하나로 섹션 하나를 감싼다. 기존 `InputField Box` 사용자 정의 프레임 규칙은 이 기준으로 대체한다. 실제 `InputField`·`SegmentedControl`·선택 카드 등 내용은 컴포넌트 인스턴스를 유지한다.
- `Container`는 `radius=12` (컴포넌트 키 `0f04913cd6ab4ed79f1a22b2f7d0b7db56a3a63f`), 세로 Auto Layout, Fill W·Hug H다. `Shadow: on=false`, `Surface: color=white`, `Border: color=gray`, `Padding: left-right=32, top-bottom=32`를 사용한다. 입력 영역은 `Padding > Slot`에 넣는다. `Surface`와 `Border`는 인스턴스 내부 설정으로 관리한다. 업무별 표면 예외는 해당 패턴을 따른다.
- 안쪽 테두리 두께는 내부 `Border`의 네 면 모두 `stroke/md` 1px에 바인딩하고, 테두리 색상은 `border/neutral/secondary-muted`를 유지한다. 테두리는 내부 `Border`에서 오버레이로 표시되며 콘텐츠의 padding32 계산에 포함하지 않는다. 사방 padding32는 `Padding`의 `spacing/5xl`로 관리한다.
- `Padding > Slot`의 직속 자식 사이 간격은 24px (`spacing/3xl`)이다. 별도 행 라벨 없이 세로로 쌓는 폼은 Slot에 `InputField Group`을 넣고 항목 사이를 16px (`spacing/xl`)로 설정한다. 개별 입력 및 입력 조합은 폭500px을 적용한다. 행 라벨이 있는 2열 폼은 아래의 실제 Grid `Body`를 사용한다.

#### 기본형 본문 구조와 섹션 간격

```text
Container 2                     V / Fill W·Hug H / gap48 (spacing/7xl)
├─ Title / StepIndicator        H / Fill W·Hug H / padding0
├─ Container Group              연속 섹션 / V / Fill W·Hug H / padding0 / gap24
│  ├─ Container                 KBDS 인스턴스
│  │  └─ Padding > Slot         Title / Section을 담는 Title, 입력 Grid Body
│  └─ Container                 다음 섹션
└─ ButtonGroup                  V / Fill W·Hug H / padding0 / 가운데 정렬
```

- 기본형에서 섹션 제목·안내가 있으면 `Padding > Slot`의 첫 자식으로 `Title` 프레임을 두고 실제 `Title / Section`을 사용한다. `Title`은 Fill W·Hug H, padding0이다. 제목과 설명은 8px, 제목 묶음과 아래 Grid `Body`는 24px로 배치한다.
- 폼 섹션 하나는 본문에 직접 배치하고, 연속된 섹션은 `Container Group`에 순서대로 배치한다. 상단 제목과 폼, 폼과 하단 CTA 사이는 본문 Auto Layout 간격 48px을 사용한다. `Title / StepIndicator`와 하단 `ButtonGroup` 래퍼의 패딩은 0px이다.

#### 집중형 본문 구조와 섹션 간격

```text
Container 1                     H / gap32 (spacing/5xl) / 위쪽 정렬
├─ Title / Contents             V / Fill W·Hug H / padding0 / gap48 (spacing/7xl)
│  ├─ Title                     페이지 제목 영역
│  └─ Title / Container         V / Fill W·Hug H / padding0 / gap20 (spacing/2xl)
│     ├─ Title / Headline       실제 인스턴스 / Fill W·Hug H / KBFG Text Bold20/28
│     └─ Container              KBDS 인스턴스 / radius=12 / Fill W·Hug H
│        └─ Padding > Slot      사방 padding32는 Padding에서 적용
│           └─ InputField Group 입력 항목 / V / Fill W·Hug H / gap16 (spacing/xl)
└─ Process                      우측 단계 패널 / Hug H / StepIndicator / Vertical
```

- `Title / Contents` 옆에 `Process`가 보이면 `Title / Headline`과 `Container`를 같은 섹션의 형제로 배치한다. 앞으로 생성하거나 전환하는 두 요소의 래퍼는 `Title / Container`로 명명한다. 제목과 `Container` 사이는 래퍼 Auto Layout에서 20px, 본문 섹션 사이는 48px로 둔다. 우측 단계 패널은 위쪽 정렬하고 P04를 따른다.
- 선택 카드가 있는 섹션은 Slot에 `Card Group`을 넣어 16px 간격으로 배치한다. 카드별 선택 상태와 라디오 표시는 KBDS 인스턴스 속성으로 제어한다.
- 집중형에서 항목과 값을 확인하는 정보 박스는 P05의 `Title / DataList Groups`와 `Data Block` 구조를 따른다.

#### Grid 구조와 셀 구성

```text
Padding > Slot                  Container 내부 / V / Fill W·Hug H / gap24
├─ Title                        V / Fill W·Hug H / padding0 / gap0 / 섹션 제목이 있을 때
│  └─ Title / Section           실제 인스턴스 / 슬롯 내부 gap8
└─ Body                         GRID / Fill W·Hug H / padding0 / 행·열 gap24
   ├─ Title                     왼쪽 셀 / V / Fill W·H / 상단 padding8
   │  └─ Title / Element        실제 인스턴스 / Fill W·Hug H
   ├─ Body                      오른쪽 셀 / V / Hug W·H / padding0 / gap8
   │  └─ InputField             Fixed W500·Hug H / hasTitle=false
   ├─ Title                     다음 행의 왼쪽 셀
   │  └─ Title / Element        실제 인스턴스
   └─ Body                      다음 행의 오른쪽 셀
      ├─ SegmentedControl       Fixed W500·Hug H / hasTitle=false
      └─ InputField             Fixed W500·Hug H / hasTitle=false / 필요 시 Footer 유지
```

- 바깥 `Body`는 Figma의 실제 **Grid Auto Layout**이다. 왼쪽 트랙 `FIXED 160px`, 오른쪽 트랙 `FLEX 1fr`, 모든 행은 `HUG`로 설정한다. `gridRowGap`과 `gridColumnGap` 모두 `spacing/3xl` 24px로 바인딩한다. Grid 자체는 부모의 폭을 채운다.
- `ROW_AUTO_FLOW`로 같은 행의 `Title`과 `Body`를 순서대로 배치한다. 행 수는 입력 항목 수에 맞추고, 각 셀은 한 행과 한 열을 차지한다. 오른쪽 열은 가용 폭을 채우고 그 안의 `Body`는 왼쪽에 붙여 배치한다. 라벨 왼쪽에서 입력이 시작하는 위치까지는 184px이다. `160 + 24 + 500`은 라벨과 컨트롤이 차지하는 폭이며 Grid 폭은 Fill이다.
- Table을 입력 폼으로 변환할 때 원본 `Table / Header`의 항목명을 같은 행 왼쪽 셀의 실제 `Title / Element`에 일대일로 매핑한다. 오른쪽 `InputField`·`SegmentedControl`의 `hasTitle`은 false로 설정한다. 원문의 제목·항목 순서·`(선택)` 표기와 입력값·placeholder·Footer·Affix·안내 및 선택/disabled/entered/error 상태를 보존한다. 제목을 임의의 일반 텍스트나 `Item / Label`로 다시 그리지 않고, 기존 KBDS 인스턴스는 Detach하지 않는다.
- 왼쪽 `Title` 셀은 상단 padding8로 첫 컨트롤과 정렬한다. 오른쪽 `Body`의 내부 gap은8이다. 전화번호처럼 선택 버튼과 입력이 같은 항목이면 오른쪽 셀 하나에 세로로 묶는다. 안내·글자 수는 해당 입력 컴포넌트의 Footer로 유지한다.
- 오른쪽 기본 입력과 선택 영역은 폭500, 높이 Hug다. 첨부처럼 외부 버튼과 입력을 나란히 두는 경우 오른쪽 셀 안의 `InputField / BoxButton`만 H Auto Layout으로 구성한다. 해당 조합의 전체 폭500, 내부 gap8, 입력 Fill, 버튼 영역 Hug, 컨트롤 상단 정렬을 적용한다. 버튼은 실제 KBDS 인스턴스를 사용한다.
- 항목명이 없는 입력은 기획에 맞춰 P25를 적용한다. 행 제목이 있는 폼의 2열 Grid는 같은 모양의 가로 행 래퍼나 로컬 가로 조합 컴포넌트로 대체하지 않는다.

#### 서체와 표면

- 기본형 섹션 제목은 `Title / Section`의 KBFG Text Bold18/25, 집중형 섹션 제목은 `Title / Headline`의 KBFG Text Bold20/28을 사용한다. 기본형 섹션 설명은 KBFG Text Light14/20, Grid 항목 제목은 `Title / Element`의 KBFG Text Bold14/20을 사용한다. 숫자는 공통 Pretendard 규칙을 따른다. 한 줄 입력의 기본 높이40과 네이티브 상태별 토큰을 유지한다. P10의 명시적 표면 예외는 해당 패턴을 따른다.

#### 확인한 입력 폼 스타일 토큰

| 용도 | 변수 이름 / 확인값 | key |
|---|---|---|
| 본문에서 제목·입력 폼·CTA 사이 간격 | `spacing/7xl` / 48 | `0828de47528b32f0cd679d06a75e61169b841246` |
| 폼 박스 사이, Box 내부 제목·입력 사이, Grid 행·열 간격 | `spacing/3xl` / 24 | `66fd0b70f3b70ba3c427cc46afb3ea70baf7680e` |
| Container 내부 Padding | `spacing/5xl` / 32 | `403b2e3136ffc6d8206f6e63e2f62f235a5d3ae8` |
| 라벨 상단 여백, 내부 입력·버튼 간격 | `spacing/md` / 8 | `2277b8d1df86cdf8204cdac92209643941df242f` |
| Container 라운드 | `radius/md` / 12 | `16da1cc97c57d6761a55ddc78acdbee223f04119` |
| Container 내부 Border의 네 면 두께 | `stroke/md` / 1 | `74a325f74c4c0478bb096db37a311858ac4c6b7e` |
| Container 내부 Surface 배경 | `surface/neutral/quaternary-muted` / 밝은 모드 흰색 | `17f1d5c43fa25e1bdd6bffde1ae45e66dd0649b7` |
| Container 내부 Border 색 | `border/neutral/secondary-muted` | `b7d97fe994ce50583baebda8b3b90b2f51b5ed6a` |

변수 이름보다 실제 key·값·모드 바인딩을 확인한다. 위 key는 재사용 가능한 변수 key이며 파일 종속 node ID가 아니다.

#### 완료 검수

- `Container`가 실제 KBDS 인스턴스인지, 내용이 `Padding > Slot`에 있는지 확인한다. 저장 후 내부 `Border` 네 면의 1px 변수 연결과 padding32를 확인한다.
- 기본형은 본문의 제목·입력 폼·CTA 사이 48px, 연속 섹션 사이 24px, 슬롯 내부 제목과 Grid 사이 24px을 확인한다. 집중형은 `Title / Contents`와 `Process`의 형제 배치와 외부 제목·`Container` 사이 20px, 내부 입력·선택 카드 간격 16px을 확인한다.
- 저장 후 `Body`가 `GRID`이며 트랙이 160px 고정 + 1fr, 행 높이가 Hug, 행·열 간격이 각각 24px인지 확인한다. 같은 행의 `Title`과 `Body`가 서로 다른 열에 있고, 왼쪽 제목과 오른쪽 컨트롤이 중복 없이 노출되는지 확인한다.
- Grid에서 입력 영역500과 입력+버튼 조합 전체500을 확인한다. 제목 및 입력 상태 보존, 토큰·서체·화면의 잘림과 겹침을 확인한다. 참조 URL과 파일 종속 노드 ID는 MD에 기록하지 않는다.

### 3.1 화면의 기본 3단 구조
일반 화면은 최상위에서 다음 3개 기본 영역 프레임으로 분할합니다. (Popup 컴포넌트 내부 영역명은 대소문자를 구분하여 `Header`, `Body`, `Footer` 사용)

```text
화면
├─ ## HEADER
├─ ## BODY
└─ ## FOOTER
3.2 ## BODY 기본 레이아웃 속성Width: 1440px (고정)Height: Hug contentsAuto Layout Flow: HorizontalPadding: 48px 40px (상하 48px, 좌우 40px)Gap: 기본 48px (LNB 배치 시 32px)3.3 LNB 및 2단 본문 레이아웃 구조LNB가 포함된 화면 구조는 ## BODY 하위에 Container 1과 Container 2로 나누어 가로 배치합니다.## BODY Gap: 32pxLNB 영역: Container 1 (Width: 316px)메인 콘텐츠 영역: Container 2 (Width: Fill container, 우측 별도 영역이 없는 2열 구성에서는 계산 폭1012px)Plaintext## BODY (flow: horizontal, gap: 32px, padding: 48px 40px, width: 1440)
├─ Container 1 (LNB, width: 316)
└─ Container 2 (Main Contents, width: Fill → 현재 2열 계산 폭1012)
4. 컴포넌트 조합 및 패턴별 세부 규칙Tab(1depth) 우측 버튼 조합: Slot > tabs 안에 Tab과 BoxButton을 배치할 수 있습니다. Tab(1depth)과 [Tab(2depth) / SummaryBox] 묶음 사이 gap은 20px, Tab(2depth)과 SummaryBox 사이 gap은 24px입니다. 상세는 6장 P09를 따릅니다.4.1 상단 타이틀 및 인포박스 간격## HEADER 다음: Title / Page 배치Title / Page + Infobox / FullWidth 조합:Title / Page와 Infobox / FullWidth 사이 간격: 48pxInfobox / FullWidth와 그 다음 하단 콘텐츠 사이 간격: 48pxPagination / Basic 배치: 상단 콘텐츠와의 간격 16px4.2 Table 컴포넌트 규칙테이블 하단 더보기: Table 바로 아래 또는 TextButton Group / TextButton Group 다음에 더보기 Button Area를 배치할 때 간격은 16px (spacing/xl)입니다. 더보기는 중앙 정렬의 BoxButton secondary/small, 폭120·높이40, 선행 line-plus 아이콘을 사용합니다. 상세는 6장 P17을 따릅니다.Title / Section + Table 조합: 제목과 Table 사이 gap은 20px (spacing/2xl)입니다. 데이터 없음은 Feedback small과 바깥 래퍼 상하 padding 32px, Feedback 아이콘·문구 간격 16px를 적용하며 상세 상태 구성은 6장 P08을 따릅니다.Table 제작 기본: Table이라는 Auto Layout 프레임을 생성하고 Grid로 설정합니다. 열별로 고정 폭과 Fill을 조합하며 실제 Grid의 row/column gap을 사용합니다. 트랙 HUG/FLEX와 자식 셀 FIXED/FILL을 구별하고, 상세 실측과 제작 기준은 6장 P06을 따릅니다.반응형 높이 맞춤 (Fill):Table / Header 또는 Table / Cell이 수평으로 배치될 때, 한쪽 셀의 콘텐츠 증가로 높이가 커지면 상대적으로 작은 쪽의 높이 값을 fill로 설정합니다.Title / Headline + Table 조합:Title / Headline과 Table 사이 간격: gap: 20px동일한 [Title / Headline + Table] 그룹이 하단에 반복될 경우 그룹 간 간격: 48px테이블 하단 설명 텍스트 (TextList / Unordered):테이블 하단에 단일 또는 복수의 TextList / Unordered가 조합될 경우 간격: gap: 16px이때 사용되는 TextList / Unordered의 폰트 사이즈: size: 144.3 콘텐츠 박스 3종 (Card / Surface, Data Block, Text Box) 분류 및 제작 기준구분Card / SurfaceData BlockText Box주된 목적정보와 사용자 동작의 결합사실 데이터 조회·대조설명·안내·주의·상태 전달사용 예시계좌·상품 선택, 상세 이동, 이체이름, 전화번호, 계좌정보, 금액유의사항, 상담센터 안내, 상태 설명사용자 동작박스 전체 또는 내부 요소에 동작 있음박스 자체에는 동작 없음정보 전달이 주목적 (동작 없음)제작 방식실제 디자인 시스템 컴포넌트 인스턴스Auto Layout 프레임으로 직접 구성Auto Layout 프레임으로 직접 구성주요 콘텐츠원형 Slot·Card 하위 컴포넌트Title, DataListTitle, Text, TextList, Divider1) Card / Surface최신 디자인 시스템의 실제 Card / Surface 인스턴스를 유지하며 절대 Detach하지 않습니다.기본 내부 패딩: 32px (사방). 단, 6장 P11의 Body/Footer 분리형 조회 카드는 Card / Surface 자체 padding을 0으로 설정하고 Slot 내부 Body에 위32·좌우32·아래16, Footer에 상하16·좌우20을 적용합니다. 바깥 기본 padding 32와 중복하지 않습니다.제목/설명 구성: 제목은 Card / Body / Group-A, 설명·목록은 Card / Body / Group-C의 해당 variant 사용간격: Groups 간격 16px, 설명 목록용 Group 내부 간격 12px라디오 선택형 Card:Card / Header / Affix — variant=radio (24×24px) 사용Body: 가로 Auto Layout, 가로 Fill, 세로 Hug, gap: 12pxGroups: 가로 Fill카드당 Affix는 1개만 노출하며 카드와 라디오의 선택/비활성 상태를 일치시킵니다.2) Data Block사실 데이터 조회 목적의 Auto Layout 프레임입니다.PlaintextData Block
├─ Title — 필요한 경우
└─ DataList Group — gap: 12px
   ├─ DataList
   └─ DataList
레이아웃: Vertical Auto Layout (가로 Fill, 세로 Hug)내부 패딩: 사방 32px내부 간격 (Gap): 16px (spacing/xl)Radius: 20px (radius/2xl)Fill: surface/neutral/quaternary-mutedBorder: stroke/md + border/neutral/secondary-muted (항상 아웃라인형)DataList 속성: 기본값 layout=split, size=14, hasDivider=falseDataList Group: 복수 DataList일 때 묶으며 gap: 12px 적용 (단일 쌍이면 Group 없이 직접 배치)3) Text Box설명·이용 안내·주의·상태 전달 목적의 Auto Layout 프레임입니다.PlaintextText Box
├─ Title / Section — 필요한 경우
└─ TextList Group
   ├─ TextList / Unordered
   └─ TextList / Unordered
레이아웃: Vertical Auto Layout내부 패딩: 사방 32px내부 간격 (Gap): 16px (spacing/xl)Radius: 14px (radius/lg)스타일 옵션:아웃라인형: Fill surface/neutral/quaternary-muted / Border stroke/md + border/neutral/secondary-muted (독립 영역 경계 필요 시)회색 배경·무테형: Fill surface/neutral/tertiary-muted / Border 없음 (strokes: []) (보조 안내 구분 및 테두리 중첩 방지 시)4.4 박스 분류 판정 및 반복 배치 규칙사실 데이터에 상태 Label/Badge가 붙어 있어도 동작이 없으면 Data Block입니다.전화번호나 이메일이 포함되어도 안내 문맥이 주목적이면 Text Box입니다.Data Block 외부에 형제 Button Area가 있어도 박스 자체에 동작이 없으면 Data Block을 유지합니다.반복 배치 및 열거 간격:Card / Surface, Data Block, Text Box가 열거될 때의 간격: gap: 12px반복 묶음은 실제 Auto Layout의 Card Group, Data Block Group, Text Box Group으로 명명합니다.반복 자식 요소에 숫자 순번(Card 1, Card 2 등)을 임의로 붙이지 않습니다.4.5 버튼 조합 및 하단 CTA 패턴4.5.1 최하단 CTA (ButtonGroup)화면 최하단 주요 액션 버튼 영역 규격입니다.래퍼 명칭: Container [숫자]컴포넌트: ButtonGroup컴포넌트 속성: count: multi, size: large내부 슬롯 (slot-button) 구성: BoxButton 2개 배치좌측 버튼 (부정/이전 등): variant: tertiary우측 버튼 (긍정/다음 등): variant: primary두 버튼 간격: gap: 12pxPlaintextContainer [N]
└─ ButtonGroup (count: multi, size: large)
   └─ slot-button (gap: 12px)
      ├─ BoxButton (variant: tertiary) — 좌측 / 부정
      └─ BoxButton (variant: primary) — 우측 / 긍정
4.5.2 본문 중간 보조 버튼 조합최하단 CTA 외에 본문 중간 특정 콘텐츠 그룹과 버튼이 결합할 때의 규격입니다.컴포넌트: BoxButton (variant: secondary, size: medium)간격: 선행 콘텐츠 그룹과 버튼 사이 간격 gap: 24px레이어 구조: [콘텐츠 그룹] / Button AreaPlaintext[콘텐츠 그룹] / Button Area (gap: 24px)
├─ [콘텐츠 그룹] (예: Card Group, InputField Group 등)
└─ Button Area
   └─ BoxButton (variant: secondary, size: medium)
4.6 단계형 화면 (Step Indicator)스텝을 나타내는 화면 상단 타이틀 영역 규격입니다.Container [숫자] 프레임 내부에서 Title / Page 우측에 StepIndicator / Horizontal을 가로 배치합니다.PlaintextContainer [N] (Auto Layout Horizontal)
├─ Title / Page
└─ StepIndicator / Horizontal
4.7 완료 화면 (Feedback)업무 완료 또는 결과 안내 화면 패턴입니다.Container 1 내부에 Feedback 컴포넌트를 배치합니다.Padding: 20px 0 (상하 20px, 좌우 0)Plaintext## BODY
└─ Container 1 (padding: 20px 0)
   └─ Feedback
5. 레이어 명명 및 그룹핑 규칙 (12장)최상위 화면 프레임의 이름은 61.9장의 화면ID_화면명 규칙을 따릅니다. 화면 내부의 사용자 정의 레이어 및 그룹은 아래 명명 규칙을 적용합니다.12.0 참조 화면 학습과 생성 시 적용 우선순위참조 화면의 간격, 패딩, 크기, 서체, 색상, 컴포넌트 변형, 시각적 위계를 파악하여 규칙으로 정리합니다.참조 화면의 ## BODY 내부 레이어 이름과 미정리 상태(잘못된 Group 명칭, 불필요한 중간 래퍼 등)는 복제 기준으로 삼지 않습니다.신규 화면 생성 시 기획상의 역할과 본 절(12.1~12.11)의 명명 규칙을 우선 적용합니다.기존 화면 정리 시 Container의 개수, 부모, 순서, 역할 분할을 임의로 변경하지 않습니다.디자인 시스템 인스턴스의 원형 이름과 내부 고유 계층을 유지하며, 정리를 위해 인스턴스를 Detach하지 않습니다.12.1 기본 원칙사용자 정의 레이어/그룹 이름은 역할을 알 수 있는 영문(PascalCase 등)으로 작성합니다.디자인 시스템 컴포넌트의 원형 이름과 내부 고유 계층은 그대로 유지합니다.관련 항목은 이름만 Group으로 변경하지 않고 실제 Auto Layout으로 묶습니다.12.2 화면의 기본 영역화면: ## HEADER, ## BODY, ## FOOTERPopup 컴포넌트 내부: Header, Body, Footer12.3 Container 명명 규칙본문 Container가 1개인 경우: Container본문 Container가 복수인 경우: 위에서부터 순서대로 Container 1, Container 2, Container 3으로 명명개별 Slot 내부에서도 동일한 기준을 적용합니다.다른 화면이나 다른 Slot의 Container 개수는 합산하지 않습니다.Plaintext## BODY
├─ Container 1
├─ Container 2
└─ Container 3
12.4 동일 항목의 반복 ([명칭] Group)동일한 종류 및 역할의 항목이 복수로 반복되면 Auto Layout으로 묶고 [명칭] Group으로 명명합니다. 자식 요소는 원래 이름을 유지하며 순번(InputField 1 등)을 붙이지 않습니다.PlaintextInputField Group
├─ InputField
├─ InputField
└─ InputField
그룹 명칭 예시:Text GroupTextList Group (본문 gap 8px / spacing/md, 보조 안내 gap 4px / spacing/xs)InputField GroupDataList Group (기본 gap: 12px)Card Group (기본 gap: 12px)Data Block Group (기본 gap: 12px)Text Box Group (기본 gap: 12px)Accordion GroupRadio GroupCheckbox Group12.5 단일 항목의 래퍼입력 폼은 단일 항목이어도 3.0.4에 따라 실제 KBDS Container 인스턴스로 감쌉니다. 그 밖에 단일 항목을 배치 목적으로 감싸는 경우 Group을 붙이지 않고 해당 컴포넌트 명칭을 그대로 사용합니다.PlaintextContainer (실제 KBDS 입력 폼 래퍼)
└─ InputField (컴포넌트 인스턴스)
12.6 서로 다른 두 요소의 결합 ([요소 1] / [요소 2])실제 구성 요소의 대표 명칭을 /로 연결합니다. 세부 유형(Title / Page, Title / Section)은 대표 명칭인 Title로 정리하며, Group이나 Button Area와 같은 역할 명칭은 보존합니다.자식 구성부모 레이어 이름Title / Page + InputFieldTitle / InputFieldTitle / Section + InputField GroupTitle / InputField GroupTitle / Section + List GroupTitle / List GroupTitle / Element + TextTitle / TextInputField Group + Button AreaInputField Group / Button AreaCard Group + Button AreaCard Group / Button AreaText + TextList GroupText / TextList Group12.7 여러 종류의 콘텐츠 결합 ([첫 요소] / Contents)서로 다른 3개 이상의 덩어리 또는 제목과 복합 본문을 묶을 때는 [첫 요소의 대표 명칭] / Contents로 명명합니다.PlaintextTitle / Contents
├─ Title / Page
├─ InputField Group
└─ Accordion
PlaintextTitle / Contents
├─ Title / Section
└─ Text / TextList Group
복수의 제목-콘텐츠 조합을 아우르는 상위 래퍼 역시 Title / Contents를 사용하며, 동일한 결합 명칭을 상·하위로 중첩하지 않습니다.12.8 Text와 TextList 구분단일 일반 본문:PlaintextText
└─ Content
복수 일반 본문:PlaintextText Group
├─ Text
│  └─ Content
└─ Text
   └─ Content
복수 TextList:PlaintextTextList Group (본문 gap 8px / spacing/md, 보조 안내 gap 4px / spacing/xs)
├─ TextList / Unordered
└─ TextList / Unordered
혼합 본문:PlaintextTitle / Contents
├─ Title / Element
└─ Text / TextList Group
   ├─ Text
   │  └─ Content
   └─ TextList Group
      ├─ TextList / Unordered
      └─ TextList / Unordered
일반 Text만 반복되는 그룹을 TextList Group으로 명명하지 않습니다.Text와 TextList가 결합된 전체를 TextList Group으로 명명하지 않습니다.12.9 버튼 영역 (Button Area)본문의 독립적인 버튼 그룹 또는 영역은 Button Area로 명명합니다.PlaintextInputField Group / Button Area
├─ InputField Group
│  ├─ InputField
│  └─ InputField
└─ Button Area
   └─ BoxButton

```

---

## 6. 삭제 예정 참조 화면의 재사용 패턴

다음 기록은 2026-11-10 Figma 원본의 구조·서체·스크린샷을 직접 확인한 결과다. 원본 화면이 삭제되어도 패턴을 재사용할 수 있도록 실측값과 컴포넌트 참조를 보존한다. 향후 전달되는 참조 화면도 이 절에 누적한다.

- 기존 필수 디자인 규칙과 원본 기획안을 우선한다. 참조 화면의 미정리 명칭·중첩은 복제하지 않는다.
- px 값은 실측 설명이며 생성 시 디자인 시스템 토큰을 사용한다. 바인딩 확인값과 적용 제안을 구분한다.
- 조건부 노출의 업무 조건은 기획안에 따르며, 아래에서는 확인된 현재 상태와 향후 구성 원칙을 구분한다.

### P01. 목록 상단 총 건수·도구 / 목록 하단 텍스트 버튼·일괄 변경

#### 원본과 기록 범위

- 확인일: 2026-11-10
- 파일: `03. 고객정보 관리` / fileKey `2MavuzZhNpHpqer5fk3ML4`
- 페이지: `01. 고객정보조회/수정(기획 v0.81)` / `2:278`
- 화면: `Case_관리_2` / `88:23627` / 표시 제목 `자주쓰는 계좌관리`
- 사용자 지정 출발점: `Container 3` / `88:23650`
- 원본 화면은 1440×1667, 본문은 1440×1158. 본문의 콘텐츠 폭은 1360이다.
- 구조·서체를 Plugin API로 확인하고 화면 스크린샷과 대조했다. Figma 원본은 수정하거나 삭제하지 않았다.
- 보존 범위는 그룹 관계, 간격, 상·하단 도구 패턴이다. 전체 표의 모든 데이터/셀, 헤더·푸터를 복원하는 명세는 아니다.

#### 1. 원본 계층

```text
Case_관리_2
├─ ## HEADER (기업용헤더 X)              1440×157
├─ ## BODY                              V / gap 48 / padding 48 40
│  ├─ Container 5                       Title / Page
│  ├─ Container 2                       Infobox / FullWidth
│  ├─ Container 3                       V / gap 20
│  │  ├─ Tab                            1depth / 높이 60
│  │  └─ Amount / Contents [외부]         V / gap 20
│  │     ├─ Amount / Contents [상단 행]   H / gap 20 / 아래 정렬
│  │     │  ├─ Amount                   Fill W / Hug H
│  │     │  │  ├─ Left                  총 건수
│  │     │  │  └─ Right                 23 + 건
│  │     │  └─ BoxButton Group / InputField
│  │     │     ├─ BoxButton Group       H / gap 8
│  │     │     │  ├─ BoxButton          계좌순서변경
│  │     │     │  └─ BoxButton          계좌그룹관리
│  │     │     └─ InputField            그룹 전체
│  │     └─ Table [외부 래퍼]            V / gap 16
│  │        ├─ Table [실제 표]           GRID / 1360×540
│  │        └─ TextButton Group / Contents
│  │           ├─ TextButton Group      필터 / 검색 / 편집
│  │           └─ Text / Contents       H / gap 8
│  │              ├─ Text               다중선택 그룹변경
│  │              │  └─ Title
│  │              ├─ InputField         전체
│  │              └─ BoxButton          이동
│  └─ Container 4                       ButtonGroup: 삭제 / 수정
└─ ## FOOTER (기업용푸터 X)              1440×352
```

`H`는 가로, `V`는 세로 Auto Layout이다. `[외부]` 같은 대괄호 설명은 문서상 구분용이며 실제 레이어 이름이 아니다.

#### 2. 그룹 간 간격과 배치

| 관계/영역 | 실측 | 토큰/상태 | 적용 의미 |
|---|---:|---|---|
| BODY 상하 패딩 | 48 | `spacing/7xl`, 바인딩 확인 | 본문 시작·끝 여백 |
| BODY 좌우 패딩 | 40 | `spacing/6xl`, 바인딩 확인 | 1440 중 콘텐츠 1360 |
| 제목 ↔ Infobox | 48 | BODY gap, `spacing/7xl` | 형제 Container 간격 |
| Infobox ↔ Container 3 | 48 | BODY gap, `spacing/7xl` | 안내와 목록의 구분 |
| Container 3 ↔ 하단 CTA | 48 | BODY gap, `spacing/7xl` | 목록·도구 전체 다음 CTA |
| Tab ↔ 상단 총 건수/도구 행 | 20 | `spacing/2xl`, 바인딩 확인 | Container 3 gap |
| 상단 총 건수/도구 행 ↔ 표 | 20 | 외부 `Amount / Contents` gap, `spacing/2xl` | 목록 요약과 실제 표 간격 |
| 상단 행 Amount ↔ 오른쪽 도구 | 20 | 원본에 직접 바인딩 없음 | 재구성 시 20 토큰 `spacing/2xl` 사용 |
| 상단 BoxButton 상호 간격 | 8 | `spacing/md`, 바인딩 확인 | 두 버튼을 실제 Auto Layout 그룹으로 묶음 |
| 상단 BoxButton Group ↔ InputField | 8 | 원본에 직접 바인딩 없음 | 재구성 시 `spacing/md` 사용 |
| Amount의 Left ↔ Right | 4 | `spacing/xs`, 바인딩 확인 | 문구와 수량 사이 |
| Amount의 숫자 ↔ 단위 | 2 | `spacing/2xs`, 바인딩 확인 | `23`과 `건`을 분리 |
| 표 ↔ 하단 도구 행 | 16 | `spacing/xl`, 바인딩 확인 | Table 외부 래퍼 gap |
| 하단 TextButton 상호 간격 | 16 | `spacing/xl`, 바인딩 확인 | 필터·검색·편집 간격 |
| 하단 왼쪽 그룹 ↔ 오른쪽 그룹 | 자동 분배 | `SPACE_BETWEEN`, itemSpacing 값 20 | 실제 양쪽 사이 빈 폭은 20 고정이 아님 |
| 하단 오른쪽 Text ↔ InputField ↔ BoxButton | 8 | `spacing/md`, 바인딩 확인 | 안내문·선택·실행의 결합 |
| CTA 삭제 ↔ 수정 | 12 | ButtonGroup의 `Slot-Button` 실측 | 그룹 바깥 gap 0과 혼동하지 않음 |

본문 자식의 BODY 상대 y는 제목 48, Infobox 132, 목록 270, CTA 1054이다. 목록 높이 736, CTA 높이 56이며 내용 변경 시 고정 복제하지 않고 Hug로 재계산한다.

참고: Infobox는 padding 상하 20/좌우 24, gap 12. 원본에서 제목·CTA를 감싼 Container의 gap 10은 자식이 하나라 시각적 간격에 영향을 주지 않는다. 이를 공통 간격 규칙으로 학습하지 않는다.

#### 3. Amount / Contents: 총 건수 + 오른쪽 버튼/필드

이 패턴의 핵심은 **왼쪽 Amount가 Fill로 남는 폭을 차지하고, 오른쪽 도구는 Hug로 오른쪽 끝에 붙는 것**이다. 상단 행 자체는 `SPACE_BETWEEN`이 아니라 `primaryAxisAlignItems=MIN`, `counterAxisAlignItems=MAX`이다.

- 상단 행: 가로 Auto Layout, 가로 Fill·세로 Hug, padding 0, gap 20, 세로 아래 정렬.
- 실측 1360×40: Amount 952×24 + gap 20 + 오른쪽 도구 388×40.
- Amount는 y=16에 배치되어 40 높이의 버튼·필드 하단과 맞는다. 임의 y 오프셋으로 재현하지 않고 아래 정렬을 사용한다.
- Amount 내부: 가로, gap 4, 세로 중앙 정렬. Left/Right는 모두 Hug.
- Right 내부: 가로, gap 2, 세로 중앙 정렬. 숫자와 단위를 별도 텍스트로 둔다.
- 오른쪽 `BoxButton Group / InputField`: 가로, gap 8, 가로·세로 Hug, 세로 중앙 정렬.
- `BoxButton Group`: 가로, gap 8, Hug. 버튼 variant는 `secondary`, size는 `small`, 높이 40.
- `계좌순서변경`: 폭 120 고정, 선행 `line-reorder01` 아이콘 16×16.
- `계좌그룹관리`: 폭 100 실측, Hug.
- 상단 InputField는 폭 152 고정, 높이 40/Hug. 표시 문구 `그룹 전체`, 오른쪽 `line-chevron-down` 20×20인 선택형 구성이다.
- 필드 내부 인스턴스 계층: `InputField > Item / Input > Item / FilledStyle > text + Item / Affix`. 기본 InputField 인스턴스만 가져오는 것으로 선택형 구성이 완성되는 것은 아니므로 해당 하위 구성도 유지한다.

#### 4. TextButton Group / Contents: 표 하단 양쪽 도구

- 전체 행: 가로 Auto Layout, 가로 Fill·세로 Hug, padding 0, **가로 SPACE_BETWEEN / 세로 MIN(위 정렬)**.
- 실측 1360×40. 왼쪽 161×20, 오른쪽 289×40. 왼쪽 버튼은 오른쪽 필드와 세로 중앙이 아니라 윗선이 맞는다.
- 원본 itemSpacing 속성은 20이지만 양끝 정렬로 실제 사이 빈 공간은 `1360 - 161 - 289 = 910`이다. 910을 고정 gap으로 저장하거나 만들지 않는다.
- 왼쪽 `TextButton Group`: H, gap 16, Hug/Hug, 세로 중앙 정렬.
- 순서: `필터`, `검색`, `편집`. 각각 TextButton `variant=primary, size=small`, 43×20 실측. 16×16 선행 아이콘이 표시되며 버튼 내부 아이콘·라벨 gap은 2이다. 필터 아이콘의 실제 이름은 `line-filter`; 검색·편집의 정확한 아이콘 key는 수집하지 않았다.
- 오른쪽 `Text / Contents`: H, gap 8, Hug/Hug, 세로 중앙 정렬.
- 구성: 안내 Text `다중선택 그룹변경` 103×20 + InputField `전체` 120×40 + BoxButton `이동` 50×40.
- 오른쪽 InputField 역시 선택형이며 오른쪽 chevron 20×20을 포함한다. 이동 버튼은 `secondary/small`이다.
- 표와 이 행을 같은 세로 래퍼에 넣고 gap 16으로 결합한다. 하단 CTA와는 구별되는 표 조작 도구 영역이다.

#### 5. 서체·색상

| 요소 | 폰트 | 크기/행높이 | 텍스트 토큰 또는 확인 스타일 |
|---|---|---|---|
| 총 건수 | KBFG Text Medium | 14/20 | `text/neutral/quaternary` |
| 숫자 23 | Pretendard SemiBold | 17/24 | `text/neutral/secondary` |
| 단위 건 | KBFG Text Bold | 14/20 | `text/neutral/secondary` |
| 소형 BoxButton·선택 필드 라벨 | KBFG Text Bold | 14/20 | 원본 텍스트 스타일 ID는 아래 참조 |
| 필터·검색·편집 | KBFG Text Medium | 14/20 | 원본 텍스트 스타일 ID는 아래 참조 |
| 다중선택 그룹변경 | KBFG Text Medium | 14/20 | `text/neutral/tertiary` |
| 페이지 제목 | KBFG Text Bold | 26 / 미수집 | 실제 Title / Page 인스턴스 유지 |
| 활성 / 비활성 탭 | KBFG Text Bold / Medium | 20 / 미수집 | 실제 Tab 인스턴스 유지 |
| 하단 삭제·수정 | KBFG Text Bold | 18/25 | 실제 ButtonGroup 인스턴스 유지 |

직접 확인한 본문/수량 텍스트의 자간은 0px이다. 숫자에 `font-size/title/lg-numeric`, `line-height/title/lg`, `font-family/numeric`, `font-weight/semibold`가 바인딩되어 있다. 일반 14px 문구는 `font-size/body/md`, `line-height/body/md`, `font-family/base`를 사용한다.

원본 스타일 참조(발행 최신본에서 다시 확인; ID만 믿고 하드코딩하지 않음):

- Medium 14/20: `S:f5f81baf6718bb904b4793a0ecf70ff694044489,15632:416`
- Bold 14/20: `S:fd29c6c3e60f91d214e519fc9a48bdb7bca2741a,15632:415`
- 숫자 SemiBold 17/24: `S:8b7acf18fb401cac008995792d7e76e36b2a9a5a,18494:103`

#### 6. 조건부 노출 시 재사용 규칙

**관찰 사실:** 현재 Container 3 아래는 숨김 노드가 없으며, 총 건수·상단 버튼·상단 필드·하단 텍스트 버튼·하단 일괄 변경 영역이 모두 표시되어 있다. 사용자 설명에 따라 이 요소들은 향후 화면에서 조건부로 표시될 수 있다. 실제 노출 조건, 권한, 선택 건수와의 연결은 아직 제공되지 않았다.

**향후 제작에 적용할 구성 원칙(원본에서 다른 상태까지 검증한 것은 아님):**

| 가변 영역 | 구성 처리 |
|---|---|
| 상단 개별 BoxButton | 필요한 버튼만 표시하고 나머지는 레이아웃에서 제외한다. 남은 버튼 사이 gap 8 유지 |
| 상단 버튼 전부 | 빈 BoxButton Group을 숨기거나 제거하여 빈 그룹의 gap을 남기지 않는다 |
| 상단 선택 필드 | 필드만 비노출 가능. 버튼 그룹이 남으면 오른쪽 Hug를 유지 |
| 상단 오른쪽 도구 전부 | 빈 오른쪽 래퍼도 제외. Amount가 전체 폭을 채우고 행 높이는 내용에 맞게 감소 |
| 총 건수만 비노출 | 오른쪽 도구의 오른쪽 정렬을 명시적으로 보장한다. Fill 역할까지 없어지면 기존 MIN 정렬만으로는 도구가 왼쪽으로 이동하므로 재배치 필요 |
| 하단 개별 TextButton | 필요한 버튼만 표시하고 나머지는 레이아웃에서 제외. gap 16 유지 |
| 하단 일괄 변경 | Text / Contents 전체를 하나의 의미 단위로 노출·비노출하는 것을 기본으로 하되, 기획안에서 세부 요소별 조건을 주면 그에 따름 |
| 하단 오른쪽만 비노출 | 왼쪽 TextButton Group은 왼쪽 정렬 유지. 행 높이는 남은 콘텐츠에 맞게 Hug |
| 하단 왼쪽만 비노출 | 오른쪽 영역의 오른쪽 정렬을 명시적으로 보장. SPACE_BETWEEN에 자식 하나만 남겼을 때 자동으로 우측 정렬될 것이라 가정하지 않음 |
| 하단 양쪽 모두 비노출 | 전체 하단 도구 행도 제외하여 표 아래 gap 16이 빈 행 때문에 남지 않도록 함 |

- 비노출을 opacity=0으로 처리해 빈 공간을 유지하지 않는다. 화면에서 제외되는 요소는 `visible=false` 또는 해당 생성 분기에서 생략하고, 빈 래퍼도 함께 처리한다.
- 부모는 Hug, 콘텐츠는 적절한 Fill/Hug로 구성하며 현재 실측 높이 40/656/736 등을 통째로 고정하지 않는다.
- `0건`, 조회 결과 없음, 선택 항목 없음일 때의 노출·비활성 정책은 미정이다. 권한이나 데이터 조건을 임의로 만들지 말고 원본 기획안을 따른다.
- 향후 실제 조건이 제공되면 이 절에 확정 정책을 추가한다.

#### 7. 신규 생성 시 명명 적용

- 원본 Container 순서는 `Container 5 → Container 2 → Container 3 → Container 4`이다. 원본을 정리할 때 부모·순서·역할을 임의로 바꾸지 않는다. 신규 화면은 최신 규칙에 맞게 위에서부터 Container 1…로 명명한다.
- 원본에는 `Amount / Contents`가 상하위에 중복된다. 이 중첩 명칭 자체를 재사용 기준으로 삼지 않는다. 총 건수+도구의 **상단 행**은 `Amount / Contents`, 이를 표까지 감싸는 래퍼는 `Container [N]` 등 실제 역할에 맞게 구성하여 동일 조합 명칭의 중첩을 피한다.
- `BoxButton Group`, `TextButton Group`은 이름만 Group으로 바꾸는 것이 아니라 실제 가로 Auto Layout이다. 자식 버튼은 `BoxButton 1`처럼 순번을 붙이지 않는다.
- `Text / Contents`의 일반 본문 래퍼는 신규 화면에서 최신 규칙의 `Text > Content`를 따른다. 원본 내부 텍스트 이름 `Title`은 복제 의무가 아니다.
- 실제 디자인 시스템 인스턴스의 원형 이름과 고유 내부 계층은 유지한다.
- 이 참조 화면의 BODY는 **세로 Auto Layout**이다. 기본 디자인 규칙의 가로 BODY와 차이가 있으므로, 같은 시각적 세로 목록 구성을 만들더라도 최신 BODY 규칙을 따르고 내부 Container에서 세로 흐름을 구성한다. 차이를 숨기거나 원본 속성을 무조건 전역 규칙으로 승격하지 않는다.

#### 8. 컴포넌트 재연결 참조

화면 노드 ID는 삭제 후 사용할 수 없다. 아래는 당시 실제 인스턴스가 참조한 main component key다. 컴포넌트/라이브러리까지 삭제되면 key도 복원을 보장하지 않으므로 최신 KBDS 라이브러리에서 이름·variant를 확인한다. 슬롯 및 아이콘 오버라이드는 별도로 적용해야 한다.

| 컴포넌트 | 원본 variant | component key |
|---|---|---|
| Title / Page | align=left | `366007b354df25708d9dce4a7788c2b44e30dba3` |
| Infobox / FullWidth | 단일 컴포넌트 | `5fb7ce75dbc07c0aeca6e8cd5bfb876c0d0f7892` |
| Tab | variant=1depth, extendable=true | `53915edb5ada4215a859be5fca8d36a7e113c881` |
| ButtonGroup | count=multi, size=large | `f6fbbaad278bc5dc3e0568efdc16711894a01e47` |
| BoxButton | variant=secondary, size=small | `b20b82eee273f930c668788109e73de668023c03` |
| TextButton | variant=primary, size=small | `95687195c8b0873f0e13393cf059964ecfde2604` |
| InputField | hover/focused/disabled/entered/error=false | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |

BoxButton/TextButton의 hover/disabled/pressed는 모두 false인 기본 상태였다. CTA는 중앙 320×56, 슬롯 gap 12, 각 버튼 154×56 실측이며 문구는 삭제/수정이다. CTA의 좌측 tertiary·우측 primary 사용은 기본 디자인 규칙에 따른다.


### P02. 테이블 안 비밀번호·OTP·보안 입력 + 확인 버튼

#### 출처와 적용 범위

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 화면 `Case_비밀번호발급/변경` / `88:24078`, 본문 `88:24083`, 지정 셀 `Table / Cell` / `88:24159`.
- **비밀번호, OTP 및 보안 관련 입력에서 개별 확인 버튼이 필요하면 이 패턴을 사용한다.** 확인은 해당 입력 바로 오른쪽에 둔다. 확인 버튼이 없는 입력까지 일괄 추가하지 않는다.
- 이 절은 UI 구성 기록이며 보안 정책·OTP 실패 횟수 등 업무 규칙을 새로 정하지 않는다. 문구와 검증 조건은 해당 원본 기획안에 따른다.

#### 셀 내부 구조 및 규격

```text
Table / Cell (실제 인스턴스)
└─ Slot-Content                      V / Hug W·H / gap 4
   └─ Input / Button                 H / Hug W·H / gap 8
      ├─ InputField                  400×40 / Fixed W·Hug H
      │  └─ Item / Input
      │     └─ Item / FilledStyle     variant=basic
      │        ├─ text / Label       비밀번호 입력
      │        └─ Item / Affix        variant=icon
      │           └─ line-device-mouse  20×20
      └─ BoxButton                   secondary / small / 확인
```

| 요소/관계 | 원본 실측·정렬 | 토큰/적용 |
|---|---|---|
| Table / Cell | 1020×65, 가로 Fill·세로 Hug, H, 세로 CENTER | 실제 Table / Cell 인스턴스 유지 |
| 셀 padding | 상하 12 / 좌우 16 | `spacing/lg` / `spacing/xl` 바인딩 확인 |
| Slot-Content | 458×40, V, 주축 CENTER·교차축 MIN, padding 0 | gap 4 = `spacing/xs` |
| Input / Button | 458×40, H, 주축 MIN·교차축 MIN, padding 0 | gap 8 = `spacing/md` |
| InputField | 400×40, 폭 고정·높이 Hug | 예시 폭이며 기획상 입력 폭이 다르면 규격에 맞게 조정 |
| 확인 BoxButton | 50×40 실측, Hug W·H, 중앙 정렬 | `variant=secondary, size=small` |
| 필드 / 버튼 높이 | 각 40 | 같은 행에서 높이를 맞춤 |
| 필드 placeholder·확인 라벨 | KBFG Text Bold 14 / line-height 20 | 숫자 입력값과 안내 라벨을 구별 |
| 보안 입력 affix | line-device-mouse, 20×20 | 실제 아이콘/하위 인스턴스 사용, 도형으로 재제작하지 않음 |

- 셀 왼쪽의 Table / Header는 폭 340, 세로 Fill로 입력 셀 높이 65에 맞춰진다. 테이블 전체 폭은 1360이다. 65는 테두리가 포함된 원본 행 실측이며 내용 변화 시 고정하지 않는다.
- `Input / Button`은 원본 사용자 정의 프레임 이름이다. 신규 생성 시 두 컴포넌트 대표 명칭을 반영하여 `InputField / BoxButton`으로 명명하고 실제 가로 Auto Layout으로 묶는다. 인스턴스 내부 고유 명칭은 유지한다.
- 현재 비밀번호에는 확인 버튼이 있고, 변경 후 비밀번호/재확인 필드는 비활성으로 보인다. 이 상태를 모든 보안 입력에 고정하지 않으며, 확인 전후 활성화 조건은 기획안에 따른다.
- 원본 InputField는 기본 상태 hover/focused/disabled/entered/error=false이며, 기본 입력 안에 basic FilledStyle과 보안 affix가 결합되어 있다. 상위 InputField key만 가져와 놓고 보안 affix 구성을 생략하지 않는다.

#### OTP 및 표 하단 안내 결합

```text
Title / Table                       V / gap 20
├─ Title / Headline
└─ Table / TextList Group            V / gap 16
   ├─ Table Grid
   │  ├─ Table / Header             일회용 비밀번호(OTP)
   │  └─ Table / Cell
   │     └─ Slot-Content
   │        └─ InputField / BoxButton  H / gap 8
   └─ TextList Group                V / gap 4
      ├─ TextList / Unordered
      └─ TextList / Unordered
```

- 원본 OTP 셀 `88:24209`에도 동일한 458×40 입력·확인 조합이 있다. placeholder는 `숫자 6자리 입력`, 확인 버튼은 우측에 배치된다.
- 제목 ↔ 표: 20 (`spacing/2xl`), 표 ↔ 하단 설명 묶음: 16 (`spacing/xl`), 설명 항목 상호: **4 (`spacing/xs`)**.
- 원본 설명 래퍼 이름 `textlists`는 신규 생성 시 `TextList Group`으로 정리한다.
- OTP 하단의 두 TextList는 `variant=bullet, size=14, depth=2`, 왼쪽 padding 24, 항목 높이 20 실측이다. 들여쓰기 depth는 기획 위계에 맞게 선택한다.
- 표 섹션 상호 간격은 BODY 기준 48 (`spacing/7xl`), Title / Headline은 KBFG Text Bold 20/28이다.
- `Table Grid`의 itemSpacing 속성 10을 셀 사이 가로·세로 간격으로 일반화하지 않는다. 실제 셀은 테이블 경계를 공유한다.

#### 재연결용 component key

| 컴포넌트 | 원본 variant | key |
|---|---|---|
| Table / Cell | variant=last, onlyNumber=false | `1b5a0ae0fefd157325271672a78224db2575f047` |
| Table / Header | variant=default, onlyNumber=false | `ba105a8f29acb712e5c5aa6a3cb2015de330f392` |
| InputField | 기본 상태 | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |
| Item / Input | variant=default, 기본 상태 | `1a21da059bc9d4f0221961b447fec3e41c87a5f9` |
| Item / FilledStyle | variant=basic, 기본 상태 | `2e141cbc64f8475eac9ee37813adcb05d2b4fe32` |
| Item / Affix | variant=icon | `90158ead1d86ecab993ccf6679ce8a99b885d955` |
| line-device-mouse | 아이콘 | `d21898e990a7cf0e303ee14aae6919465f54bf4a` |
| BoxButton | secondary/small | `b20b82eee273f930c668788109e73de668023c03` |
| TextList / Unordered | bullet/14/depth=2 | `5a5dbb8e2363c9870344034ad126740094189999` |
| Title / Headline | align=left | `bf50f457ca5583c356608499f2a479e58248073a` |

### P03. 서비스 약관 동의 화면의 기본 본문 구성

#### 출처와 적용 범위

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 화면 `Case_등록` / `88:24300`, 표시 제목 `전자금융거래제한계좌 등록`, 본문 `88:24305`.
- **서비스 약관/유의사항 확인과 동의가 필요한 화면의 기본 본문 구성으로 사용한다.** 문구와 단계 수는 기획안으로 교체한다.
- 헤더·푸터는 기록 범위에서 제외했다. 본문의 구조·컴포넌트·서체를 조회하고 본문 스크린샷으로 대조했다. Figma 원본은 수정하지 않았다.

#### 기본 구조: 신규 화면 명명 기준

```text
## BODY
├─ Container 1                         제목 / 단계 영역
│  ├─ Title / Page
│  └─ StepIndicator / Horizontal
├─ Container 2                         V / gap 16
│  ├─ Text Box                         약관·유의사항 안내
│  │  └─ Text / TextList Group          V / gap 16
│  │     ├─ Text Group                 V / gap 12
│  │     │  ├─ Text > Content           핵심 안내
│  │     │  └─ Text > Content           보조 안내
│  │     └─ TextList Group              V / gap 4 (사용자 확정)
│  │        └─ TextList / Unordered × N
│  └─ Item / Consent                   variant=1d
│     ├─ Prefix / Item / Prefix        check-large
│     └─ Label                        동의 문구
└─ Container 3                         CTA 중앙 배치
   └─ ButtonGroup
      └─ Slot-Button
         └─ BoxButton                 primary / large
```

이 구조는 역할과 최신 명명 규칙을 적용한 재사용 구조다. 원본 이름 `Text + Text List Box`, `Text + List Group`, `List Group`, `Frame 2147246237`은 신규 화면에서 각각 `Text Box`, `Text / TextList Group`, `TextList Group`, `Container 3`로 정리한다. 일반 본문이 두 개이므로 `Text Group`으로 구분하며 일반 Text를 TextList로 분류하지 않는다.

#### 간격 및 크기

| 영역/관계 | 원본 확인값 | 신규 생성 적용 |
|---|---|---|
| BODY | 1440×730, V, Hug H, padding 48 40 | 상하 `spacing/7xl`=48 / 좌우 `spacing/6xl`=40 |
| 본문 콘텐츠 폭 | 1360 | BODY 좌우 padding을 제외한 폭 |
| 제목 영역 ↔ 안내·동의 영역 | 48 | `spacing/7xl` |
| 안내·동의 영역 ↔ 하단 CTA | 48 | `spacing/7xl` |
| 제목 영역 | H, SPACE_BETWEEN/CENTER, 1360×36 | Title / Page + StepIndicator / Horizontal |
| Title / Page | Fill W·Hug H, 높이 36 | KBFG Text Bold 26/36 |
| StepIndicator / Horizontal | Hug W·Hug H, 높이 32 | 우측 배치, 현재 단계 1 서비스동의 / 총 4단계 예시 |
| 안내 박스 ↔ Item / Consent | 16 | `spacing/xl` 바인딩 확인 |
| 안내 박스 padding | 사방 32 | `spacing/5xl` 바인딩 확인 |
| 안내 박스 내부 Text / TextList Group | V, gap 16, Fill W·Hug H | `spacing/xl` |
| 핵심 안내 ↔ 보조 안내 | 12 | `spacing/lg` 값 적용 (원본 직접 바인딩 없음) |
| 일반 본문 묶음 ↔ 목록 묶음 | 16 | `spacing/xl` |
| 복수 TextList 항목 간격 | 원본 8 | **사용자 최신 지시로 4 / `spacing/xs` 적용** |
| Item / Consent | 1360×48, H, padding 상하 12/좌우 0 | 가로 Fill·세로 Hug |
| Consent의 Prefix ↔ Label | 8 | `spacing/md` |
| Consent 체크 Prefix | 24×24 | Item / Prefix `variant=check-large` |
| Consent Label | Fill W·Hug H, 24 높이 | KBFG Text Bold 16/24 |
| 하단 CTA | 가운데 154×56 실측, Hug W·Hug H | BoxButton `primary/large` 1개 |

- 제목 영역의 itemSpacing 속성은 48이지만 실제 원본은 Title Fill + StepIndicator Hug 및 SPACE_BETWEEN 구성이다. 실측 Title 폭 1136.8과 Step 폭 223.2가 전체 1360을 채우므로 두 요소 사이에 별도 48 고정 여백이 보이지 않는다. 원본 수치만으로 필수 gap 48을 추가하지 않는다.
- 원본 TextList는 9개이며 각 20 높이, 원본 목록 전체 높이 244(20×9+8×8)다. 최신 gap 4 적용 시 같은 한 줄 9개 목록의 높이는 212(20×9+4×8)로 줄어든다. 텍스트 줄바꿈·테두리를 고려하여 상위 높이는 Hug로 재계산하고 원본 382/446/730 높이를 고정하지 않는다.
- 목록 항목 인스턴스는 `variant=bullet, size=14, depth=1`, KBFG Text Light 14/20, 왼쪽 padding 12다. 인스턴스 내부 마커↔본문 gap 4와 **항목끼리의 세로 gap 4**를 별개 속성으로 관리한다.
- Item / Consent는 안내 박스 내부가 아닌 그 아래 형제 요소다. 체크 동의 영역과 최하단 진행 CTA를 분리한다.
- 원본 CTA 래퍼 gap 10은 자식 하나여서 실제 간격에 영향을 주지 않는다. 버튼 문구 `버튼명`은 자리표시자이므로 화면 기획에 맞는 문구로 교체한다.
- 원본 ButtonGroup의 variant 속성은 `count=multi, size=large`지만 슬롯에는 primary BoxButton 한 개만 있다. 슬롯의 실제 버튼 개수와 variant 이름을 혼동하여 버튼을 두 개로 늘리지 않는다. 신규 생성 시 라이브러리에서 단일 버튼을 지원하는 구성을 확인하되 실제 화면의 단일 CTA 패턴을 유지한다.

#### 안내 박스 스타일과 필수 규칙의 우선순위

- 원본 안내 박스는 Auto Layout FRAME이며 Card / Surface 인스턴스가 아니다. 역할은 설명·안내를 전달하는 **Text Box**다.
- 원본 radius는 12 (`radius/md`), outline은 1px / `border/neutral/secondary-muted`, `strokesIncludedInLayout=true`다. padding 속성 32 외에 테두리 1px가 레이아웃에 포함되어 자식 위치가 33이고 내부 폭은 1294로 관찰된다.
- 원본 fill은 `surface/neutral/tertiary-muted`에 바인딩되어 있으나 **paint.visible=false**라서 배경은 실제로 표시되지 않는다. 변수 연결만 보고 회색 배경을 켜지 않는다.
- 신규 Text Box는 기존 필수 Text Box 규칙을 따른다: padding 32, gap 16, radius 14 (`radius/lg`), 아웃라인형은 `surface/neutral/quaternary-muted` + `stroke/md` + `border/neutral/secondary-muted`. 원본 radius 12나 비노출 fill을 새로운 전역 기본값으로 승격하지 않는다.
- 원본 박스의 gap 20은 직접 자식이 하나라 시각적 자식 간격을 만들지 않는다. 실제 일반 본문↔목록 관계는 내부 래퍼의 gap 16이다.
- 원본 BODY는 세로다. 기존 기본 BODY 가로 규칙과의 차이는 P01과 동일하며 신규 생성은 최신 필수 BODY 규칙을 따르면서 내부 Container에서 세로 흐름을 구성한다.

#### 텍스트 위계와 재사용 시 상태

- 핵심 안내: KBFG Text Medium 16/24, `text/neutral/primary`, 원본 내용은 비대면 업무 제한 안내.
- 보조 안내: KBFG Text Medium 14/20, `text/neutral/secondary`, 원본 내용은 제한 예외 항목 소개.
- 목록: KBFG Text Light 14/20, 실제 TextList / Unordered 인스턴스 유지.
- 동의 문구: KBFG Text Bold 16/24, `text/neutral/primary`. 원본 문구는 `유의사항을 확인하고 계좌 등록에 동의하겠습니다.`
- 단계 숫자: Pretendard 16/24, 현재 단계 SemiBold / 후속 단계 Light. 단계명은 KBFG Text Bold 14/20.
- CTA 라벨: KBFG Text Bold 18/25. 원본 primary 버튼은 disabled=false다.
- 동의 여부에 따른 CTA 활성화, 전문 열람 필요 여부, 필수·선택 항목 구분은 이 정적 화면에서 확정할 수 없다. 새 업무 조건을 만들지 말고 기획안을 따른다. 이 원본에 없는 전체 동의/개별 약관 아코디언·팝업 등을 기본 필수 요소로 추가하지 않는다.

#### 재연결용 component key

| 컴포넌트 | 원본 variant | key |
|---|---|---|
| Title / Page | align=left | `366007b354df25708d9dce4a7788c2b44e30dba3` |
| StepIndicator / Horizontal | 단일 컴포넌트 | `d621c953803a7eaa545720572e195d3758d84e99` |
| TextList / Unordered | bullet/14/depth=1 | `5e484496e22e7e84c91c23bddfe11d1b4a13f35b` |
| Item / Consent | variant=1d | `ebac2930b3bb7662d3b37ef88d01213c7785aa81` |
| Item / Prefix | variant=check-large | `9f1afa887c4bc676a1c8707957306f752f0ee949` |
| ButtonGroup | count=multi, size=large（원본 슬롯 1개） | `f6fbbaad278bc5dc3e0568efdc16711894a01e47` |
| BoxButton | primary/large, 기본 상태 | `d206f834d8d80e5bd6ab306b8033f3c0e5214bc5` |

참조 화면이 삭제되면 화면 노드 ID는 재사용할 수 없다. component key는 당시 연결 기록이며 라이브러리 최신 이름·variant·토큰을 확인한 뒤 사용한다. Text Box와 사용자 정의 Auto Layout 래퍼는 실제 컴포넌트 인스턴스로 오인하지 않는다.


### P04. 집중형 입력 프로세스의 BODY 우측 세로 진행 단계 패널

#### 출처와 확정 적용 원칙

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 화면 `Case_가입_집중형` / `88:24429`, BODY `88:24434`, 지정 UI `Container 3` / `88:24576`.
- **해당 UI를 사용하는 특정 입력 프로세스에서는 `StepIndicator / Vertical` 진행 단계 패널을 BODY 내부의 오른쪽 열에 배치한다.** 헤더의 가로 단계 표시와 구별한다.
- 패널은 BODY의 자식으로 본문과 가로 Auto Layout에 참여한다. 원본은 `layoutPositioning=AUTO`이며 절대 좌표로 띄운 오버레이가 아니다. 스크롤 고정/sticky 여부는 확인되지 않았으므로 이 기록만으로 고정 동작을 추가하지 않는다.
- BODY·패널 구조·서체를 Plugin API로 확인하고 BODY 스크린샷과 대조했다. Figma 원본은 수정하지 않았다.

#### `Title / Contents`와 `Process`가 나란한 집중형

- 두 영역은 가로 Auto Layout `Container 1`의 형제로 위쪽 정렬한다. `Title / Contents`는 Fill W·Hug H, `Process`는 해당 화면의 패널 폭을 사용한다. 영역 사이 간격은 32px이다. 본문 섹션의 제목은 3.0.4 집중형에 따라 `Title / Container`에서 `Container` 위에 배치한다.

#### BODY 3열 구조와 우측 배치

```text
## BODY                              H / gap 32 / padding 48 40
├─ Container 1                       LNB / 폭 316
├─ Container 2                       본문 / 폭 664 / V / gap 48
└─ Container 3                       우측 단계 패널 / 폭 316 / Hug H
   └─ StepIndicator Group            V / gap 20
      ├─ StepIndicator / Vertical     완료: 사업자 정보 확인
      ├─ StepIndicator / Vertical     완료: 가입범위 선택
      ├─ StepIndicator / Vertical     진행 중: 고객정보 확인
      │  └─ StepIndicatorVertical
      │     ├─ Item / Vertical        depth=1, state=inProgress
      │     └─ verticalList
      │        ├─ lineContainer       세로 연결선
      │        └─ Slot-Step           V / gap 0
      │           ├─ Item / Vertical  depth=2, state=completed
      │           └─ Item / Vertical  depth=2, state=inProgress
      ├─ StepIndicator / Vertical     미시작: 뱅킹가입정보 입력
      └─ StepIndicator / Vertical     미시작: 가입완료
```

- 위 Container 2와 StepIndicator Group은 **신규 생성 명명 예시**다. 원본 본문 이름은 `Container 4`, 반복 단계 래퍼는 `stepIndicatorVertical inner`다. 신규 화면은 역할과 순서에 맞게 Container 1/2/3으로 명명하고, 반복 단계는 실제 세로 Auto Layout의 `StepIndicator Group`으로 묶는다. 기존 원본 정리 시 부모·순서·역할을 임의로 바꾸지 않는다.
- `StepIndicatorVertical`, `verticalList`, `Slot-Step` 등 실제 인스턴스 내부 고유 계층은 유지한다. 원본 외부 패널은 사용자 정의 FRAME이며 Card / Surface 인스턴스로 확인된 것이 아니다.

| 영역/관계 | 원본 실측·속성 | 토큰/적용 |
|---|---|---|
| BODY | 1440×828, H, Fixed W·Hug H | 모든 열 위쪽 정렬: primary MIN / counter MIN |
| BODY padding | 상하 48 / 좌우 40 | `spacing/7xl` / `spacing/6xl` |
| 열 사이 간격 | LNB↔본문 32, 본문↔우측 패널 32 | `spacing/5xl` 바인딩 확인 |
| LNB | 폭 316, BODY 상대 x=40 / y=48 | 원본 Hug W·H, 현 콘텐츠 폭 316 |
| 본문 | 폭 664, x=388 / y=48 | Fixed W·Hug H, 내부 V gap 48 (`spacing/7xl`) |
| 우측 패널 | 폭 316, x=1084 / y=48 | Fixed W·Hug H, 본문 시작과 윗선 정렬 |
| 패널 오른쪽 끝 | x=1400 | BODY 오른쪽 가장자리에서 40 안쪽 |
| 패널 내부 padding | 사방 20 | `spacing/2xl` |
| 패널 내부 콘텐츠 폭 | 276 = 316−20−20 | 원본 내부 래퍼 Fixed W·Hug H; 각 단계는 Fill W·Hug H |
| 최상위 단계 상호 간격 | 20 | 내부 세로 래퍼 gap, `spacing/2xl` |
| 일반 최상위 단계 | 276×32 | Item / Vertical depth=1의 행 높이 32 |
| 하위 단계를 펼친 현재 단계 | 276×154 | 32 + gap 4 + 하위 영역 118 |
| 현재 예시의 전체 내부 높이 | 362 | 32+32+154+32+32 + 20×4 |
| 현재 패널 전체 높이 | 402 | 내부 높이 362 + 상하 padding 40, 고정하지 않고 Hug |

전체 가로 관계는 `40 + 316 + 32 + 664 + 32 + 316 + 40 = 1440`이다. 현재 좌표를 하드코딩하는 대신 BODY의 가로 Auto Layout과 열 폭·토큰 간격으로 우측 정렬을 재현한다. 원본 패널 외부 프레임은 H/gap 20이나 직접 자식이 하나이므로 **여러 단계의 세로 간격을 결정하는 것은 내부 V 래퍼의 gap 20**이다.

#### 패널 표면과 그림자

- 외부 패널 radius: 20 / `radius/2xl`.
- Fill: `surface/neutral/quaternary-muted`, 실제 visible=true이며 원본에서는 흰색으로 표시된다.
- `strokes: []`: 실제 외곽 테두리는 없다. stroke/md 바인딩이나 strokeWeight=1 속성이 남아 있어도 테두리를 추가하지 않는다. `strokesIncludedInLayout=false`다.
- DROP_SHADOW: x=0, y=4, blur=6, spread=0. 색상은 `opacity/gray/950/gray950-a10`에 바인딩되어 있고 alpha 0.1이다.
- 원본 effect style ID: `S:c23a7e54401721798477ca6b26b4a6b471b2147f,14749:403`. 최신 라이브러리의 해당 스타일을 확인해 재사용하고 임의 그림자를 만들지 않는다.

#### 단계 상태와 하위 구조

- 각 최상위 항목은 실제 `StepIndicator / Vertical` 인스턴스다. 하나의 인스턴스에 전체 5단계를 억지로 넣지 않고 원본처럼 단계별 인스턴스를 반복한다.
- 최상위 내부 구조: `StepIndicator / Vertical > StepIndicatorVertical > Item / Vertical`, 필요 시 `verticalList`를 추가로 표시한다. 최상위 Item과 하위 목록 사이 gap은 **4 / spacing/xs**다.
- 원본 상태: 1 사업자 정보 확인=completed, 2 가입범위 선택=completed, 3 고객정보 확인=inProgress, 4 뱅킹가입정보 입력=notStarted, 5 가입완료=notStarted. 순서·문구·상태·단계 수는 해당 기획에 맞게 바꾼다.
- 완료 단계는 체크 표시와 단계명 우측 chevron, 진행 단계는 현재 번호와 단계명 강조, 미시작 단계는 번호와 약한 텍스트로 표시된다. 원본 인스턴스의 상태 variant로 표현하며 개별 색상만 바꿔 상태를 흉내 내지 않는다.
- 최상위 Item의 내부 `step`은 H/gap 8 (`spacing/md`)로 상태 표시와 문구를 결합한다. hStack padding은 completed 상하 6/좌 4/우 8, inProgress·notStarted 상하 6/좌우 4 실측이다. 내부 인스턴스 규격을 유지한다.
- 현재 단계의 `verticalList`: H, padding 좌 16 (`spacing/xl`) / 우 12 (`spacing/lg`), 폭 276, 세로 Hug.
- `lineContainer`: 폭 2, 높이 118, 내부 absolute 연결선이다. **컴포넌트 내부 연결선의 absolute와 BODY 패널의 일반 Auto Layout 배치를 혼동하지 않는다.** 원본 연결선 토큰은 `icon/neutral/tertiary-muted`다.
- `Slot-Step`: 폭 248, V/gap 0, Fill W·Hug H. 하위 Item / Vertical 2개가 59 높이씩 맞닿아 세로선을 이어간다. 하위 항목 사이에 최상위 gap 20을 적용하지 않는다.
- 하위 Item / Vertical: depth=2, H, gap 12 (`spacing/lg`), Fill W·Hug H. 연결선 영역 폭 2 + gap 12 + hStack 폭 234 = 248.
- 하위 hStack padding: 상하 8 / 좌 12 / 우 16. 내부 텍스트 묶음은 V/gap 6. 제목 20 + gap 6 + 보조 설명 17 + 상하 padding 16 = 원본 하위 행 높이 59다.
- 하위 단계 문구 `Step`과 `국민 000000-00-000000`은 예시다. 실제 업무 문구로 교체하며 줄바꿈·하위 단계 수 변경 시 패널 높이를 Hug로 재계산한다.
- 하위 목록이 필요하지 않은 단계는 목록을 노출하지 않는다. 원본의 1/2/4/5 단계에는 하위 목록이 표시되지 않는다. 실제 표시 조건은 기획안에 따르며 빈 래퍼·빈 간격을 남기지 않는다.

#### 서체

| 요소 | 원본 폰트 | 크기/행높이 |
|---|---|---|
| 최상위 완료·현재 단계명 | KBFG Text Bold | 16/24 |
| 최상위 미시작 단계명 | KBFG Text Medium | 16/24 |
| 현재 단계 번호 | Pretendard SemiBold | 16/24 |
| 미시작 단계 번호 | Pretendard Light | 16/24 |
| 하위 완료 제목 / 설명 | KBFG Text Medium / Light | 14/20, 12/17 |
| 하위 현재 제목 / 설명 | KBFG Text Bold / Medium | 14/20, 12/17 |

원본 하위 설명은 한글과 숫자를 포함한 하나의 KBFG Text 문자열이다. 신규 화면의 숫자 전용 표현은 기존 Pretendard 규칙을 따른다.

#### 재연결용 component key

| 컴포넌트 | variant | key |
|---|---|---|
| StepIndicator / Vertical | 단일 컴포넌트 | `6d64a53e165cf7f9d92e29637bba2a700ef84253` |
| Item / Vertical | completed / depth=1 / hover=false | `a987f53a4b28ffad5c754c7007263c2464f91c25` |
| Item / Vertical | inProgress / depth=1 / hover=false | `2232dc849bc42a252539f67b545d887f61a3b523` |
| Item / Vertical | notStarted / depth=1 / hover=false | `50fca46a7172d923a82d0dba23c767a5313e7501` |
| Item / Vertical | completed / depth=2 / hover=false | `a45c78a3d618cfadbef50a7a27e509f0af3f3169` |
| Item / Vertical | inProgress / depth=2 / hover=false | `372b1d67bb72ac32649528121eab56461e3819e3` |

화면 삭제 후에도 이 구조·variant·폭·토큰 기록을 기준으로 재구성한다. component key는 당시 연결 기록이며 최신 발행 라이브러리에서 확인한다. 인스턴스를 Detach하지 않는다.


### P05. 완료 화면의 BODY 구성과 간격

#### 확정 패턴 — Feedback, DataList Groups, ButtonGroup

- 완료 결과를 계좌번호·계좌명처럼 항목과 값으로 보여 줄 때는 `DataList Groups`를 사용한다. 이 완료 화면의 DataList 스타일은 일반 `Data Block`의 기본 규격과 구분한다. 기획에 결과 표가 명시된 경우에는 이 절의 표 패턴을 적용한다.

```text
## BODY
└─ Container 2                  V / Fill W·Hug H / gap48
   ├─ Feedback                  V / Fill W·Hug H / 상하 padding20 / 중앙
   │  └─ Feedback               large / Fill W·Hug H / gap20 / 중앙
   ├─ DataList Groups           V / Fill W·Hug H / padding32 / gap12 / radius12
   │  ├─ DataList               split / size16 / hasDivider=true
   │  │  ├─ Slot-contentWidth   H / Fill W·Hug H / gap12
   │  │  │  ├─ Item / Slot     label / Hug W / 왼쪽 정렬
   │  │  │  └─ Item / Slot     data / Fill W / 오른쪽 정렬
   │  │  └─ Divider Area        상단 padding12 / Divider / Horizontal secondary 1px
   │  └─ DataList               split / size16 / hasDivider=false / 마지막 행
   └─ ButtonGroup               V / Fill W·Hug H / 중앙
      └─ ButtonGroup            large / 실제 버튼 수는 기획에 따름
```

- 완료 피드백은 `Feedback` large를 쓰고, 아이콘과 완료 문구를 중앙 정렬한다. 아이콘과 문구 간격은 20px, 래퍼 상하 여백은 20px이다. 완료 문구는 KBFG Text Bold 20/28이다. 확인 버튼 하나인 경우 참조의 154×56 primary 버튼을 중앙에 둔다. Feedback↔DataList Groups와 DataList Groups↔ButtonGroup 간격은 각각 48px이다.
- `DataList Groups`는 사방 padding32(`spacing/5xl`), 행 사이 gap12(`spacing/lg`), 라운드12(`radius/md`), 안쪽 테두리1(`stroke/md`, `border/neutral/secondary-muted`)로 구성한다. 테두리는 레이아웃에 포함하고 배경은 `fills=[]`로 둔다. 완료 본문 폭에 맞춰 Fill, 높이는 Hug를 적용한다.
- 각 행은 라이브러리 `DataList` 인스턴스의 `layout=split`, `size=16`, `accordion=false`를 쓴다. `Slot-contentWidth`에 왼쪽 `Item / Slot`(`label`)을 Hug, 오른쪽 `Item / Slot`(`data`)을 Fill로 두고 값은 오른쪽에 정렬한다. 슬롯의 가로 간격은 12px이다. 항목명·값·행 수는 기획에 따른다.
- 마지막 행을 제외한 행은 `hasDivider#1664:4=true`, 마지막 행과 한 행뿐인 경우는 false다. 구분선은 행 자체의 `Divider / Horizontal` secondary 1px을 사용한다. 행 내용 → 12px → 구분선 → 12px → 다음 행 내용 순서로 배치한다.
- 왼쪽 항목명은 KBFG Text Light 16/24, 오른쪽 일반 값은 KBFG Text Medium 16/24, 계좌번호 같은 숫자 값은 Pretendard Regular 17/24를 적용한다. 행 높이는 값의 줄 수에 맞게 Hug로 계산한다.
- 확정 계좌관리 화면의 관찰값은 화면1920, BODY1280, 메인892, DataList 안쪽826이다. 기존 확정본을 재사용할 때는 해당 화면의 BODY 폭을 유지한다. 다른 신규 화면의 BODY 폭은 3.0절을 따르고 DataList를 892px로 고정하지 않는다.

| 재사용 자산 | 컴포넌트 키 |
|---|---|
| Feedback / large | `d421043c19670294d67d1a724db0c2d35a5feb14` |
| DataList / split·16·accordion=false·expanded=false | `4e69d2a94012a8bfe4997712c99664fe2d2ca4d3` |
| Item / Slot / label·16 | `e84dbc76d9972245c006d6100b3e97c5863ead82` |
| Item / Slot / data·16 | `b460250c734f0b1fe10b7f82999d981dd438ec9f` |
| Divider / Horizontal / secondary·1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |

#### 집중형 정보 확인의 Data Block

- 집중형에서 출금 예정 정보처럼 확정된 항목과 값을 확인할 때는 `Title / Contents` 안에 `Title / DataList Groups`를 배치한다. 형제인 본문 섹션과는 48px (`spacing/7xl`) 간격을 둔다.

```text
Title / DataList Groups         V / Fill W·Hug H / padding0 / gap20 (spacing/2xl)
├─ Title / Headline             실제 인스턴스 / Fill W·Hug H / 왼쪽 정렬
└─ Data Block                   V / Fill W·Hug H / padding32 / radius12 / 안쪽 테두리1
   └─ DataList Group            V / Fill W·Hug H / padding0 / gap16 (spacing/xl)
      ├─ DataList               split / size14 / hasDivider=true
      │  └─ Slot-contentWidth   H / Fill W·Hug H / gap12 (spacing/lg)
      │     ├─ Item / Slot      label / size14 / Hug W / 왼쪽 정렬
      │     └─ Item / Slot      data / size14 / Fill W / 오른쪽 정렬
      └─ DataList               split / size14 / hasDivider=false / 마지막 행
```

- `Title / Headline`은 KBFG Text Bold 20/28이다. 제목은 박스 위에 두고 20px 간격을 바깥 래퍼의 Auto Layout에 설정한다.
- `Data Block`은 사방 padding32 (`spacing/5xl`), radius12 (`radius/md`), 안쪽 테두리1 (`stroke/md`, `border/neutral/secondary-muted`)을 적용하고 테두리를 레이아웃에 포함한다. 배경 채움과 그림자는 비워 둔다. 박스 폭은 본문을 채우고 높이는 내용을 따라 Hug로 계산한다.
- KBDS `DataList`는 `layout=split`, `size=14`, `accordion=false`, `expanded=false`를 사용한다. 항목명은 KBFG Text Light 14/20, 일반 값과 단위가 붙은 금액은 KBFG Text Medium 14/20, 계좌번호 같은 숫자 위주 값은 Pretendard Regular 15/20을 적용한다. 항목명과 값, 행 순서는 기획에 맞춘다.
- 마지막 행을 제외한 행에 기본 구분선 `Divider / Horizontal` secondary 1px을 표시한다. 행 내부의 내용과 구분선 사이는 12px, 구분선과 다음 행 사이는 그룹의 16px 간격을 사용한다. 한 행인 경우에도 구분선을 숨긴다.
- 검수 시 외부 제목과 박스 사이 20px, 내부 행 간격 16px, 항목명과 값 슬롯 간격 12px, 값 우측 정렬, 마지막 구분선 숨김을 확인한다.

| 재사용 자산 | 컴포넌트 키 |
|---|---|
| Title / Headline / align=left | `bf50f457ca5583c356608499f2a479e58248073a` |
| DataList / split·14·accordion=false·expanded=false | `a3ddafd7fca06ab9933697275978c96dc71a8d72` |
| Item / Slot / label·14 | `ad37787aee0ed1991f08e3956a33a9e485bfa838` |
| Item / Slot / data·14 | `aaafef15f29f8c1e78e78d475d21d9f40538d34c` |

#### 기획에 결과 표가 있는 완료 화면

아래는 완료 결과를 표로 표시하도록 기획한 화면의 참고 규격이다.

##### 기존 표 예시

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 원본 지정 노드는 해당 완료 화면의 HEADER였다. 부모 `Case_완료` / `88:24679`에서 실제 BODY `88:24684`를 찾아 **BODY 안 구성과 간격만** 기록했다. 헤더·푸터와 완료 이후 업무 동작은 기록 범위에서 제외한다.
- Figma 원본은 수정하지 않았다.

##### 표 구성

```text
## BODY                           V / gap 48 / padding 48 40
├─ Container 1                    V / 가로 Fill·세로 Hug / padding 20 0
│  └─ Feedback                    large / 내부 V gap 20 / 중앙 정렬
│     ├─ Item / Feedback
│     │  └─ status-circleCheck     64×64
│     └─ Title+error_text
│        └─ title                 완료 메시지
├─ Container 2                    V / gap 20 / 가로 Fill·세로 Hug
│  ├─ Title / Headline
│  └─ Table                       GRID / 요약 결과 2행
├─ Container 3                    V / gap 20 / 가로 Fill·세로 Hug
│  ├─ Title / Section
│  └─ Table                       GRID / 상세 결과 3행
└─ Container 4                    V / 가로 Fill·세로 Hug / 중앙 정렬
   └─ ButtonGroup                 count=multi, size=large
      └─ Slot-Button              H / gap 12
         ├─ BoxButton
         └─ BoxButton
```

원본 두 표의 프레임 이름은 `Table Grid`다. 위 구조에서는 사용자 확정 테이블 제작 규칙에 따라 신규 프레임 이름을 `Table`로 표기했다. 인스턴스 내부 `Title+error_text` 등 고유 계층은 유지한다.

| 요소/관계 | 실측 | 토큰·배치 |
|---|---:|---|
| BODY | 폭 1440 / 높이 771 | 폭 Fixed·높이 Hug, 원본 V, primary MIN / counter MIN |
| BODY padding | 상하 48 / 좌우 40 | `spacing/7xl` / `spacing/6xl` |
| 콘텐츠 폭 | 1360 | BODY 내부 전체 폭 |
| 각 Container 사이 | 48 | `spacing/7xl` |
| Container 1 padding | 상하 20 / 좌우 0 | `spacing/2xl`, Feedback 중앙 정렬 |
| Feedback | 1360×112 | Fill W·Hug H |
| Feedback 아이콘 ↔ 메시지 | 20 | `spacing/2xl` |
| Feedback 아이콘 | 64×64 | 실제 status-circleCheck 인스턴스 |
| 완료 메시지 | 높이 28 | 원본 문구 `자동이체 등록이 완료되었어요` |
| 제목 ↔ 각 표 | 20 | `spacing/2xl` |
| 첫 제목 / 첫 표 | 28 / 91 높이 | Container 2 전체 139 |
| 둘째 제목 / 둘째 표 | 28 / 136 높이 | Container 3 전체 184 |
| 결과 표의 제목 열 | 폭 240 고정 | Table / Header |
| 결과 표의 값 열 | 남은 폭 1120 Fill | Table / Cell |
| CTA | 320×56 / 중앙 | 각 버튼 154×56, 슬롯 gap 12 |

- BODY 상대 y는 Container 1=48, Container 2=248, Container 3=435, Container 4=667이다. 각 높이는 152/139/184/56이며 상하 padding과 Container gap이 반영된 결과다. 재사용 시 이 좌표·전체 높이를 고정하지 않고 Auto Layout과 Hug로 계산한다.
- Container 1은 `20 + Feedback 112 + 20 = 152`, Feedback은 `아이콘 64 + gap 20 + 메시지 28 = 112`다.
- Feedback 내부 `Title+error_text`의 gap 8, Container 1/4의 gap 10은 원본 속성이다. 현재 직접 자식이 하나라 추가 시각 간격을 만들지 않으므로 새 공통 간격으로 적용하지 않는다.
- 결과 표는 두 열 Grid다. 첫 표 2행, 둘째 표 3행, 실제 row/column gap 모두 0. 행 콘텐츠 높이는 45, 표 상단선 1이 포함되어 전체가 91/136으로 관찰된다. 셀 padding은 상하 12 (`spacing/lg`)·좌우 16 (`spacing/xl`)다.
- 원본 결과 표 트랙은 `[HUG, FLEX]`이며 Header의 고정 폭 240이 첫 열을 결정하고 값 셀이 남는 폭을 채운다. 표 설정은 P06 방식으로 적용한다.
- 본문 예시 제목 `타이틀입니다`, 버튼 `버튼명`은 기획 문구로 교체한다. 화면에서 확인한 두 결과 영역과 두 버튼을 모든 완료 업무의 필수 개수로 고정하지 않는다.
- Feedback 원본 variant 표기는 `varient=large`이며 component key는 `d421043c19670294d67d1a724db0c2d35a5feb14`다. 기존 4.7의 Container 1 상하 padding 20 규칙과 동일하다.
- BODY 세로 흐름은 이 원본의 관찰값이다. 신규 화면의 최상위 BODY는 기존 필수 레이아웃 규칙을 따르며 필요하면 내부 세로 Container에 이 순서를 구성한다.

### P06. Table Auto Layout의 Grid 및 고정 폭·Fill 열 구성

#### 확정 제작 원칙

- **표는 `Table`이라는 Auto Layout 프레임을 만든 뒤 레이아웃을 Grid로 설정하고, 열 역할에 따라 고정 폭과 Fill을 조합한다.** 가로·세로 프레임을 반복하거나 셀의 x/y만 지정해 표 모양을 흉내 내지 않는다.
- 실제 노드 `88:23672`는 이름 `Table`, type `FRAME`, `layoutMode=GRID`다. 가이드용 Layout Grid 오버레이 또는 별도의 네이티브 TABLE 노드를 뜻하지 않는다.
- 표 바깥에 설명/도구를 결합하는 세로 래퍼와 **실제 Grid Table**을 구별한다. 표 하단 도구/안내는 Grid 셀로 끼워 넣지 않고 바깥 Auto Layout에서 간격을 적용한다.

#### 참조 표의 실제 설정

| 항목 | 값 |
|---|---|
| Table 프레임 크기 | 1360×540 실측 |
| Table 가로/세로 sizing | Fill / Hug |
| 내부 padding | 0 |
| Grid 열 / 행 | 8열 / 11행 (Header 1행 + 데이터 10행) |
| 실제 Grid column gap / row gap | 0 / 0 |
| 원본 열 트랙 | HUG, HUG, FLEX, FLEX, FLEX, FLEX, FLEX, FLEX |
| 원본 행 트랙 | 모두 HUG |
| gridItemsPositioning | ROW_AUTO_FLOW |
| gridAutoTracks | NONE |
| 자식 | Table / Header 8개 + Table / Cell 80개 = 88개 |
| 행·열 span | 모두 1 |
| 셀 높이 | 모든 행 49 실측 |
| 표 상단선 | 1, 표 하단 외부선 속성 0 |

| 열 | 역할 | 폭 정책 | 원본 셀 속성 |
|---|---|---|---|
| 1 | 체크박스 | 80 고정 영역 | Header FIXED 80, 데이터 Cell은 FILL |
| 2 | 기관명 | 120 고정 영역 | Header 및 데이터 Cell 모두 FIXED 120 |
| 3 | 그룹명 | Fill | Header/Cell FILL |
| 4 | 금융기관명 | Fill | Header/Cell FILL |
| 5 | 계좌번호 | Fill | Header/Cell FILL |
| 6 | 출금등록/해제 | Fill | Header/Cell FILL |
| 7 | 휴대폰 번호 | Fill | Header/Cell FILL |
| 8 | 작성한 내용 노출 | Fill | Header/Cell FILL |

- 남는 폭은 `1360 − 80 − 120 = 1160`이고 동일 가중치 FLEX 6개 열이 약 `193.333`씩 나눈다. **이 실측 소수 폭을 개별 셀의 고정 폭으로 하드코딩하지 않는다.** Table 폭이 달라지면 Fill 열이 함께 변한다.
- 원본 첫 두 트랙의 type은 FIXED가 아니라 **HUG**다. 고정 폭 Header/Cell이 열의 기준 폭 80/120을 결정하고 해당 열의 Fill 자식은 그 기준을 채운다. 트랙의 `HUG/FLEX`와 셀의 `FIXED/FILL`은 서로 다른 속성이므로 구별한다.
- 고정 폭은 해당 업무의 열 역할에 따라 정한다. 80/120은 이 참조 목록의 기준이며 다른 표의 모든 열에 복사하지 않는다. 완료 상세 표 P05의 240 + Fill 구성도 같은 원리다.
- 해당 열 안 Header와 모든 Cell의 실제 폭이 동일하도록 구성한다. 한 행만 별도 프레임으로 만들어 열 정렬이 달라지지 않게 한다.
- 높이는 행 콘텐츠에 맞게 Hug로 결정하고 같은 행의 나머지 Header/Cell은 세로 Fill로 맞춘다. 원본은 첫 체크박스 Header만 세로 HUG, 나머지 Header/Cell은 세로 FILL이다.
- 현재 전체 높이 540은 `49×11 + 상단선 1`이다. 데이터 행 개수·줄바꿈·입력 UI에 따라 높이를 다시 계산하며 540 또는 행 높이 49를 전역 고정값으로 쓰지 않는다.
- 위에서부터 행 순서대로 셀을 넣고 동일한 열 순서를 유지한다. 원본 ROW_AUTO_FLOW는 자식 순서로 행·열을 결정한다. 병합이 필요한 표는 기획에 따라 span을 설정하되 이 참조에는 병합이 없다.
- `itemSpacing`에 남은 값을 Grid row/column gap으로 해석하지 않는다. Grid에서는 `gridRowGap`과 `gridColumnGap`을 확인한다.
- Table / Header와 Table / Cell은 실제 KBDS 인스턴스를 유지하고 Detach하지 않는다. 테두리·Fill·padding·숫자 전용 variant 등은 라이브러리 규격을 따른다. 숫자 전용 데이터는 기존 Pretendard 규칙을 따른다.

#### 검수 기준

- 실제 Table 프레임이 Grid인지, 고정 열 폭과 Fill 분배가 맞는지, 모든 행의 세로 열 경계가 일치하는지 확인한다.
- row/column gap 0으로 셀 경계가 맞닿고, 내용 증가 시 같은 행 높이가 맞는지 확인한다.
- Table 전체는 부모의 콘텐츠 폭을 채우고 세로는 Hug인지 확인한다. 상단선 두께가 포함된 높이를 콘텐츠 높이와 혼동하지 않는다.


### P07. 팝업 기본 너비 1200 및 소형 안내 팝업 400

#### 적용 원칙과 출처

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 일반 팝업 예시:
  - 바깥 예시 화면 `Case_계좌그룹 관리_nodata` / `88:25060`는 1440×850.
  - 실제 Popup 인스턴스 `88:25119`는 **1200×557**, 표시 제목은 `계좌순서 변경`이다. 바깥 화면 프레임 폭을 팝업 폭으로 오인하지 않는다.
- 소형 안내 예시:
  - 실제 Popup 인스턴스 `88:25139`는 **400×320**, 표시 제목은 `자동 로그아웃 예정`이다.
- **일반적인 팝업은 너비 1200을 기본으로 사용한다. 짧은 안내·시간 알림 등은 이 예시처럼 400 소형 구성을 사용할 수 있다.** 모든 팝업을 무조건 1200으로 늘리거나, 모든 안내를 무조건 400으로 축소하지 않고 화면 목적과 기획에 맞게 선택한다.
- 두 예시는 같은 실제 `Popup` 컴포넌트 인스턴스이며 참조 variant는 `type=layer, vatiant=default`다. 현재 연결된 main component의 자체 폭은 400으로 조회되었고 첫 인스턴스가 1200으로 확장되어 있다. **사용자가 정한 일반 제작 기본값 1200**과 **현재 main component의 원본 폭 400**을 구별한다.
- 컴포넌트·본문 구조·간격·서체를 확인하고 각 팝업 스크린샷과 대조했다. 원본은 수정하지 않았다.

- **파일 업로드 팝업은 폭640의 업무별 예외**이며, Body 아래 padding32와 전·후 파일 행 구성은 P20을 따른다.

#### 공통 구조와 규격

```text
Popup (실제 인스턴스 / V / gap 0 / 하단 padding 24)
├─ Item / Header                   논리 영역 Header
│  ├─ Title                        Fill W
│  │  └─ 팝업 타이틀
│  └─ Container
│     └─ IconButton                닫기 / 24×24
├─ Slot                            논리 영역 Body / 본문 슬롯
│  └─ Container 또는 Container 1…N
└─ Item / Footer                   논리 영역 Footer
   └─ ButtonGroup                  count=multi, size=medium
      └─ Slot-Button               H / gap 8
         ├─ BoxButton              tertiary / medium
         └─ BoxButton              primary / medium
```

- Header/Body/Footer는 Popup 내부의 대소문자 구분 영역 명명 기준이다. 실제 컴포넌트 내부 고유 이름 `Item / Header`, `Slot`, `Item / Footer`와 슬롯 구조는 유지하고, 정리를 위해 Detach하거나 임의로 바꾸지 않는다.
- Popup은 Fixed W, V, primary MIN / counter CENTER, 바깥 gap 0, padding 상/좌/우 0·하 24이다.
- Popup radius: **24 / `radius/3xl`**, Fill: `background/neutral/elevated`. 그림자 색상은 `opacity/gray/950/gray950-a10` 바인딩을 사용한다. 실제 컴포넌트 표면·효과를 재사용한다.

| 영역/관계 | 공통 규격 | 토큰/주의 |
|---|---|---|
| Header | 높이 64, H, Fill W·Hug H | primary MAX / counter CENTER |
| Header padding | 상하 16 / 좌우 24 | `spacing/xl` / `spacing/3xl` |
| Header 제목 ↔ 닫기 래퍼 | gap 16 | `spacing/xl` |
| 제목 래퍼 | Fill W·Hug H, 높이 32, 상하 padding 4 | `spacing/xs` |
| 팝업 제목 | KBFG Text Bold 16/24 | `text/neutral/primary` |
| 닫기 IconButton | 24×24 | primary, size=24 / 내부 line-xMark |
| Body Slot padding | 위 12 / 좌우 24 / 아래 24 | `spacing/lg` / `spacing/3xl` |
| Footer | 높이 48, H, 가로 Fill·높이 Hug, 중앙 정렬 | 좌우 padding 24 / 상하 0 |
| Footer ButtonGroup | 280×48 실측, Hug W·H | `count=multi, size=medium` |
| Footer 버튼 | 각 136×48 실측 | 좌 tertiary / 우 primary, 모두 medium |
| Footer 버튼 사이 | 8 | **`spacing/md`**, 일반 화면 large CTA의 gap 12와 구별 |
| Popup 최하단 여백 | 24 | Footer 내부 padding이 아닌 Popup 자신의 bottom padding |

- 팝업 본문에 일반 페이지 BODY의 1440 폭·48/40 padding·Container gap 48을 그대로 적용하지 않는다. Popup의 Body 슬롯 규격을 따른다.
- 슬롯 내부 Container 개수는 해당 슬롯만 기준으로 명명한다. 원본 소형 예시는 단일 래퍼가 `Container 1`이지만 신규 생성 시 단일 Container 명명 규칙을 따른다.
- 원본 스크린샷은 그림자까지 포함해 1232/432 폭으로 반환될 수 있다. 실제 Popup 노드 폭은 1200/400이며 이미지 바깥 그림자 폭을 화면 width로 사용하지 않는다.

#### A. 너비 1200: 목록 관리·빈 결과 팝업

```text
Popup                             1200 / Fixed W·Hug H
├─ Item / Header                   계좌순서 변경
├─ Slot                            V / gap 32 / Fill W·Hug H
│  ├─ Container 1
│  │  └─ Infobox / FullWidth
│  └─ Container 2                  V / gap 20
│     ├─ InputField / BoxButton Group  H / 양끝·아래 정렬
│     │  ├─ InputField             거래처
│     │  └─ BoxButton Group        H / gap 8
│     │     ├─ BoxButton           맨위로
│     │     ├─ BoxButton           위로
│     │     ├─ BoxButton           아래로
│     │     └─ BoxButton           맨아래로
│     └─ Table / Contents          V / gap 0
│        ├─ Table                  GRID / Header
│        ├─ Feedback               바깥 래퍼 / padding 32 0
│        │  └─ Feedback            small / 등록된 계좌가 없습니다
│        └─ Divider / Horizontal   secondary / 1px
└─ Item / Footer
```

- 위 `InputField / BoxButton Group`, `BoxButton Group`, `Table / Contents`, Grid `Table`은 신규 생성의 역할별 명명 예시다. 원본은 각각 `Select / Button`, `Frame 2147246240`, 외부 `Table`, 내부 `Table Grid`다. 미정리 이름을 그대로 복제하지 않는다.
- 실제 본문 폭은 `1200−24−24=1152`다. Slot은 높이 421, padding 12/24/24/24, 자식 Container 사이 gap **32 (`spacing/5xl`)**.
- Container 1 높이 90, Container 2 높이 263. Slot 높이는 `12+90+32+263+24=421`이다.
- Infobox는 실제 인스턴스다. 원본 padding 상하 20/좌우 24, 내부 gap 12, radius 12. 복수 TextList가 들어가는 반복 묶음의 항목 간격은 사용자 최신 공통 규칙 **TextList Group gap 4**를 따른다. Infobox 원형의 다른 내부 간격과 혼동하지 않는다.
- 도구 행 ↔ 표 영역은 **20 / spacing/2xl**. 도구 행 자체는 H, primary SPACE_BETWEEN / counter MAX, 폭 Fill·높이 Hug 40이다. itemSpacing 속성 20을 양쪽 그룹 사이의 실제 고정 여백으로 해석하지 않는다.
- 좌측 InputField는 152×40, 선택형 표시 문구 `거래처`. 우측 버튼 그룹은 337×40, Hug W·H, 내부 gap 8. 버튼은 모두 secondary/small이며 현재 폭은 78/66/78/91이다.
- 표 Header는 6열: 선택 80, 순위 80, 나머지 금융기관명·계좌번호·계좌명·휴대폰 번호는 각 248 Fill 실측. 일반 Grid 제작 규칙 P06을 적용한다.
- Header 부분 전체 높이 50 = 행 49 + 상단선 1. 데이터가 없는 경우 그 아래 small Feedback 영역을 배치한다.
- Feedback 바깥 래퍼는 상하 padding **32 / spacing/5xl**, 내부 Feedback은 높이 88·gap **16 / spacing/xl**. Feedback 영역 높이는 `32+88+32=152`다.
- 이어지는 Divider는 secondary/thickness=1px, 높이 1. 외부 표 영역 높이는 `50+152+1=203`이다.
- 전체 원본 높이는 `Header 64 + Body 421 + Footer 48 + Popup 하단 24 = 557`이다. 본문 내용·줄바꿈·데이터 유무에 따라 높이를 Hug로 계산하고 557을 전역 고정하지 않는다.
- Footer의 `버튼명`은 예시이므로 기획 문구로 교체한다. 빈 결과와 데이터 존재 시 본문 분기는 원본 기획에 따르고, 위 빈 결과를 모든 팝업의 기본 내용으로 추가하지 않는다.

#### B. 너비 400: 자동 로그아웃 안내

```text
Popup                             400×320 / Fixed W·H
├─ Item / Header                   자동 로그아웃 예정
├─ Slot                            Fill W·H / 양축 CENTER / gap 0
│  └─ Container                    중앙 안내 묶음 / Hug W·H
│     └─ Text / Contents           V / gap 12 / 중앙 정렬
│        ├─ Text                   자동 로그아웃 남은시간
│        ├─ Count                  0:23
│        └─ Text                   자동 로그아웃·로그인 연장 안내
└─ Item / Footer
   └─ ButtonGroup                  medium / gap 8
      ├─ BoxButton                 tertiary / 지금 로그아웃
      └─ BoxButton                 primary / 로그인 연장
```

- 본문 원본 `inner` 래퍼는 역할에 맞게 명명한다. 실제 Count와 컴포넌트 고유 내부 계층은 유지한다.
- 원본 Popup은 **400×320 Fixed W·H**, Body Slot은 **400×184 Fill W·H**이며 primary/counter 모두 CENTER다. 1200 목록형의 Body Hug와 구별한다.
- Slot padding은 공통값 12/24/24/24이므로 가용 내부 폭은 352, 높이는 148이다. 실제 안내 묶음은 337×120 Hug이고 가운데 배치되어 Slot 상대 x=31.5/y=26으로 관찰된다. 이 위치를 절대좌표로 복제하지 않고 Slot의 CENTER와 Fill/Hug로 재현한다.
- 내부 안내 묶음은 V/gap **12 (`spacing/lg`)**. 제목 28 + gap 12 + Count 28 + gap 12 + 안내 40 = 높이 120.
- 안내 제목: KBFG Text Bold **20/28**, `text/neutral/secondary`.
- Count: Pretendard SemiBold **20/28**, `text/accent/blue`, 예시값 `0:23`. 시간을 일반 한글 폰트로 합치지 않는다.
- 설명: KBFG Text Light **14/20**, `text/neutral/tertiary`, 가운데 정렬이며 원본은 두 줄이다. 가용 폭·문구 변경으로 줄 수가 달라지면 잘림 없이 배치하고 임의로 설명을 축약하지 않는다.
- 전체 높이는 `64+184+48+24=320`이다. 320은 이 예시의 고정 높이이며 모든 400 안내 팝업의 필수 높이로 일반화하지 않는다.
- 카운트다운 시작 시간, 자동 로그아웃 시점, 로그인 연장의 동작은 이 정적 참조로 결정하지 않고 기획안을 따른다.

#### 재연결용 component key

| 컴포넌트 | 원본 variant | key |
|---|---|---|
| Popup | type=layer, vatiant=default | `58f575d37a8d4d83a30238c8f75b152d4e42db93` |
| Item / Header | variant=default | `2cbf7cb8b3527095493ddec2903fcfe47ac00798` |
| Item / Footer | variant=buttonGroup | `e20c54e3621cf093f53c6a565a37c5811b583839` |
| IconButton | primary/24, 기본 상태 | `d0596490379106ea5d1492de1100c24be4be398a` |
| ButtonGroup | multi/medium | `8923faa9126db7ef087595a2d123151588618ff6` |
| BoxButton | tertiary/medium | `a03fad70eb160b79085f5496a27bc25f9685054b` |
| BoxButton | primary/medium | `c4ab4c1ce45fb8f3c1975cf3a624c6f05b561767` |
| Feedback | varient=small | `5043fce90aa14ec77b4a1ca9816dc0b3f746d0ea` |
| Divider / Horizontal | secondary/thickness=1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |

원본 속성의 `vatiant`/`varient` 표기는 실제 관찰값이다. 최신 라이브러리 속성명을 확인해서 사용한다. 슬롯에 실제 인스턴스를 조합하며 Popup을 Detach해서 임의 프레임으로 재현하지 않는다.


### P08. Title / Section + Table의 데이터 없음·있음 상태와 간격

#### 출처 및 제목 스펙 예외

- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`.
- 데이터 없음:
  - 화면 `Case_금융거래한도계좌 해제_대상없음`, 지정 영역 `Container 3` / `99:47875`.
- 데이터 있음:
  - 화면 `Case_금융거래한도계좌 해제_대상있음`, 지정 영역 `Container 3` / `88:25364`.
- **두 참조의 현재 Title / Section은 잘못 적용되어 있으므로 현재 인스턴스의 서체·크기·높이·부가 설명 구성을 제목 원본 스펙으로 학습하지 않는다.** 원본 스펙은 사용자 확정값 **`Title/xl∙18∙Bold`**다. 신규 생성은 이 원본 스타일을 사용하고 기존 일반 UI 서체 규칙을 따른다.
- 제목의 정확한 행높이·내부 간격은 위 원본 스타일/컴포넌트로 확인하며 현재 화면의 제목 높이를 근거로 추정하지 않는다. 다른 패턴에 적힌 Title / Section의 과거 관찰 높이 역시 이 원본 서체 스펙을 덮어쓰지 않는다.
- 이 절은 제목·Table 조합과 상태별 간격 기록이다. Figma 원본은 수정하지 않았다.

#### 공통 조합

```text
Title / Table                        V / Fill W·Hug H / gap 20
├─ Title / Section                   원본 Title/xl∙18∙Bold 적용
└─ Table 또는 Table / Contents       데이터 유무에 따라 본문 전환
```

- **Title / Section ↔ Table 사이 gap: 20 / `spacing/2xl`.** 데이터가 없을 때와 있을 때 동일하게 유지한다.
- 관련 요소는 실제 세로 Auto Layout으로 묶는다. 원본 `Title + Table`은 신규 생성 시 대표 명칭 기준 `Title / Table`로 정리한다.
- 원본 콘텐츠 폭은 1360이며 가로 Fill·세로 Hug를 기본으로 한다. BODY padding 상하 48/좌우 40, 다른 BODY Container와의 간격 48은 기존 규칙을 유지한다.
- 두 참조에 별도로 남아 있는 숨김 일반 설명 Text는 `visible=false`다. 숨김 요소 때문에 빈 gap을 남기거나 임의로 설명을 표시하지 않는다. 제목 인스턴스 안에 잘못 포함된 설명 역시 필수 콘텐츠로 복제하지 않는다.

#### A. 데이터 없음: small Feedback

```text
Title / Table                        V / gap 20
├─ Title / Section
└─ Table / Contents                  V / gap 0 / padding 0
   ├─ 상단 경계선                    1px
   ├─ Feedback                       Auto Layout 래퍼 / padding 32 0
   │  └─ Feedback                    실제 인스턴스 / small
   │     ├─ Item / Feedback          48×48
   │     └─ 완료·결과 문구 영역        현재 문구 높이 24
   └─ Divider / Horizontal           secondary / 1px
```

| 관계/영역 | 간격·규격 | 토큰/해석 |
|---|---|---|
| 제목 ↔ 빈 결과 Table 영역 | 20 | `spacing/2xl` |
| 빈 결과 래퍼 padding | 상하 32 / 좌우 0 | `spacing/5xl` |
| Feedback 아이콘 ↔ 문구 | 16 | `spacing/xl` |
| Feedback 아이콘 영역 | 48×48 | small 타입의 Item / Feedback |
| 실제 Feedback 높이 | 88 | 아이콘 48 + gap 16 + 문구 24 |
| Feedback 바깥 래퍼 높이 | 152 | padding 32 + Feedback 88 + padding 32 |
| 하단 Divider | 1 | secondary / thickness=1px |
| Table / Contents 자식 gap | 0 | 경계선과 Feedback 영역을 이어 붙임 |

- **데이터가 없는 결과 안내는 Feedback small을 사용한다.** 완료 화면의 large Feedback으로 바꾸지 않는다.
- 원본 Feedback은 `varient=small`, component key `5043fce90aa14ec77b4a1ca9816dc0b3f746d0ea`다. 가로 Fill·세로 Hug, 내부 세로 배치·가로 중앙 정렬이다.
- 원본 안내 문구는 `금융거래한도제한 계좌가 없습니다`. 실제 문구는 해당 기획안에 따른다.
- 원본 상단선은 높이 0의 LINE에 stroke 1이 적용되어 레이아웃 높이를 차지하지 않는다. Feedback 래퍼 152와 하단 Divider 1이 합쳐져 외부 Table 영역 높이는 153이다. 상단선의 보이는 두께와 Auto Layout이 차지하는 높이를 구별한다.
- 이 상태는 상단 경계선 + 빈 결과 Feedback + 하단 Divider이며 **데이터 표의 Header 행을 표시하지 않는다.** P07의 팝업 빈 결과는 Header 행을 유지한 별도 패턴이므로 모든 no-data 화면에 동일하게 강제하지 않는다.
- 원본은 Table 이름의 **세로 Auto Layout 래퍼**이며 데이터 셀이 없는 상태다. P06의 실제 데이터용 Grid Table과 역할을 구별한다. 신규 명명은 `Table / Contents` 등 역할에 맞게 정리하고, 실제 데이터 표는 P06의 Grid 방식으로 구성한다.
- 제목 스펙이 잘못된 원본의 전체 Container 높이와 Table 시작 y는 재사용하지 않는다. 올바른 제목 스타일을 적용한 뒤 간격 20과 Hug로 배치를 다시 계산한다.

#### B. 데이터 있음: Grid Table

```text
Title / Table                        V / gap 20
├─ Title / Section                   원본 Title/xl∙18∙Bold 적용
└─ Table                             GRID / 2열·2행
   ├─ Table / Header                 계좌번호 / 폭 240 고정
   ├─ Table / Cell                   값 / 남은 폭 Fill
   ├─ Table / Header                 상품명 / 폭 240 고정
   └─ Table / Cell                   값 / 남은 폭 Fill
```

| 관계/영역 | 간격·규격 | 적용 |
|---|---|---|
| 제목 ↔ Grid Table | 20 | `spacing/2xl` |
| Grid row gap / column gap | 0 / 0 | 셀 경계를 맞닿게 구성 |
| 셀 padding | 상하 12 / 좌우 16 | `spacing/lg` / `spacing/xl` |
| 제목 열 / 값 열 | 240 고정 / 1120 Fill 실측 | 전체 1360에서 남는 폭을 채움 |
| 표 행 높이 | 45 실측 | 같은 행의 Header·Cell 세로 Fill |
| 표 전체 높이 | 91 실측 | 두 행 45×2 + 상단선 1 |

- 원본 `Table Grid`는 실제 GRID이고 열 트랙은 `[HUG, FLEX]`다. 고정 240 Header가 첫 열을 결정하고 데이터 셀이 나머지 폭을 채운다. 신규 프레임 이름은 `Table`로 하고 P06 규칙을 따른다.
- 이 데이터 있음 상태에서는 해당 Grid를 표시하며 데이터 없음용 Feedback을 함께 노출하지 않는다. 콘텐츠 변화에 따라 표·부모 높이를 Hug로 재계산한다.
- 바깥 원본 Container 3의 gap은 24이나 직접 자식이 `Title + Table` 하나뿐이라 현재 시각적 간격을 만들지 않는다. **제목↔표 사이에 24를 적용하지 않고 내부 조합의 20을 적용한다.**
- 원본 제목 래퍼의 gap 16 역시 추가 설명이 숨겨진 현재 상태에서는 별도 간격을 만들지 않는다. 원본의 잘못된 제목 높이 31·전체 조합 높이 142를 올바른 스타일의 기준으로 쓰지 않는다.

#### 재사용 시 핵심

- `Title / Section`의 원본 스타일 `Title/xl∙18∙Bold`를 적용한다.
- 제목·표 조합 gap은 상태와 관계없이 20이다.
- 데이터 없음은 small Feedback, 래퍼 상하 32, 아이콘·문구 gap 16이다.
- 데이터 있음은 실제 Grid Table, 고정·Fill 열, 셀 상하 12/좌우 16이다.
- 현재 두 화면의 제목 인스턴스 스펙을 복제하지 않으며 원본 전체 높이를 고정하지 않는다.


### P09. 1depth 탭 우측 버튼 및 2depth 탭·SummaryBox 조합

#### 탭명 뒤 건수(카운팅) 표기 — 사용자 확정

- **Tab에 건수를 표시할 때는 탭명 뒤에 공백 한 칸을 넣고 건수를 같은 라벨 텍스트에 이어서 기재한다.** 표기 형식은 `탭명 건수`다.
- 예: `전체 15`, `입출금 5`, `예적금 2`, `대출 0`.
- 기존 `Item / Tab`의 라벨을 수정하며, 카운트를 별도 Count 텍스트·Badge·추가 프레임으로 분리하거나 두 요소 사이 Auto Layout gap으로 띄우지 않는다. 탭 내부 컴포넌트 구조와 스타일은 유지한다.
- 건수 표시는 기획에 따라 적용하며, 이 표기 규칙 자체가 모든 탭에 건수를 추가하라는 의미는 아니다.


- 확인일: 2026-11-10. 파일 `2MavuzZhNpHpqer5fk3ML4`, 페이지 `2:278`, 화면 `Case_조회`.
- 지정 노드는 2depth Tab + SummaryBox를 묶은 원본 `Frame 2147246246`이다. 부모 `Tab` / `88:25530`에서 1depth 탭과 오른쪽 버튼까지 함께 확인했다.

```text
Tab / Contents                         V / gap 20 / Fill W·Hug H
├─ Tab                                 1depth, extendable=false
│  └─ Slot
│     └─ tabs                          H / SPACE_BETWEEN / CENTER
│        ├─ Tab                        1depth / 좌측 탭 묶음
│        │  └─ Slot
│        │     └─ Item / Tab × N
│        └─ BoxButton                  우측 보조 액션 / secondary·small
└─ Tab / SummaryBox                    V / gap 24 / Fill W·Hug H
   ├─ Tab                              2depth, extendable=true
   └─ SummaryBox                       실제 인스턴스
```

- **Tab(1depth) ↔ [Tab(2depth) / SummaryBox] 묶음 사이 gap: 20 (`spacing/2xl`).**
- **Tab(2depth) ↔ SummaryBox 사이 gap: 24 (`spacing/3xl`).** 두 gap의 적용 레벨을 바꾸거나 전체를 동일 간격으로 평탄화하지 않는다.
- 우측 버튼은 Tab 컴포넌트를 Detach하거나 바깥에 절대배치하지 않고 **원본 Tab의 Slot 안 `tabs`에 `Tab`과 `BoxButton`을 넣는 조합**을 사용한다. 버튼은 필요한 화면에만 표시한다.
- `tabs`는 가로 Fill·세로 Hug, SPACE_BETWEEN/CENTER이며 itemSpacing 속성은 4다. 실제 양쪽 콘텐츠 사이 빈 폭은 자동 분배되므로 4px 고정 간격으로 해석하지 않는다.
- 원본 전체 1depth Tab은 1360×60, 좌측 안쪽 Tab은 폭 690 고정·높이 60, 오른쪽 BoxButton은 116×40 Hug 실측이다. 버튼은 세로 가운데(y=10)에 놓인다. 이 좌표·690 폭을 모든 화면에 고정하지 않고 기획에 맞는 탭 폭과 Fill/Hug·양끝 정렬로 구성한다.
- 원본 1depth 항목은 각 폭 160·높이 60, 항목 사이 gap 4, 상하 padding 16이다. 예시 문구는 `KB국민은행`/`다른금융`, 우측 버튼은 `다른금융연결`이다.
- 원본 2depth Tab 높이는 40이며 Slot에서 Item / Tab들이 H/gap 8 (`spacing/md`)로 배치된다. Item / Tab은 Hug W·H, padding 상하 6/좌우 12, 내부 gap 2, radius 8이다. 실제 탭 컴포넌트 variant를 유지한다.
- 원본 2depth Tab 40 + gap 24 + SummaryBox 96 = 하위 묶음 160, 1depth Tab 60 + gap 20 + 하위 묶음 160 = 전체 240이다. 내용·줄바꿈이 바뀌면 Hug로 계산한다.
- SummaryBox 원본은 4개 Item / Surface를 H/gap 8로 배치하며 각 폭 334 Fill, 높이 96 실측이다. 각 Surface padding은 상하 20/좌우 32, radius 12, Fill `surface/neutral/tertiary-muted`다. 내부 설명/수치 영역 간격은 8, 높이는 20+8+28=56이다.
- 신규 사용자 정의 조합 이름은 위 예시처럼 역할을 반영한다. 실제 Tab/Slot/Item / Tab 및 SummaryBox 내부 고유 계층은 유지한다.

| 실제 컴포넌트 | variant | component key |
|---|---|---|
| Tab | 1depth, extendable=false | `0d5c704c817e7bdf6c3fca0c7fcfca8d39898e63` |
| Tab | 2depth, extendable=true | `2b1f0b805e6233fcf9436143ddd9b676a8f4c6c1` |
| BoxButton | secondary/small | `b20b82eee273f930c668788109e73de668023c03` |
| SummaryBox | 단일 컴포넌트 | `ac8b7b22c4ce82ef89da0d169d5e1cb4bb62fe19` |
| Item / Surface | variant=solid | `f5a63d3d0715c038047d7617618f3a634029c74c` |

### P10. 목적에 맞게 감싼 단일 InputField의 명명과 배치

- **최신 적용:** 항목명이 있는 폼의 Container·Grid 구조·제목 매핑·오른쪽 입력 영역500 기준은 3.0.4를 따른다. 아래 폭400은 과거 실측이다.

- 원본 래퍼 `InputField box` / `88:25528` 안에 실제 `InputField` 인스턴스 `88:25529` 하나가 들어 있다.
- 신규 제작은 3.0.4의 실제 `Container` 인스턴스를 사용한다. 이 muted 단일 선택 패턴에는 아래에서 확인한 표면·간격을 해당 `Container`의 내부 설정으로 적용한다.

```text
Padding > Slot                        KBDS Container 내부에서 단일 입력을 배치하는 슬롯
└─ InputField                         실제 컴포넌트 인스턴스
   └─ Item / Input
      └─ Item / FilledStyle
         ├─ text
         └─ Item / Affix
            └─ line-chevron-down
```

- 래퍼: H, Fill W·Hug H, padding 사방 **20 (`spacing/2xl`)**, radius **12 (`radius/md`)**, Fill `surface/neutral/tertiary-muted`.
- 원본 래퍼 폭 1360/높이 80, 실제 필드 폭 **400 고정**/높이 **40 Hug**, 왼쪽 정렬이다. `20+40+20=80`이며 필드의 시작 위치는 padding으로 만든다.
- 원본 래퍼 primary SPACE_BETWEEN / counter MIN, gap 0이다. 자식 하나이므로 빈 반대쪽 요소나 가짜 공간을 만들지 않는다.
- 내부 필드는 선택형이며 예시 문구 `A사업자명`, 우측 chevron 20×20이다. 기본 InputField 인스턴스 key는 `6a180f941f7bc12168489ec44f9203d0f3a4e7cc`; 선택형 하위 구성도 유지한다.
- 주변 원본 `Select` 묶음에서 선행 제목/액션 영역과 이 래퍼 사이 gap은 **20**이다. Select 묶음 전체와 아래 탭 조합 사이 gap은 **24**다. 서로 다른 부모의 간격을 래퍼 padding에 중복 적용하지 않는다.

### P11. Body·Footer 별도 padding을 갖는 Card / Surface

#### 사용자 확정 제작 원칙

#### 공통 Slot 구조 보존 규칙

- **사용자 확정 padding 보정:** Card / Surface의 원본 padding이20이어도 일반 콘텐츠 박스 제작 시 사방32로 변경한다. 이는 허용된 명시적 override이며 Slot 계층 보존을 이유로20을 유지하지 않는다. 링크 포함 Data Block·Text Box의 Card 전환 및 본문 구성은 P22를 따른다. P11의 Body/Footer 분리형 padding0 등 명시적 업무 예외는 별도로 유지한다.

- **Card / Surface는 실제 인스턴스를 사용하고, 해당 variant가 제공하는 Slot의 기본 구조를 그대로 보존한다.** 콘텐츠를 넣기 위해 Slot을 임의의 단일 Body 래퍼로 축약하거나, Header·Footer·Affix를 삭제·다른 레벨로 이동하지 않는다.
- 기본 구조가 Header / Body / Footer와 Header / Affix를 제공하는 경우의 적용 순서는 다음과 같다. 각 영역은 비어 있을 수 있으나, 기획상 비노출인 경우에도 구조를 임의 삭제하지 않고 컴포넌트의 표시 속성·slot 상태를 따른다.

```text
Card / Surface                         실제 인스턴스 / Detach 금지
├─ Slot                                원본 Auto Layout·gap·padding 유지
│  ├─ Header                           제목·보조 정보·액션
│  ├─ Body                             주 콘텐츠
│  └─ Footer                           하단 정보·보조 액션
└─ Header / Affix                      컴포넌트가 제공하는 독립 Affix 영역
```

- 신규 화면에서는 동일 Card / Surface variant의 검증된 원본 인스턴스를 복제하거나, 최신 KBDS 인스턴스를 삽입한 뒤 **각 Slot 영역의 콘텐츠만 교체**한다. Slot 자체의 Auto Layout, 영역 순서, padding, gap, sizing과 Affix의 부모 레벨을 수작업 구조로 재작성하지 않는다.
- 이 구조 보존 원칙은 카드의 기본 padding 및 표면 스타일보다 우선한다. P11의 Body·Footer 별도 padding 규칙은 조회 카드용 **콘텐츠 배치 예외**이며, 원본 Slot 계층을 변경해도 된다는 뜻이 아니다.
- 카드마다 실제 variant가 제공하는 영역 수와 상태가 다를 수 있다. 따라서 다른 카드의 Header·Footer를 기계적으로 추가하지 않으며, **선택한 Card / Surface 인스턴스가 제공하는 Slot 구조를 기준**으로 사용한다.

- 현재 원본 `Container` / `88:25631`은 FRAME이나 **재사용·신규 생성에서는 실제 `Card / Surface` 인스턴스로 감싼다.** 이 조회 카드에는 내부 액션과 이동 요소가 있으므로 일반 데이터 박스로 대체하지 않는다.
- **Card / Surface 자체 padding은 사방 0**이다. Slot 안의 **Body와 Footer에 각각 원본의 padding을 적용**하여 흰색 본문과 회색 하단 영역이 카드 경계까지 이어지게 한다.
- 이 패턴은 기존 Card / Surface 기본 padding 32의 **명시적 예외**다. 기본 32를 바깥 카드에 유지한 채 내부 Body/Footer padding을 추가해 여백을 이중으로 만들지 않는다.
- 문서의 아래 Body/Footer는 카드 Slot 내부의 역할별 영역이다. List 컴포넌트 Slot-Middle 안에 있는 원본 `Body`와는 적용 범위가 다르다.

```text
Card Group                            반복 시 V / gap 12
└─ Card / Surface                     실제 인스턴스 / padding 0 / V gap 0
   └─ Slot                            V / gap 0 / padding 0
      ├─ Body                         padding 위32·우32·아래16·좌32
      │  └─ List / Contents           V / gap 8
      │     ├─ List                   계좌 주요 정보 / suffix 포함
      │     └─ Infobox / Button Area  H / 양끝·중앙 정렬
      │        ├─ Infobox / Basic
      │        └─ Button Area         H / gap 16
      │           ├─ BoxButton Group  H / gap 8
      │           │  ├─ BoxButton      이체 / secondary·small
      │           │  └─ BoxButton      조회 / secondary·small
      │           └─ Item / Suffix    reactionButton
      └─ Footer                       padding 위16·우20·아래16·좌20
         ├─ Left                      H / gap 8
         │  ├─ IconButton / Text      링크 아이콘 + 금고명
         │  ├─ Divider / Vertical
         │  └─ Text                   계좌번호
         └─ Right                     H / gap 16
            ├─ Amount / BoxButton Group  H / gap 8
            │  ├─ Amount              금액 + 단위 / gap 4
            │  └─ BoxButton Group     H / gap 4
            │     ├─ BoxButton        채우기 / secondary·xsmall
            │     └─ BoxButton        꺼내기 / secondary·xsmall
            └─ IconButton             더보기 / 24
```

위 조합/그룹 이름은 신규 생성의 역할별 명명 예시다. 원본은 바깥 Container, 안쪽 Container, vStack, hStack, PlusContainer 등의 FRAME 조합이며 Card / Surface로 이미 만들어진 상태는 아니다. **문서 기록을 위해 원본을 수정하지 않았으며**, 원본 Card / Surface component key를 확인한 것처럼 임의의 key를 부여하지 않는다. 생성 시 최신 KBDS의 실제 Card / Surface를 선택하고 고유 슬롯 계층을 유지한다.

#### 영역별 padding·크기·간격

| 영역/관계 | 적용값 | 토큰/원본 관찰 |
|---|---|---|
| Card / Surface 바깥 padding | **0** | 사용자 확정 예외 |
| Slot의 Body ↔ Footer | gap **0** | 두 표면을 밀착 |
| Body padding | 위32 / 우32 / 아래16 / 좌32 | `spacing/5xl` / 아래 `spacing/xl` |
| Body 내부 List ↔ 보조 행 | **8** | `spacing/md` |
| Footer padding | 상하16 / 좌우20 | `spacing/xl` / `spacing/2xl` |
| 카드 반복 간격 | **12** | 원본 List Box Group gap 12 → 신규 Card Group |
| Body 정보 행(List) | 높이 60 실측 | 가로 Fill, List 내부 gap 16 |
| Body 보조 행 | 높이 40 실측 | SPACE_BETWEEN/CENTER |
| Body 보조 행 오른쪽 버튼 영역 | gap **16** | 버튼 그룹 ↔ reaction suffix |
| 이체 ↔ 조회 | gap **8** | 각 버튼 120×40, secondary/small |
| Footer Left 자식 간격 | **8** | 링크·명칭 조합 / 세로 Divider / 계좌번호 |
| 링크 아이콘 ↔ 명칭 | **8** | IconButton 20×20 |
| Footer Right 자식 간격 | **16** | 금액·버튼 묶음 ↔ 더보기 |
| 금액 ↔ xsmall 버튼 그룹 | **8** | `spacing/md` |
| 금액 숫자 ↔ 원 | **4** | `spacing/xs` |
| 채우기 ↔ 꺼내기 | **4** | 각 49×28 실측, secondary/xsmall |
| 더보기 IconButton | 24×24 | secondary/24 |

- Body는 Fill W·Hug H, 원본 안쪽 높이 **156 = 위32 + [List60 + gap8 + 보조행40] + 아래16**이다.
- Footer는 H, SPACE_BETWEEN/CENTER, Fill W·Hug H, 원본 높이 **60 = 상16 + 가장 높은 자식28 + 하16**이다. 좌우 배치의 원본 itemSpacing 값 20은 실제 양쪽 사이 고정 빈 폭이 아니다.
- 원본 바깥 폭 1360, 높이 220이며 테두리 2가 사방 레이아웃에 포함되어 내부 폭은 1356이다. 높이는 `상단선2 + Body156 + Footer60 + 하단선2 = 220`이다. 테두리를 다시 외부 padding 2로 중복 재현하지 않는다.
- 원본 외곽 radius 12 (`radius/md`), border는 `stroke/xl` 2px + `border/neutral/tertiary`다. 실제 Card / Surface의 대응 상태·토큰으로 같은 외관을 맞춘다. 내부 Body의 흰색은 `surface/neutral/quaternary-muted`, Footer의 회색은 `surface/neutral/tertiary-muted`다.
- 원본 Body의 stroke paint는 visible=false, Footer strokes는 빈 배열이다. 남아 있는 strokeWeight 바인딩만 보고 내부 테두리나 분리선을 추가하지 않는다.
- Body 원본의 별도 gap 12는 직접 자식 vStack 하나라 현재 시각 간격을 만들지 않는다. 실제 List와 보조 행 사이 간격은 vStack의 **8**이다.
- Footer의 왼쪽은 계좌 연결/명칭/계좌번호, 오른쪽은 금액/채우기·꺼내기/더보기 조합이다. 숫자 전용 금액·계좌번호는 기존 Pretendard 규칙을 따른다. 문구·금액은 원본 기획으로 교체한다.

#### 카드 내부 버튼 variant 조합

- **카드 내부 BoxButton은 secondary로만 제한하지 않는다. `모으기`처럼 `variant=tertiary`인 버튼도 함께 배치할 수 있다.** 각 액션의 variant는 해당 기획·디자인 역할에 맞게 유지하며 모든 버튼을 같은 variant로 통일하지 않는다.
- 확인된 조합: **모으기 = tertiary/small**, **이체·조회 = secondary/small**. 순서는 `모으기 → 이체 → 조회`다.
- 이 예시에서 각 버튼은 **120×40**, 실제 가로 Auto Layout `BoxButton Group`의 버튼 간 gap은 **8 (`spacing/md`)**이다. 버튼 개수는 화면 기획에 따르며 모으기를 모든 카드에 필수로 추가하지 않는다.
- tertiary 버튼도 실제 BoxButton 인스턴스와 해당 variant를 사용한다. secondary 인스턴스의 Fill만 임의로 바꿔 대신하지 않는다.

```text
BoxButton Group                     H / gap 8
├─ BoxButton                        모으기 / tertiary·small / 120×40
├─ BoxButton                        이체 / secondary·small / 120×40
└─ BoxButton                        조회 / secondary·small / 120×40
```

#### List 내부 정보 구조

- 실제 List는 `Slot-Middle` + `Slot-Suffix`를 H/gap **16**으로 배치한다. Suffix는 iconButton 타입이며 원본 24×24다.
- Slot-Middle 안 정보 행은 은행 아이콘 영역(24)과 정보 영역을 H/gap **12**로 결합한다.
- 정보 영역은 V/gap **2**로 First/Second 행을 배치한다.
- First 행은 상품명·은행·계좌번호 묶음과 잔액을 양끝 정렬한다. 상품명·Divider·계좌 정보의 내부 간격은 8, 은행명↔계좌번호는 4다.
- Second 행은 수정 가능한 표시명과 최근 거래/잔액 등 보조 데이터를 양끝 정렬한다. 원본 hStack itemSpacing 16과 실제 양끝 빈 폭을 구별한다.
- 이 내부 구조는 List의 실제 인스턴스·슬롯을 재사용하며 Card의 Body를 대신하는 임의 절대좌표 텍스트로 재구성하지 않는다.

| 실제 하위 컴포넌트 | 원본 variant | component key |
|---|---|---|
| List | 단일 컴포넌트 | `efc578a125431c008569ed3affe51759bb11531b` |
| Infobox / Basic | size=medium, status=info | `74e62192ed17356a3e353cc17754cce4d921c383` |
| BoxButton | tertiary/small（모으기 예시） | `adc24d1239ed006ee1f91cb4a8ad99fff9651f22` |
| BoxButton | secondary/small | `b20b82eee273f930c668788109e73de668023c03` |
| BoxButton | secondary/xsmall | `9d292f00e41cb996e999ff0f9f25faa2994eedd6` |
| Item / Suffix | variant=iconButton | `648fdb7c47d14666faa86ece4766fd639f8d4356` |
| Item / Suffix | variant=reactionButton | `850edb79385d21e34f15bb08a927a2e7509eb067` |
| IconButton | secondary/24 | `d9a1a69acb340ca57be86e75cc6f8ab508d3b1c3` |

구조·padding·간격을 유지하되 콘텐츠 변화에는 Hug/Fill로 대응한다. 신규 카드는 실제 Card / Surface 인스턴스이며 Detach를 금지한다.


### P12. 최하단 CTA와 Accordion, 안내형·계좌형 Accordion

- **최하단 CTA 영역과 Accordion 영역 사이 간격은 48 (`spacing/7xl`)**이다. 영역 순서는 기획을 따르며 버튼 자체 padding이나 Accordion 내부 gap에 48을 중복 적용하지 않는다.
- 실제 Accordion 인스턴스와 확장 슬롯을 유지하며 Detach하지 않는다. 아래 값은 펼친 상태의 실측이다. 전체 높이는 콘텐츠와 열림·닫힘 상태에 따라 계산한다.

#### 일반 안내 Accordion 스펙

- **‘알려드립니다’ 안내 Accordion은 항상 컴포넌트 prop `hasDivider=false`로 사용한다.** 확인된 속성명은 `hasDivider#1302:31`이다. Divider 레이어만 수동으로 숨기거나 삭제하는 대신 실제 prop을 설정한다. 아래 원본 구조·높이 기록에 Divider가 포함되어 있어도 신규 제작에는 이 사용자 확정값을 우선하고 높이를 Hug로 다시 계산한다.

```text
Accordion                            standard / basic / medium
├─ Title Area                        H / gap 8 / padding 16 0
│  ├─ Item / Prefix                  info 아이콘 24
│  ├─ Content / Start                Fill W / 내부 gap 4
│  └─ IconButton                     펼침·접힘 / 24
├─ Expand Area                       V / gap 0 / padding 위8·아래16·좌우0
│  └─ Slot-contents
│     └─ TextList Group              복수 안내 시 V / gap 4
│        └─ TextList / Unordered × N
└─ Divider / Horizontal              secondary / 1px
```

- 원본 Accordion: 폭 1360, Fill W·Hug H, V/gap 0/padding 0, `variant=standard, type=basic, size=medium, expanded=true`.
- Title Area: 높이 56, 가로·세로 MIN/CENTER, 상하 padding 16 (`spacing/xl`), 아이콘·제목·우측 아이콘 사이 gap 8 (`spacing/md`). 제목은 KBFG Text Bold 14/20이다.
- 본문 Expand Area: 위 8 (`spacing/md`) / 아래 16 (`spacing/xl`), 좌우 0. 본문 슬롯은 Fill W·Hug H다.
- 원본 Slot-contents에는 높이 20인 TextList 4개가 gap 8로 직접 들어 있다. **신규 생성은 사용자 확정 공통 규칙에 따라 실제 TextList Group으로 묶고 항목 간 gap 4 (`spacing/xs`)를 적용한다.** 원본 gap 8을 새 기본값으로 사용하지 않는다.
- 원본 TextList는 bullet/size=14/depth=1, 왼쪽 padding 12다. 그룹 gap 4는 마커↔본문 간격과 별개다.
- 원본 전체 높이 185는 `Title56 + [위8 + 슬롯104 + 아래16] + Divider1`이다. 4개 한 줄 항목에 최신 gap 4를 적용하면 슬롯은 92, 전체는 173으로 계산된다. 줄바꿈 시에는 Hug로 증가한다.
- Accordion component key: `d14342b496bd3aa5d2e707cf26a183daf5d401ce`.

#### 계좌 관련 Accordion: boxData

- **계좌 관련 데이터를 묶는 Accordion은 `variant=boxData`를 사용한다.** 확인된 원본은 `type=basic, size=large, expanded=true`, component key `15a36367e1935a1a4ace29356ec692971d820bdf`다.
- root는 V/gap 0/padding 0, Fill W·Hug H, radius 12다. 원본 외부 폭 1360, 테두리 안 콘텐츠 폭 1358이다.
- Title Area는 상하 padding 24 (`spacing/3xl`)·좌우 32 (`spacing/5xl`), H/gap 12 (`spacing/lg`), 높이 76 실측이다. 계좌 식별 정보와 이체건수·금액, 삭제·펼침 버튼을 실제 컴포넌트 구조로 유지한다.
- Expand Area는 V/gap 0/padding 0이며 Divider / Horizontal 다음 Slot-contents가 온다.

```text
Accordion                            variant=boxData
├─ Title Area                        계좌 정보·건수·금액·액션
└─ Expand Area
   ├─ Divider / Horizontal
   └─ Slot-contents                  padding 0 / gap 0
      └─ Container                   V / padding 32 / gap 32
         ├─ Container 1              출금계좌 입력 / V gap 16
         │  ├─ Title / Section
         │  └─ Table
         ├─ Container 2              입금계좌 입력 / V gap 16
         │  ├─ Title / Section
         │  └─ Table
         └─ Container 3              입금계좌 목록 / V gap 16
            ├─ Title / Section 및 버튼 영역
            ├─ Table
            └─ 표 하단 도구 영역
```

- **Slot 안 전체 콘텐츠 Container는 사방 padding 32, Container 1/2/3 사이 gap 32 (`spacing/5xl`)**다. 이 32는 외부 Accordion 반복 간격이나 제목↔표 간격이 아니다.
- **각 내부 제목은 Title / Section, 다음 콘텐츠와 gap 16 (`spacing/xl`)**을 사용한다. 원본 서체 스펙 `Title/xl∙18∙Bold`를 적용한다.
- 계좌 boxData 안의 Title / Section↔Table 간격 **16은 P08 일반 제목·표 조합 gap 20의 명시적 예외**다. 일반 패턴의 20을 이 슬롯에 일괄 덮어쓰지 않는다.
- 원본 Container 높이 314/284/207과 전체 1012는 현재 내용의 관찰값이다. 실제 서체·데이터·줄바꿈·펼침 상태에 맞게 Hug로 재계산한다.

### P13. 제목이 표시된 InputField 열거와 SegmentedControl / Contents

- **Container의 입력 영역은 3.0.4를 따른다.** 단독 입력500 fixed, 입력+버튼 행 전체500 fixed·입력 Fill·버튼 Hug이며 아래400/570/580은 과거 실측이다. 항목명이 있는 입력은 Grid 왼쪽의 `Title / Element`에 원본 제목을 매핑하고 오른쪽 원형의 `hasTitle`을 끈다.

#### 제목 노출 InputField Group

```text
InputField Group                       V / gap 16
├─ InputField                          Title 노출 / 폭 400
│  ├─ Title / Element                  높이 20
│  └─ Item / Input                     높이 40
└─ InputField / BoxButton Group         H / gap 8 / 아래 정렬
   ├─ InputField                       Title 노출 / 폭 400
   └─ BoxButton Group                  H / gap 8
```

- **제목이 표시된 InputField를 세로로 열거할 때 항목 간 gap 16 (`spacing/xl`)**을 적용한다. 원본은 첫 필드 68 + gap16 + 두 번째 필드/버튼행 68 = 전체 152다.
- 필드 내부 Title / Element↔입력 영역 gap은 **8 (`spacing/md`)**이며, 현재 `20+8+40=68`이다. 필드 내부 gap 8과 필드 상호 gap 16을 구별한다.
- 원본 첫 라벨은 `내 통장 표시`, 둘째는 `받는 분 통장 표시`다. 제목은 필드 자체의 Title을 표시하며 임의 별도 페이지 제목으로 교체하지 않는다.
- 두 번째 행은 H, primary MIN / counter MAX: **입력 필드의 아래쪽과 버튼 아래쪽을 맞춘다.** Title을 포함한 필드 전체 높이 68 가운데에 버튼을 놓지 않는다.
- 입력 필드↔버튼 그룹 gap 8, 버튼 상호 gap 8이다. 원본 버튼은 추가(50×40)와 자주쓰는 메모(104×40), 그룹 폭162, 행 전체 `400+8+162=570` 실측이다. 단독 첫 필드는 폭400, 각 필드의 높이는 Hug다.
- 원본 `InputField / Button`, `btn`은 신규 생성 시 실제 구성에 맞게 `InputField / BoxButton Group`, `BoxButton Group` 등으로 명명한다. 컴포넌트 내부 고유 이름은 유지한다.

#### SegmentedControl / Contents와 InputField / Contents

```text
SegmentedControl / Contents            V / gap 16
├─ SegmentedControl                   medium / 높이 40
├─ InputField / Contents              V / gap 8
│  ├─ InputField / BoxButton          H / gap 8
│  │  ├─ InputField                   폭 400 / 높이 40
│  │  └─ BoxButton                    출금가능금액 및 한도조회
│  └─ Text Group                      안내문 묶음 / V gap 4
│     ├─ Text Group                   가로 안내 1행 / H gap 8
│     └─ Text Group                   가로 안내 2행 / H gap 8
└─ CheckBox                           다음이체 시 출금계좌 동일하게 저장
```

- **SegmentedControl↔InputField / Contents 사이 gap 16 (`spacing/xl`)**.
- **SegmentedControl / Contents 자체는 V/gap 16**으로 SegmentedControl, 입력·설명 묶음, CheckBox를 배치한다. 입력·설명 묶음↔CheckBox도 16이다.
- **InputField / Contents 자체는 V/gap 8 (`spacing/md`)**으로 입력/버튼행과 안내문 묶음을 결합한다.
- 입력/버튼행은 H/gap8. 원본 필드400 + gap8 + 조회버튼172 = 폭580, 높이40이다.
- 안내문 두 행은 V/gap4 (`spacing/xs`), 각 행의 Text·Divider 조합은 H/gap8이다. 각 안내 행 높이17, 두 행 묶음 높이38, InputField / Contents 높이는 `40+8+38=86`이다. 일반 Text 조합이므로 TextList Group으로 잘못 명명하지 않는다.
- 전체 원본 높이는 `SegmentedControl40 +16 + 입력설명86 +16 + CheckBox24 =182`다. 폭·높이는 내용 변화에 맞게 Hug/Fill로 계산한다.
- SegmentedControl은 실제 `size=medium, disabled=false` 인스턴스이며 component key `0913c191bc17e51c03c037c519dcc4149ac4ac23`다. 출금계좌 예시는 국민은행/다른금융(165×40), 입금방식 예시는 직접입력/파일등록/자주쓰는거래(271×40)다.

### P14. 테이블 col width의 원본 구조 기준

- **퍼블리싱 관점의 col width는 해당 화면의 실제 Table 구조에서 열별 폭과 고정·Hug·Fill 정책을 확인해 적용한다.** P06 목록의 80/120이나 P05 상세의 240을 모든 표의 전역 기본 열 너비로 복사하지 않는다.
- 열별 실제 폭을 기준으로 헤더·모든 행을 동일하게 맞추고, 고정/내용 기준 열과 남은 폭을 채우는 열을 구별한다. 서로 다른 열을 임의로 균등 분배하지 않는다.
- 현재 계좌 boxData 안에서 확인한 2열 입력형과 7열 목록형의 기준은 다음과 같다. 화면 링크는 저장하지 않는다.

| 표 종류 | 전체 실측 폭 | 열별 기준 폭·정책 | Grid 트랙 |
|---|---:|---|---|
| 출금계좌 입력 | 1294 | 라벨 200 고정 / 값 1094 Fill | HUG / FLEX |
| 입금계좌 입력 | 1300 | 라벨 200 고정 / 값 1100 Fill | HUG / FLEX |
| 입금계좌 목록 | 1294 | 80 / 80 / 156 / 180 / 172 / 242 / 나머지 Fill 384 | HUG×6 / FLEX |

| 입금계좌 목록 열 | 기준 폭 | 적용 의미 |
|---|---:|---|
| 선택 | 80 | 고정 기준 영역 |
| NO | 80 | 고정 기준 영역 |
| 입금기관 | 156 | 해당 열의 내용·입력 필드 기준 실측 |
| 계좌번호 | 180 | 해당 열의 내용·입력 필드 기준 실측 |
| 이체금액(원) | 172 | 해당 열의 내용·입력 필드 기준 실측 |
| 계좌명 | 242 | 해당 열의 내용·입력 필드 기준 실측 |
| 작성한 내용 노출 | 384 (현재 폭에서) | 남는 폭을 채우는 Fill |

- 목록의 앞 6열 합은 910, 전체1294에서 남은384가 마지막 열이다. 마지막384를 모든 화면에서 고정하지 않는다. HUG 열도 임의로 균등 Fill로 바꾸지 않고 원본의 기준 폭을 확보한다.
- 원본 목록 3~6열 Header는 Fill, 데이터 Cell은 Hug로 조회되었으며 트랙은 HUG다. 자식 sizing과 트랙 sizing을 구별한다. 퍼블리싱에서는 원본 기준 열 폭을 유지하면서 마지막 열이 남는 영역을 채우도록 구현한다.
- 세 표 모두 실제 Grid row/column gap은 0이며 Header/Cell을 동일한 열 구조에 배치한다. 기존 P06 Grid 제작 규칙은 유지한다.
- **입금계좌 입력 표는 부모 Container 폭1294보다 표 폭1300이 6 크게 설정된 원본 불일치가 있다.** 기록된 실측1300/1100을 무조건 다른 화면에도 고정 복제하지 않는다. 제작 시 부모 가용 폭과 기획을 확인해 표 전체를 정렬하되 라벨200 고정·값 Fill 정책을 유지한다. 부모1294에 맞추면 값 열은1094가 된다.

### P15. Infobox / Solid 다음 박스 UI와 약관 동의 템플릿

#### 공통 간격 규칙

- **Title / Page 아래 Infobox / Solid, 그 아래 박스형 UI가 이어질 때 Infobox / Solid↔박스 UI 사이 gap은 20 (`spacing/2xl`)**이다.
- 이 규칙은 Solid 안내와 그 다음 박스 사이에 적용한다. 기존 Title / Page↔Infobox 간격을 임의 변경하지 않으며, Infobox / FullWidth 다음 일반 콘텐츠 gap48을 이 특정 조합에 덮어쓰지 않는다.
- **복수 ConsentGroup 사이 간격은 20 (`spacing/2xl`)**이다. 약관 템플릿은 Infobox / Solid, ConsentGroup들, 최종동의·안내 묶음을 V/gap20으로 배치한다.

```text
약관 본문                             V / Fill W·Hug H / gap 20
├─ Infobox / Solid                    medium / info
├─ ConsentGroup
├─ ConsentGroup
├─ ConsentGroup …
└─ 최종동의 / 안내 묶음                V / gap 12
   ├─ ConsentFinal                    variant=muted
   └─ TextList / Unordered            star / size14 / depth1
```

- 템플릿 전체 실측 폭1012·높이1776과 그룹 개수4는 예시다. 실제 화면의 가용 폭과 약관 수에 맞게 Fill/Hug로 구성한다.
- Infobox / Solid: 실제 `size=medium, status=info`, padding 상하12/좌우16, radius12, 높이44 실측. Title Area 내부 아이콘·문구 gap6이다. component key `18356a16cb958afdf54f8fe4da07401b6412640d`.

#### ConsentGroup의 내부 구성과 간격

```text
ConsentGroup                         실제 인스턴스
└─ Container                         V / gap 0 / padding 20 32 / radius12
   ├─ Item / Consent                 variant=1d / 그룹 전체동의
   └─ Slot                           V / gap 0 / bottom padding4
      ├─ Divider 래퍼                위8 / 아래12 / 내부 선1
      ├─ Item / Consent              variant=2d
      ├─ Item / Consent              variant=2d
      └─ Item / Consent              필요한 경우 variant=3d-group
         ├─ Top                      상하 padding8
         └─ Slot-Depth-3
            └─ Item / Consent × N    variant=3d / V gap0
```

| 영역/관계 | 값 | 주의 |
|---|---|---|
| ConsentGroup ↔ ConsentGroup | **20** | 부모의 반복 간격 |
| 그룹 내부 Container padding | 상하20 / 좌우32 | 그룹 바깥 gap20과 별개 |
| 그룹 Container gap | 0 | 그룹 전체동의와 슬롯 사이 |
| 전체동의 1d | 상하 padding12 / 좌우0 / 내부 gap8 | 현재 24 높이 콘텐츠를 포함해 행48 |
| 개별동의 2d | 상하 padding8 / 좌우0 / 내부 gap8 | 현재 행40 |
| Slot | gap0 / bottom padding4 | 개별 항목은 자신의 padding으로 간격 확보 |
| Divider 래퍼 | 위8 / 선1 / 아래12 =21 | 임의 gap21로 대체하지 않음 |
| 3d-group | 좌 padding32 / 아래12 / gap0 | 제목행 Top40 + 하위 항목들 |
| 3d 항목 | 상하 padding4 / 내부 gap8 | 현재 행32, 항목 상호 gap0 |

- 부모 gap20은 **여러 ConsentGroup 사이**에만 적용한다. Item / Consent 상호 간격을 모두20으로 바꾸지 않는다.
- 원본 ConsentGroup 바깥 인스턴스의 itemSpacing12는 직접 자식 Container 하나라 현재 그룹 간 여백을 만들지 않는다. 실제 그룹 반복은 부모 V/gap20이 담당한다.
- 1d는 Prefix24 + Fill Label + 선택적 Suffix20 조합이며 요소 사이 gap8이다. 2d·3d·3d-group은 해당 실제 variant를 사용하여 계층과 들여쓰기를 유지한다.
- 템플릿에는 전체동의, 개별동의, 접히는 3depth 동의 항목이 조합된다. suffix/전문 이동/열림 상태/필수·선택 문구는 기획안에 맞게 설정한다. 그룹·항목·체크 상태를 예시 그대로 모든 화면에 고정하지 않는다.
- 신규 반복 래퍼가 필요하면 실제 Auto Layout으로 묶고 `ConsentGroup Group` 등 반복 역할이 드러나는 이름을 사용한다. 인스턴스 내부 고유 명칭과 슬롯은 유지하며 Detach하지 않는다.

#### 최종 동의와 하단 안내

- ConsentFinal은 실제 `variant=muted`, 내부 Container padding 상하4/좌우28, radius12, Item / Consent 1d(행48)를 포함하여 전체 높이56 실측이다.
- ConsentFinal↔아래 주의 안내 묶음 gap은 **12 (`spacing/lg`)**이다. 하단 안내 래퍼는 padding 사방8, 원본 TextList는 star/size14/depth1이며 현재 두 줄 높이40이다.
- ConsentFinal 하단의 주의 안내에 여러 항목이 있으면 `TextList Group`의 항목 간격을 4px로 적용한다. 단일 TextList 인스턴스의 고유 내부 구조와 혼동하지 않는다.

| 실제 컴포넌트 | variant | component key |
|---|---|---|
| ConsentGroup | 단일 컴포넌트 | `57c6f66085338e360c0c8cff4da4c8881842ad49` |
| Item / Consent | 1d | `ebac2930b3bb7662d3b37ef88d01213c7785aa81` |
| Item / Consent | 2d | `8295a350882644017a887db15ec7c69aef378086` |
| Item / Consent | 3d-group | `8109cc712d77c5ed727737b7f6f55fcc73d986c2` |
| Item / Consent | 3d | `5b52e206cba5f7c61b58dd02c98de74f41013ce6` |
| ConsentFinal | muted | `d711b66277395b32eb043de1549c940dfa195b0d` |

위 기록은 원본 확인과 사용자 확정값에 따른다. Figma 원본은 수정하지 않았으며 화면 링크는 기록하지 않는다.


### P16. 표 상·하단 도구, 별도 일괄 변경 행과 Pagination을 갖는 목록

#### 적용 범위

- 확인일: 2026-11-10. 전달된 영역은 목록을 구성하는 Container이며, P01의 총 건수·상단 도구 패턴에 **양쪽 하단 TextButton Group, 별도 일괄 변경 행, Pagination**을 결합한 경우다.
- 실제 컴포넌트·Auto Layout·토큰·가시성을 조회하고 화면 스크린샷과 대조했다. 화면 링크는 저장하지 않으며 Figma 원본은 수정하지 않았다.
- 일반 BODY의 제목·안내 영역과 목록 영역은 기존 규칙을 따른다. 이번 기록의 주요 범위는 아래 목록 구성이다.

#### 구조와 배치

```text
Container [N]                        V / Fill W·Hug H / gap 20
├─ Tab                               1depth, extendable=true / 높이 60
└─ 목록 콘텐츠 래퍼                    V / gap 20
   ├─ Amount / Contents              H / gap 20 / 아래 정렬
   │  ├─ Amount                      Fill W / Hug H
   │  │  ├─ Left                     총 건수
   │  │  └─ Right                    현재 수치 / 전체 수치 + 건
   │  └─ BoxButton Group / InputField H / gap 8 / Hug W·H
   │     ├─ BoxButton Group          H / gap 8
   │     │  ├─ BoxButton             계좌순서변경
   │     │  └─ BoxButton             계좌그룹관리
   │     └─ InputField               그룹 전체
   └─ Table / Contents               V / Fill W·Hug H / gap 16
      ├─ Table                       실제 Grid
      ├─ TextButton Group / TextButton Group
      │  ├─ TextButton Group         필터 / 검색 / 편집
      │  └─ TextButton Group         txt. 저장 / 엑셀 저장 / 인쇄
      ├─ Text / Contents             H / 오른쪽 정렬 / gap 8
      │  ├─ Text                     다중선택 그룹변경
      │  │  └─ Content
      │  ├─ InputField               전체
      │  └─ BoxButton                이동
      └─ Pagination / Basic          가운데 정렬
```

- 위 목록 콘텐츠 래퍼는 기획 역할에 맞게 명명한다. 원본은 상·하위에 `Amount / Contents`가 중복되어 있으므로 동일 조합 명칭을 중첩 복제하지 않는다.
- 실제 Grid 프레임은 신규 생성 시 P06 규칙에 따라 `Table`로 명명한다. Grid와 그 아래 도구·페이지를 묶는 외부 세로 래퍼 `Table / Contents`를 구별한다.
- 각 관련 요소는 실제 Auto Layout으로 묶고, 인스턴스를 Detach하거나 자식 좌표만으로 표·도구를 배열하지 않는다.

#### 간격·크기·정렬

| 관계/영역 | 적용값 | 토큰·정렬 |
|---|---|---|
| Tab ↔ 목록 요약·도구 | 20 | `spacing/2xl` |
| Amount / Contents ↔ 표 | 20 | `spacing/2xl` |
| Amount ↔ 오른쪽 버튼·필드 묶음 | 20 | Amount가 Fill로 남는 폭을 차지 |
| 상단 BoxButton 상호 | 8 | `spacing/md` |
| 상단 버튼 그룹 ↔ 선택 필드 | 8 | `spacing/md` |
| 표 ↔ 양쪽 TextButton 도구 행 | **16** | `spacing/xl` |
| TextButton 도구 행 ↔ 일괄 변경 행 | **16** | `spacing/xl` |
| 일괄 변경 행 ↔ Pagination | **16** | `spacing/xl` |
| 각 TextButton Group의 버튼 상호 | 16 | `spacing/xl` |
| 일괄 변경 Text ↔ InputField ↔ BoxButton | 8 | `spacing/md` |

- 전체 콘텐츠 폭은 1360 실측이다. Tab60 + gap20 + [상단 행40 + gap20 + 표·도구·페이지 묶음684] = 목록 영역824다. 높이는 현재 콘텐츠의 결과이며 고정하지 않고 Hug로 계산한다.
- 상단 Amount / Contents는 H, primary MIN / counter MAX다. Amount는 Fill W·Hug H(952×24), 오른쪽 도구는 Hug W·H(388×40)라 하단을 맞춘다. 우측 배치를 위해 절대 x/y를 주지 않는다.
- 상단 버튼은 BoxButton secondary/small, 높이40이다. 계좌순서변경은 폭120 고정, 계좌그룹관리는 폭100 Hug, 상단 선택형 InputField는 폭152 고정이다. 필드와 버튼의 실제 컴포넌트/슬롯을 유지한다.
- 양쪽 TextButton 도구 행은 H, **SPACE_BETWEEN/MIN**, Fill W·Hug H, 높이20이다. 좌측 그룹161×20, 우측 그룹216×20 실측이며 각 그룹은 Hug다. 원본 itemSpacing20이 있어도 양끝 사이 실제 빈 폭을 고정20으로 만들지 않는다.
- TextButton은 모두 **primary/small**, 높이20이며 아이콘·문구 gap2다. 왼쪽은 필터/검색/편집, 오른쪽은 txt. 저장/엑셀 저장/인쇄다. 기능·문구·노출 여부는 기획에 따른다.
- **일괄 변경 행은 위 TextButton 행과 분리된 전체 폭의 H 행이며 primary MAX / counter CENTER로 오른쪽 정렬한다.** P01처럼 왼쪽 도구와 오른쪽 변경 영역을 같은 행에 놓는 구성과 구분한다.
- 일괄 변경은 Text103×20 + gap8 + InputField120×40 + gap8 + 이동 BoxButton50×40 = 실제 콘텐츠289×40이다. 바깥 행은1360×40 Fill이며 남는 왼쪽 공간은 정렬로 확보한다.
- Table / Contents 높이는 현재 `표540 +16 +도구20 +16 +변경40 +16 +Pagination36 =684`다. 요소가 비노출되면 빈 래퍼와 불필요한 gap도 남기지 않고 재계산한다.

#### Amount의 복합 수치 표시

- 원본은 `총 건수 1/10건` 형태로 표시한다. 이는 **같은 표 요약 안에서 현재 수치와 전체 수치를 함께 보여줄 수 있는 별도 패턴**이며, 해당 수치의 업무 의미·선택 상태 연동은 기획으로 확정한다.
- Amount 내부 Left↔Right gap4, Right의 숫자 묶음↔단위 gap2다. 숫자 묶음은 첫 수치와 `/전체 수치`를 gap2로 결합한다.
- 수치1과10은 Pretendard SemiBold17/24, 슬래시와 일반 문구는 KBFG Text로 확인했다. 밑줄 노드는 숨김 상태이므로 기본 표시로 켜지 않는다.
- 이 Amount 구조를 P09의 탭 카운트에 적용하지 않는다. **Tab 건수는 기존 확정 규칙대로 `입출금 5`처럼 공백 한 칸으로 같은 라벨에 기재한다.**

#### Grid Table과 열 너비

- 실제 Grid는 8열/11행(헤더1+데이터10), row gap0/column gap0, padding0, 가로 Fill·세로 Hug다.
- 열 순서: 선택 / 기관명 / 그룹명 / 금융기관명 / 계좌번호 / 출금등록·해제 / 휴대폰 번호 / 작성한 내용 노출.
- 첫 열80, 둘째 열120을 기준으로 확보하고 나머지6열은 동등한 Fill이다. 전체1360에서 남은1160을 나누어 각 약193.333이 되며, 이 소수 폭을 고정하지 않는다.
- 트랙은 `[HUG, HUG, FLEX, FLEX, FLEX, FLEX, FLEX, FLEX]`다. 자식 Header/Cell의 Fixed·Fill과 트랙 sizing을 구별한다. 표준 열 정책은 P06, 퍼블리싱 col width 적용 원칙은 P14를 따른다.

#### Pagination / Basic

```text
Pagination / Basic                  H / CENTER·CENTER / gap 32
├─ hStack                           H / gap 8
│  ├─ IconButton                    처음 / 24
│  └─ IconButton                    이전 / 24
├─ SlotArea                         H / gap 0 / 현재 폭360
│  └─ Item / Pagination × N          각36×36
└─ hStack                           H / gap 8
   ├─ IconButton                    다음 / 24
   └─ IconButton                    마지막 / 24
```

- 실제 Pagination / Basic은 `variant=default`, 폭 Fill·높이 Hug36, padding0, 가로·세로 CENTER다.
- 좌우 이동 버튼 묶음과 페이지 번호 묶음 사이 gap은 **32 (`spacing/5xl`)**. 각 이동 버튼 묶음은 24+8+24=56, 페이지 번호10개 묶음은360이므로 내부 전체 폭은 `56+32+360+32+56=536`이다. 이를 전체1360 행 가운데 배치한다.
- 각 Item / Pagination은 Fixed36×36, padding 상하8/좌우2, 항목 사이 gap0이다.
- 원본은 페이지1=active, 페이지2=hover, 나머지 enabled이고 처음·이전 버튼은 disabled=true다. 회색 hover 배경을 현재 페이지 표시로 오인하지 않으며 실제 페이지 상태와 hover/disabled를 구분한다. 예시10페이지·현재1을 전역 고정하지 않는다.
- 직전 콘텐츠와 Pagination 사이16은 바깥 Table / Contents의 gap이며, Pagination 내부32와 중복하거나 교환하지 않는다.

#### 상위 BODY 문맥

- 원본 BODY 폭1440, 상하 padding48/좌우40, Container 상호 gap48이다. Container1은 Title / Page, Container2는 Infobox / FullWidth, Container3은 위 목록 구성이다.
- 상위 StepIndicator / Horizontal은 visible=false다. 이를 필수 노출 요소로 추가하지 않는다. 이번 지정 목록 안에는 별도 최하단 CTA가 없다.
- Infobox / FullWidth는 실제 인스턴스, padding 상하20/좌우24다. 내부 복수 TextList의 반복 간격은 기존 사용자 확정 gap4 규칙을 따른다.

| 실제 컴포넌트 | variant | component key |
|---|---|---|
| Tab | 1depth/extendable=true | `53915edb5ada4215a859be5fca8d36a7e113c881` |
| BoxButton | secondary/small | `b20b82eee273f930c668788109e73de668023c03` |
| InputField | 기본 상태 | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |
| TextButton | primary/small | `95687195c8b0873f0e13393cf059964ecfde2604` |
| Pagination / Basic | default | `13fdebbc05101067ac4c6cad5d74f38fd6c3af7f` |
| Item / Pagination | active | `2cd1237baa5132e02aa1fcd57156a97b9f1c7114` |
| Item / Pagination | hover | `56da6187ca9837d43304a4f1e259396d2ac4cdb7` |
| Item / Pagination | enabled | `8e136e3edc6db2a3ed136fa6d8334971dd866ae5` |

기존 라이브러리 인스턴스·토큰을 재사용하고 최신 발행 상태를 확인한다.


### P17. 테이블 하단 더보기 버튼

#### 배치와 간격

- **Table 바로 아래에 더보기를 배치할 때 Table↔더보기 Button Area 사이 gap은 16 (`spacing/xl`)**이다.
- **TextButton Group / TextButton Group 다음에 더보기가 올 때도 해당 도구 행↔더보기 Button Area 사이 gap은 16 (`spacing/xl`)**이다.
- 표·도구·더보기 영역은 같은 세로 Auto Layout에서 순서대로 배치한다. 도구 행이 있으면 `Table → gap16 → 도구 행 → gap16 → 더보기`, 없으면 `Table → gap16 → 더보기`다. 숨긴 도구 행이나 빈 래퍼 때문에 간격을 이중으로 남기지 않는다.

```text
Table / Contents                     V / Fill W·Hug H / gap 16
├─ Table                             실제 Grid
├─ TextButton Group / TextButton Group   필요한 화면에서 표시
│  ├─ TextButton Group               왼쪽 도구
│  └─ TextButton Group               오른쪽 도구
└─ Button Area                       H / CENTER·CENTER / Fill W·Hug H
   └─ BoxButton                      secondary / small / 120×40
      ├─ line-plus                   16×16
      └─ Label                       더보기
```

#### 더보기 컴포넌트 스펙

| 요소 | 확인값 | 적용 |
|---|---|---|
| Button Area | 원본1360×40, H, Fill W·Hug H, padding0 | 가로·세로 CENTER로 버튼을 가운데 배치 |
| BoxButton | `variant=secondary, size=small` | 실제 컴포넌트 인스턴스 사용 |
| 버튼 크기 | **폭120 고정 / 높이40 Hug** | 부모 폭 전체를 채우는 버튼으로 바꾸지 않음 |
| 버튼 padding | 상하2 / 좌우8 | `spacing/2xs` / `spacing/md` |
| 버튼 radius | 6 | `radius/2xs` |
| 선행 아이콘 | `line-plus`, 16×16 | 실제 아이콘 인스턴스 유지 |
| Label 래퍼 padding | 좌우4 / 상하0 | `spacing/xs` |
| 문구 | `더보기`, KBFG Text Bold14/20 | 기존 라벨 스타일 유지 |

- 원본 Button Area 자체의 itemSpacing 속성도16이지만 직접 자식은 버튼 하나다. **Table/도구 행과 더보기 사이의 외부 간격16은 부모 세로 Auto Layout에서 적용**한다. Button Area에 top padding16을 추가하여 중복하지 않는다.
- 버튼 내부 icon↔Label 프레임의 gap은0이고 Label 좌측 padding4가 아이콘과 텍스트 사이 여백을 만든다. 이를 임의 gap으로 중복 추가하지 않는다.
- 현재 버튼의 hover/disabled/pressed는 모두false다. 실제 사용 가능 여부는 데이터 로딩·기획 조건에 맞는 컴포넌트 상태로 설정한다. 로딩·마지막 페이지의 별도 동작은 이 정적 예시에서 확정하지 않는다.
- 더보기는 테이블의 추가 조회 도구다. 최하단 주요 CTA의 large 버튼 규격이나 일괄 변경용 `이동` 버튼으로 대체하지 않는다. Pagination과의 사용 관계는 해당 화면 기획을 따른다.
- Button Area 정렬로 중앙에 배치하며 원본 x=620을 하드코딩하지 않는다. 부모 가용 폭에 맞춰 Fill과 CENTER 정렬을 유지한다.

| 실제 컴포넌트 | 원본 variant | component key |
|---|---|---|
| BoxButton | secondary/small | `b20b82eee273f930c668788109e73de668023c03` |
| line-plus | 아이콘 | `e865b061c0a706790e5089dd730538349600c3e7` |

원본 구조와 버튼 스펙을 조회해 기록했다. 인스턴스를 Detach하지 않으며 화면 링크는 저장하지 않는다.


### P18. 고객정보 수정 확인: 기획 박스의 표 변환과 추가 본인 인증

#### 적용 범위와 기획 매칭

- 두 영역으로 분할 제공된 고객정보 수정 확인 기획은 **한 화면의 연속 본문**으로 조립한다. 분할 표시용 GNB, “다음에 이어서/이전에 이어서”, 기획 설명·주석은 실제 화면 콘텐츠에 포함하지 않는다.
- 확인한 완성 화면의 컴포넌트·계층·간격을 아래에 기록한다. 신규 제작 시 기획의 문구·마스킹·선택 상태·인증 조건을 유지하면서 이 패턴을 재사용한다. 화면 URL과 개인별 예시 데이터는 저장하지 않는다.

| 와이어프레임의 역할 | 완성 화면의 매칭 | 적용 |
|---|---|---|
| 페이지 확인 질문 | Title / Page | 좌측 정렬, 일반 UI 서체 KBFG Text Bold 26 |
| 전화번호 변경 관련 안내 2개 | Infobox / FullWidth → Contents → Slot-Contents → TextList Group | 제목 없이 안내만 노출, bullet/size14/depth1, 항목 gap4 |
| 기본·자택·직장·안내수단을 함께 담은 큰 박스 | Title / Table × 4 | 바깥 그림자 박스를 복제하지 않고 각 제목과 실제 Grid 표로 분리 |
| 라벨과 입력 완료 값 | Table / Header + Table / Cell | 라벨 좌측 열, 값 우측 열, 읽기 전용 표현 |
| 전화 수신여부 3항목 | Table / Cell 내부 CheckBox 그룹 | medium, disabled=true로 결과 표시, 선택 상태는 기획 데이터로 설정 |
| 추가 본인 인증 영역 | Title / Contents → Card Group / Button Area | 제목, 인증 선택 카드 2개, 인증 받기 버튼 |
| ARS 인증·휴대폰 본인확인 선택 박스 | Card / Surface / outline·select variant | 카드 선택 상태와 실제 radio Affix 상태를 일치시킴 |
| 인증서 관련 하단 설명 | Infobox / FullWidth | 제목·정보 아이콘·본문 TextList Group·제목행 우측 TextButton |
| 이전·확인 | Button Area → BoxButton × 2 | 가운데 정렬, 동작 상태는 인증 진행 조건에 따라 적용 |

#### 영역별 필수 변환 규칙

아래 세 가지 매핑은 본 고객정보 확인 화면 및 같은 역할의 후속 화면을 제작할 때 적용하는 규칙이다. 와이어프레임의 바깥 박스 모양보다 정보의 역할을 기준으로 해당 조합을 선택한다.

1. **데이터 노출 영역 → Title / Contents 안의 Title / Table 반복**
   - 기본정보·자택정보·직장정보·고객관리 안내수단을 각각 독립적인 제목과 Grid Table로 구성한다. 데이터 영역 전체는 V/gap48이며, 각 제목↔표는 gap20이다.
   - 라벨은 Table / Header, 값은 Table / Cell로 대응한다. 라벨180 fixed + 값 Fill의 2열 트랙과 row HUG를 사용하며, 마스킹·주소 줄바꿈·수신여부 결과를 보존한다.
   - 결과 표시용 CheckBox도 Table / Cell 안에 배치한다. 입력 화면과 확인 화면의 역할을 구분하여 확인 값은 읽기 전용으로 제공한다.

2. **추가 본인 인증 영역 → Title / Contents + Card Group / Button Area**
   - 와이어프레임의 추가 인증 전체 card는 제목과 인증 선택 영역을 묶는 구성으로 변환한다. 이 전체 영역에 바깥 Card / Surface를 추가하지 않는다.
   - 제목 아래 gap20으로 Card Group / Button Area를 배치한다. 내부는 Card Group(H/gap12) 다음 gap24로 가운데 인증 받기 BoxButton을 배치한다.
   - 인증 방식별로 실제 Card / Surface의 outline·select variant를 사용한다. 카드 안은 원본 Slot → Body → Groups 및 우측 radio Affix를 유지하고, 제목은 Group-A, 설명은 Group-C의 역할에 맞춰 넣는다.
   - 선택된 카드의 select=true와 radio checked=true를 일치시킨다. 두 카드는 가용 폭을 나누는 Fill, 높이는 Hug로 대응한다.

3. **인증서 안내 영역 → Infobox / FullWidth**
   - 안내 제목·정보 아이콘·자세히보기는 Title Area에, 안내 항목은 Contents → Slot-Contents → TextList Group에 배치한다.
   - Title Area는 제목 Fill + Button Area Hug 구조이며 자세히보기 TextButton은 우측에 둔다. 와이어프레임에서 링크가 안내문 아래에 있더라도 이 패턴에서는 제목행 우측으로 매핑한다.
   - 자세히보기는 실제 primary/small TextButton과 우측 chevron을 사용한다. 안내 항목은 bullet/size14/depth1 TextList이며 반복 항목 간 gap4다.
   - 세부 간격·variant·열 너비는 아래 확인값을 따른다. 기존 화면에서 같은 역할의 조합을 재사용할 때도 이 필수 구조와 컴포넌트 연결을 유지한다.

#### 본문 계층과 간격

```text
## BODY                                1440 fixed / H / gap32 / padding48 40
├─ Container 1                         LNB 316 fixed
└─ Container 2                         Fill W(현재1012) / Hug H / V gap48
   ├─ Title / Page
   ├─ Infobox / Contents               V gap48
   │  ├─ Infobox / FullWidth           전화번호 변경 안내
   │  ├─ Title / Contents              V gap48
   │  │  ├─ Title / Table              기본정보 / V gap20
   │  │  ├─ Title / Table              자택정보 / V gap20
   │  │  ├─ Title / Table              직장정보 / V gap20
   │  │  └─ Title / Table              고객관리 안내수단 / V gap20
   │  ├─ Title / Contents              추가 본인 인증 / V gap20
   │  │  ├─ 제목
   │  │  └─ Card Group / Button Area   V gap24
   │  │     ├─ Card Group              H gap12 / 카드 각각 Fill W
   │  │     └─ Button Area             H / 가운데 / 인증 받기
   │  └─ Infobox / FullWidth           인증서 안내 + 제목행 우측 자세히보기
   └─ Button Area                      H / gap12 / 가운데 / 이전·확인
```

- 위 트리의 각 Title / Table은 **제목 + Table**이다. 본문 내 큰 블록은 gap48, 같은 제목과 콘텐츠는 gap20, 인증 카드 그룹↔인증 받기는 gap24다. 부모별 gap을 자식 padding에 중복 적용하지 않는다.
- 완성 화면의 섹션 제목은 실제 **Title / Headline, KBFG Text Bold20/28**로 확인됐다. 이 기록은 이 확인 화면의 컴포넌트 매칭이며, 기존 **Title / Section을 사용하는 경우의 18 Bold 규칙을 20으로 변경하지 않는다.**
- 화면 root1920 fixed·높이 Hug, BODY1440, LNB316, 메인 Fill의 기존 공통 규칙을 따른다. 헤더·LNB·푸터는 같은 채널·업무의 검증된 화면을 재사용하고 해당 메뉴·경로·상태를 맞춘다.

#### 읽기 전용 Grid 테이블

- 4개 표 모두 Table이라는 실제 Grid Auto Layout, Fill W·Hug H, row/column gap0이다. **이 확인 화면의 열은 라벨180 fixed + 값 FLEX1**이며 전체1012에서 값은832다. 다른 패턴의 라벨200/240을 이 화면에 일괄 적용하지 않는다.
- 행 구성: 기본정보(휴대폰번호·이메일주소) 2행, 자택정보(주소·전화번호) 2행, 직장정보(주소·직장명·부서명·전화번호) 4행, 고객관리 안내수단(SMS·이메일·우편물·전화 수신여부) 4행.
- Header는 variant=default/onlyNumber=false, Cell은 variant=last/onlyNumber=false이며 네이티브 인스턴스를 유지한다. Header·Cell padding은 상하12/좌우16이다.
- 일반 한 줄 행45, 주소 두 줄 행65, CheckBox 행49는 확인된 콘텐츠의 실측이다. 행 트랙은 HUG이며 실제 줄바꿈·서체·컨트롤 높이에 맞게 재계산한다.
- 전화 수신여부는 자택·직장·휴대폰을 한 행에 배치하고 disabled 상태로 표시한다. 확인된 상태는 자택·직장 checked, 휴대폰 unchecked이며 신규 화면에서는 실제 데이터로 교체한다.
- 숫자 위주 전화번호는 Pretendard, 일반 라벨·주소·이메일 등은 KBFG Text를 사용한다. 표시용 마스킹은 유지하고 확인 단계의 값을 입력 필드로 바꾸지 않는다.

#### 인증 선택 카드: outline·select

- **인증 수단 선택은 basic 카드에 임의 라디오를 추가하는 대신 실제 Card / Surface의 variant=select를 사용한다.** 확인된 상태는 type=outline, disabled=false, ARS select=true / 휴대폰 select=false다.
- Card Group gap12, 각 카드 Fill W·Hug H, 카드 padding20이다. 현재 두 카드의 폭501/499와 높이112는 실측이며, 폭을 개별 고정하지 않는다.
- 확인된 select variant의 슬롯 구성은 아래와 같다. basic variant의 Slot 구조와 구별하고, **선택한 variant의 원본 슬롯 계층을 보존하는 P11 규칙**을 적용한다.

```text
Card / Surface                         outline / variant=select
└─ Slot                                V / gap16 / padding0
   └─ Body                             H / gap12 / Fill W·Hug H
      ├─ Groups                        V / gap8 / Fill W
      │  ├─ Group                      V / gap0
      │  │  └─ Card / Body / Group-A    인증 방식 제목
      │  └─ Group                      V / gap0
      │     └─ Card / Body / Group-C    인증 방식 설명
      └─ Card / Header / Affix          radio / 24×24 / 우측
```

- 제목은 KBFG Text Bold16/24, 설명은 KBFG Text Light14/20이며 두 그룹 gap8이다. ARS와 휴대폰 설명은 각각 필요한 줄바꿈에 대응한다.
- 위 select variant는 실제 우측 radio가 Body의 Groups 다음에 있는 구조다. **basic variant의 독립 Header / Affix를 강제로 추가하거나 원본에 없는 빈 Header/Footer를 추가하지 않는다.** 우측 배치와 원본 계층을 함께 유지한다.
- 선택 상태는 테두리의 select와 radio checked를 함께 맞추며 비선택 카드를 선택 테두리로 복제하지 않는다.
- 인증 받기: BoxButton secondary/medium, 현재154×48, 전체 Button Area 내 가운데. 카드 그룹 아래 gap24를 적용한다.

#### 인증서 안내와 CTA

- 인증서 안내 Infobox / FullWidth는 padding 상하20/좌우24, root gap12다. Title Area는 H/gap16/CENTER이며 **Title은 Fill, Button Area는 Hug/우측**이다.
- 자세히보기는 **Title Area → Button Area → TextButton**에 배치한다. 본문 Slot의 마지막 항목으로 넣지 않는다. 확인된 TextButton은 primary/small, suffix=우측 chevron, 현재80×20이다.
- Contents → Slot-Contents 안에는 TextList Group(V/gap4)과 bullet/size14/depth1 TextList 2개를 넣는다. Slot의 원본 gap8·padding1은 그룹 내부 gap4와 별개로 보존한다.
- 최하단 Button Area gap12·가운데 정렬. 확인된 완성 화면은 이전=secondary/large, 확인=primary/large, 각각154×56이다. 이 조합은 본 확인 화면의 상태이며 다른 화면의 CTA variant를 일괄 변경하지 않는다.
- **기획에서는 확인 버튼이 인증 전 disabled로 표시됐지만, 완성 화면은 enabled로 확인됐다.** 인증 전·후 동작 조건은 원본 기획을 우선하고, 완성 화면의 enabled 상태를 인증 전 기본값으로 복제하지 않는다.

| 재사용 컴포넌트 | 확인한 key |
|---|---|
| Title / Page / align=left | `366007b354df25708d9dce4a7788c2b44e30dba3` |
| Title / Headline / align=left | `bf50f457ca5583c356608499f2a479e58248073a` |
| Table / Header / default | `ba105a8f29acb712e5c5aa6a3cb2015de330f392` |
| Table / Cell / last | `1b5a0ae0fefd157325271672a78224db2575f047` |
| Card / Surface / outline·select / selected | `a5f70cdf55449a4d162b3b75ab601d64d70d377f` |
| Card / Surface / outline·select / unselected | `acb06b75e4ddf3e5eb5bc332e2b53992baaf638a` |
| Card / Header / Affix / radio | `fd387ba8b08cad4c8101ac8b7d2e8a3742f89f23` |
| Infobox / FullWidth | `5fb7ce75dbc07c0aeca6e8cd5bfb876c0d0f7892` |
| TextButton / primary·small | `95687195c8b0873f0e13393cf059964ecfde2604` |
| BoxButton / secondary·medium | `5886824ec2647b1ba57dbf06a4f86605080586fe` |
| BoxButton / secondary·large | `09684c7d693d1049e961daf2bd7e53c3ef59319b` |
| BoxButton / primary·large | `d206f834d8d80e5bd6ab306b8033f3c0e5214bc5` |

같은 기획 역할·variant·상태의 검증된 영역은 기존 완성 화면에서 재사용할 수 있다. 복제 후 문구·값·선택 상태만 기획에 맞게 교체하고 컴포넌트 연결·서체·토큰·원본 Slot 구조를 유지한다.


### P19. 조회 조건·결과 분리, 헤더 정렬과 표 하단 도구 버튼

#### 조회 조건과 결과 사이 간격

- **조회 조건 묶음(입력 Table + 조회 버튼)과 결과 Table / Contents 묶음 사이 간격은 48 (`spacing/7xl`)**이다. 조회 버튼까지 포함한 조건 영역의 끝에서 결과 표 영역의 시작까지 적용한다.
- 탭과 조회 조건 사이의 기존 gap20을 보존하면서, 조회 조건과 결과를 별도 V / gap48 부모로 묶는다. 탭·조건·결과가 같은 부모에 있다고 모든 간격을 48로 일괄 변경하지 않는다.
- 표↔하단 TextButton 도구 행 및 도구 행↔Pagination의 기존 gap16은 유지한다. 48은 조회 조건과 결과 두 업무 영역의 경계다.

#### Table / Header 왼쪽 정렬

- **Table / Header의 콘텐츠 alignment는 align left**로 적용한다. Header 내부 가로 정렬 primary MIN, Slot의 가로 정렬도 MIN, 텍스트는 LEFT를 사용한다. 세로는 CENTER로 맞춘다.
- 조회 조건의 라벨 Header와 목록의 열 Header에 적용하며 실제 네이티브 Header 인스턴스·Slot·padding을 유지한다. Cell의 숫자·본문 정렬까지 이 규칙으로 일괄 변경하지 않는다.

#### 표 하단 도구의 기능별 아이콘과 유형

- 표 하단의 필터·검색·편집·저장·인쇄는 실제 **TextButton primary/small**을 사용한다. prefix 아이콘16 + gap2 + 라벨로 구성하고, 버튼 고유 높이20과 native 구조를 유지한다.
- 확인한 조합은 underline=false, hasPrefix=true, hasSuffix=false다. 링크 이동용 우측 chevron이나 기본 placeholder ICON으로 대체하지 않는다.
- 필요한 기능만 노출한다. 기능과 문구를 유지하면서 아래 아이콘을 실제 INSTANCE_SWAP으로 설정한다.

| 용도 | TextButton 문구 예시 | prefix 아이콘 | 확인한 component key |
|---|---|---|---|
| 필터 | 필터 | line-filter | `7360bb8bf02274021e611a0f6acc980f8f90d093` |
| 목록 검색 | 검색 | line-magnify | `de5f3d1db0a102ef283f155a34eaf622fb63ef70` |
| 목록 편집 | 편집 | line-edit | `5ac99b4e634e90bbb406233d2db202a2f79957cf` |
| 텍스트 파일 다운로드 | txt. 저장 | line-arrowDown | `e5ae378155391e2649a13a1df7bc77650984cd08` |
| 엑셀 다운로드 | 엑셀 저장 / 엑셀 파일 저장 | line-arrowDown | `e5ae378155391e2649a13a1df7bc77650984cd08` |
| 인쇄 | 인쇄 | line-print | `888e4c8f0187f5fdab8711f9717cd588c4d8b9e3` |

- TextButton primary/small key는 `95687195c8b0873f0e13393cf059964ecfde2604`다. **인쇄 prefix는 실제 line-print(key `888e4c8f0187f5fdab8711f9717cd588c4d8b9e3`)16×16을 사용한다.** 이전 임시 Icon/placeholder 기록은 폐기하고 이 수정값을 우선한다. hasPrefix=true, hasSuffix=false, underline=false와 아이콘↔라벨 gap2를 유지한다.
- 좌측에는 필터·검색·편집, 우측에는 다운로드·인쇄를 배치할 수 있다. 양쪽 묶음은 H / SPACE_BETWEEN, 각 버튼 묶음 내부 gap16을 사용한다. 한쪽만 존재하면 해당 기능에 맞는 좌측·우측 정렬을 적용한다.
- **단일 TextButton만 담은 사용자 정의 배치 래퍼는 TextButton으로 명명한다.** 복수 버튼을 실제로 묶을 때 TextButton Group을 사용하며, 전체 폭 래퍼의 Fill은 정렬용이고 실제 버튼은 Hug를 유지한다.
- 위 규칙은 P01/P16의 표 하단 도구 패턴에 공통 적용한다. 사용자 참조 화면 링크는 기록하지 않는다.


### P20. 파일 업로드 전·후 팝업

#### 범위와 공통 구조

- 파일 선택 전과 파일명이 표시되는 후 상태는 같은 Popup의 상태 변화다. 후 예시는 파일 선택·첨부 표시 상태이며 서버 전송 성공·등록 완료를 뜻하지 않는다.
- **파일 업로드 팝업은 폭640 fixed·높이 Hug**를 사용한다. P07의 일반1200/짧은 안내400과 구별되는 업무별 예외다. 바깥 프레임1440×850이나 그림자를 포함한 캡처 크기는 팝업 규격이 아니다.
- 실제 Popup 인스턴스와 Item / Header → Slot → Item / Footer 계층·토큰 연결을 유지하고 Detach하지 않는다.

```text
Popup                                 640 fixed / Hug H / V gap0
│                                     padding 위0·우0·아래24·좌0 / radius24
├─ Item / Header                      H gap16 / padding16 24 / 높이64
│  ├─ Title                           Fill / 상하 padding4 / 제목
│  └─ Container                       Hug / 상하 padding4
│     └─ IconButton                   primary / 24 / line-xMark
├─ Slot                               V gap32 / padding 위12·우24·아래32·좌24
│  ├─ Container 1                     Fill W·Hug H
│  │  └─ Infobox / FullWidth           제목 없음 / padding20 24
│  │     └─ Contents
│  │        └─ Slot-Contents
│  │           └─ TextList Group       V gap4 / bullet14 × N
│  └─ 파일 행                          H gap8 / MIN·CENTER / Fill W·Hug H
│     ├─ InputField                   Fill W / 높이40 / Title·Footer 숨김
│     └─ BoxButton                    파일첨부 / secondary·small / line-link
└─ Item / Footer                      H CENTER·CENTER / 좌우 padding24
   └─ ButtonGroup                     count=multi / size=medium / Hug
      └─ Slot-Button                  H gap8
         ├─ BoxButton                 tertiary·medium
         └─ BoxButton                 primary·medium
```

- 원본 전 상태의 파일 행에는 Container 2 래퍼가 있고 후 상태는 Slot 아래 직접 배치되어 있다. 중간 래퍼 유무를 상태별 필수 차이로 만들지 않고 실제 관계와 간격을 유지한다.
- Container 1 gap10, 전 상태 Container 2 gap20은 자식 하나라 시각 간격을 만들지 않는다. 안내↔파일 행은 Slot의 gap32다.

#### 크기·간격과 안내 구성

| 영역/관계 | 값 |
|---|---|
| Popup | 폭640 / 현재 높이370 / radius24 |
| Header | 높이64 / 상하16·좌우24 / 제목↔닫기 gap16 |
| Body Slot | 위12·우24·아래32·좌24 / gap32 |
| 본문 가용 폭 | 592 |
| Infobox / FullWidth | 상하20·좌우24 / root gap12 |
| Contents / Slot-Contents | gap8 / Slot padding1 |
| TextList 반복 | **gap4**, 원본8보다 기존 사용자 공통 규칙 우선 |
| 안내 ↔ 파일 행 | **32** |
| 입력 ↔ 파일첨부 | **8** |
| InputField | 현재493 Fill × 높이40 |
| 파일첨부 | 현재91 Hug × 높이40 |
| Footer | 높이48 / 좌우24 / 중앙 |
| Footer 버튼 | 각각136×48 실측 / 사이8 / 그룹280×48 |
| Popup 하단 padding | 24 |

- 안내는 실제 Infobox / FullWidth의 제목·보조 액션을 숨기고 본문만 사용한다. TextList / Unordered는 bullet/size14/depth1, KBFG Text Light14/20이다. 단일 안내만 있는 업무는 2.2의 일반 Text 규칙을 따른다.
- 안내 역할은 허용 파일 형식, 1회 등록 최대 건수, 재첨부 시 파일 교체다. 예시의 엑셀·최대500건은 해당 입금계좌 업무 조건이며 다른 업로드 업무의 전역 제한값으로 사용하지 않는다.
- 원본 안내118 = 상20 + Slot78 + 하20, Slot78 = padding2 + 항목20×3 + gap8×2다. 신규 gap4를 적용하면 안내110, 같은 내용의 Popup362로 계산될 수 있다. **현재 높이370/안내118을 고정하지 않고 줄바꿈·항목 수에 따라 Hug로 재계산한다.**
- 원본 Popup370 = Header64 + Slot234 + Footer48 + 하단24다. Slot234 = 위12 + 안내118 + gap32 + 파일행40 + 아래32다. Body 아래32와 Popup 아래24를 중복·혼동하지 않는다.
- 표면·그림자는 P07 원본 Popup의 radius24 및 토큰 바인딩을 재사용한다.

#### 파일 선택 전·후 조합

| 구분 | 선택 전 | 선택 후 |
|---|---|---|
| InputField entered | false | true |
| hasTitle / hasFooter | 모두 false | 모두 false |
| 표시 | 파일을 선택해주세요 | 파일명과 확장자 |
| 하위 Item / Input 관찰값 | default / _entered=false | giro / _entered=true |
| 내부 삭제 | 없음 | Item / FilledStyle → Item / Affix → 삭제 BoxButton |
| 파일첨부 | secondary/small + line-link prefix16 | 동일, 재첨부 가능 |

- 파일명 문자열만 교체하지 않고 외부 InputField와 하위 입력의 entered 상태를 함께 맞춘다.
- 선택 후 원본은 giro variant를 파일명+인라인 삭제 조합으로 사용했다. 검증된 구성을 재사용하되, 이름을 근거로 지로 업무 필드를 추가하거나 모든 업로드를 이 variant로 일반화하지 않는다.
- 선택 후 Item / FilledStyle은 H/gap8, padding 위4·우6·아래4·좌12다. 파일명은 남는 폭을 채우고 우측 Affix 안에 삭제 버튼을 둔다.
- **삭제는 tertiary/xsmall, 현재38×28**이다. 별도 외부 버튼이나 임의 X 아이콘으로 대체하지 않는다. 파일첨부는 secondary/small, 선행 line-link16, 라벨 “파일첨부”다.
- 팝업 제목은 KBFG Text Bold16/24, placeholder는 Bold14/20, 파일명은 네이티브 입력의 Pretendard SemiBold15/20, 삭제는 KBFG Text Bold12/17, 파일첨부는 Bold14/20이다. 파일명 관찰값을 일반 본문 서체 규칙으로 확대하지 않는다.
- 하단 CTA 원본 라벨은 모두 “버튼명”이다. 실제 문구는 기획으로 교체한다. 두 상태 모두 disabled=false로 관찰됐으므로 선택 전 비활성화·삭제 후 상태·전송 성공·오류·파일 용량 제한 등은 별도 기획을 따른다.

#### 재사용 component key

| 자산 | key |
|---|---|
| Popup / type=layer, vatiant=default | `58f575d37a8d4d83a30238c8f75b152d4e42db93` |
| Item / Header / default | `2cbf7cb8b3527095493ddec2903fcfe47ac00798` |
| Infobox / FullWidth | `5fb7ce75dbc07c0aeca6e8cd5bfb876c0d0f7892` |
| TextList / Unordered / bullet14 | `5e484496e22e7e84c91c23bddfe11d1b4a13f35b` |
| InputField / entered=false | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |
| InputField / entered=true | `f689ed1a91c3666eab721996119a0b3540668190` |
| Item / Input / giro·entered | `f12e65f0af902e8112c603b42960953cd4454688` |
| Item / FilledStyle / 선택 후 | `75034d4dac6795e71c13629bf812908d00f04e0d` |
| Item / Affix / 인라인 버튼 | `4504dc1a167fb36cf14715944889020172fae77b` |
| 삭제 BoxButton / tertiary·xsmall | `7c76cd19c1f5948110684820f9fdecaf97eab59c` |
| 파일첨부 BoxButton / secondary·small | `b20b82eee273f930c668788109e73de668023c03` |
| line-link | `e9470956c21f03edbb3c874f3f1abb1d4da82c60` |
| Item / Footer / buttonGroup | `e20c54e3621cf093f53c6a565a37c5811b583839` |
| ButtonGroup / multi·medium | `8923faa9126db7ef087595a2d123151588618ff6` |
| Footer tertiary·medium | `a03fad70eb160b79085f5496a27bc25f9685054b` |
| Footer primary·medium | `c4ab4c1ce45fb8f3c1975cf3a624c6f05b561767` |

원본 계층·서체와 전·후 화면 캡처를 대조했다. 원본 팝업은 변경하지 않았으며 참조 링크는 기록하지 않는다.


### P21. 상단 가입 프로세스 안내와 선택적 준비물 체크 목록

#### 용도와 컴포넌트 선택

- 가입·등록 전에 전체 진행 순서를 상단에 설명할 때 실제 **ProgressStep + Item / Infomation** 조합을 사용한다. 단계 번호, 단계명, 필요한 설명과 보조 액션을 함께 보여주는 안내 패턴이다.
- 제목 옆에서 현재 진행 단계를 간결하게 표시하는 P03의 StepIndicator / Horizontal, BODY 우측의 StepIndicator / Vertical과 구별한다. 서로 역할이 다른 컴포넌트를 일괄 치환하지 않는다.
- 필요하면 아래에 Title / Group + status-circleCheck 아이콘 목록으로 준비물·사전 확인 안내를 추가한다. 이 하단 박스는 선택 사항이며, 프로세스 표시만 필요한 화면에 빈 준비물 박스를 남기지 않는다.
- 실제 컴포넌트·슬롯과 디자인 토큰 연결을 보존하고 Detach하지 않는다. 업무별 단계 수·순서·문구를 기획에 맞게 교체하며 원본5단계를 필수로 고정하지 않는다.

#### 조합 구조

```text
프로세스 안내 영역                    V / Fill W·Hug H / gap32 / padding12 0
├─ ProgressStep                      사용자 정의 래퍼 / padding32 / Fill W·Hug H
│  └─ ProgressStep                   실제 인스턴스 / align=center
│     └─ Slot                        H gap0 / Fill W·Hug H
│        ├─ Item / Infomation        align=left / position=start / variant=number
│        ├─ Item / Infomation        동일 구성 × N
│        └─ Item / Infomation        마지막 position=end
└─ 준비물 안내 박스                   선택적 / padding32 / radius12 / 회색 표면
   └─ 제목 / 체크 목록 묶음            V gap12 / Fill W·Hug H
      ├─ Title / Group               align=left / 제목
      └─ status-circleCheck / Contents  V gap8
         └─ status-circleCheck / Text × N
            ├─ status-circleCheck    실제 아이콘16×16
            └─ Text                  일반 텍스트 래퍼 / Fill W·Hug H
```

- 전체 영역은 padding 상하12·좌우0, V/gap32, Fill W·Hug H다. 원본 폭1360·높이422는 현재 콘텐츠 실측이며 화면 가용 폭에 맞춘다.
- 외부 영역의 회색 fill은 바인딩돼 있어도 visible=false로 확인됐다. 배경을 임의로 켜지 않는다. ProgressStep 래퍼도 fills=[]이며 padding32만 적용된다.
- ProgressStep 래퍼의 gap20은 직접 자식 인스턴스 하나여서 현재 시각 간격을 만들지 않는다. 단계 간 실제 gap은 Slot의0이며 단계 폭은 Fill로 분배한다.
- 원본 래퍼1360에서 padding32×2를 제외한 ProgressStep 폭은1296, 5개 항목은 각각259.2다. 이 소수 폭을 고정하지 않고 동일 Fill을 사용한다.
- ProgressStep 인스턴스의 align=center와 내부 Item의 align=left가 함께 사용됐다. 상위 prop 이름만 보고 단계 설명까지 가운데 정렬하지 않는다.

#### 각 단계 항목의 내부 구조

```text
Item / Infomation                    V gap16 / Fill W·Hug H
├─ item+line                         H gap8 / 우측 padding16 / CENTER
│  ├─ Item / ProgressStep            variant=number / 32×32
│  └─ rightLine                      Fill W / 높이1
│     └─ Divider / Horizontal        secondary / thickness=1px
└─ vStack                            V gap6 / 우측 padding8
   ├─ stepName                       단계명 / Fill W·Hug H
   ├─ Slot-contents                  선택적 설명
   │  └─ Item / Slot                 실제 설명 인스턴스
   └─ Button Area                    선택적 / 위 padding4
      └─ TextButton                  primary/xsmall / 우측 chevron
```

| 항목/관계 | 규격 |
|---|---|
| 번호 원형 | 32×32 |
| 번호 ↔ 우측 연결선 | gap8 / 연결선은 남은 폭 Fill |
| 번호·연결선 행 ↔ 설명 묶음 | 16 |
| 단계명·설명·버튼 영역의 기본 간격 | vStack gap6 |
| 버튼 영역 추가 상단 padding | 4 |
| 단계명 | KBFG Text Bold18/25 |
| 설명 | KBFG Text Medium14/20 |
| 번호 | Pretendard SemiBold15/20 |
| 보조 TextButton | primary/xsmall, 라벨 KBFG Text Medium12/17, 아이콘·문구 gap2 |

- 마지막 단계는 position=end를 사용해 후행 연결선이 없는 실제 variant를 선택한다. 선을 임의 삭제하거나 마지막에도 start variant를 반복하지 않는다.
- 원본 항목126 = 번호행32 + gap16 + vStack78이다. vStack78 = 제목25 + gap6 + 설명20 + gap6 + 버튼영역21이며, 버튼영역21 = 위4 + TextButton17이다. 설명·버튼이 숨겨지거나 줄바꿈되면 Hug로 다시 계산한다.
- 항목의 실제 표시 속성을 사용한다: hasStepName#3346:4, hasSubText#4564:278, hasButton#3346:0. 불필요한 설명·버튼은 해당 prop으로 비노출하고 빈 높이·가짜 placeholder를 남기지 않는다.
- 원본의 “프로세스 내용 필요 시 사용”, “버튼명”은 템플릿 문구다. 실제 안내·액션으로 교체하거나 불필요하면 숨긴다. 정적 예시의 번호 색상을 현재 단계·완료 상태의 의미로 임의 해석하지 않는다.

#### 준비물·사전 안내 체크 목록

- 프로세스 래퍼와 하단 준비물 박스 간격은 **32**다. 준비물 박스 padding32, radius12, fill은 surface/neutral/tertiary-muted, strokes=[]다. 이 사용 패턴의 실측 표면을 일반 Text Box 기본 스타일 변경으로 확대하지 않는다.
- 제목은 실제 **Title / Group / align=left**, KBFG Text Bold16/24다. 제목↔체크 목록은 **12**이며 Title / Section으로 임의 교체하지 않는다.
- 목록 전체는 V/gap**8**, 각 행은 H/gap**4**, primary MIN / counter CENTER다. 실제 status-circleCheck16×16 다음에 Fill W·Hug H의 Text 래퍼를 둔다. 일반 안내문은 KBFG Text Light14/20이다.
- 체크 아이콘은 정보를 강조하는 정적 아이콘이며 CheckBox 동의 컨트롤이 아니다. TextList / Unordered의 bullet 마커로 바꾸거나 동의 체크 상태를 추가하지 않는다.
- 이 아이콘+Text 행의 세로 gap8은 해당 아이콘 목록의 규격이다. 원본3행은20×3 +8×2 =76이며 항목 수·줄바꿈에 따라 Hug로 계산한다.
- 원본 박스176 = 위32 + [제목24 + gap12 + 목록76] + 아래32다. 전체422 = 위12 + 프로세스190 + gap32 + 박스176 + 아래12이며, 프로세스190 = 위32 + 항목126 + 아래32다. 이 전체 높이를 고정하지 않는다.
- 준비물 문구와 개수는 실제 기획을 따른다. 예시에 남은 다른 업무 안내 문구를 가입 준비물의 기본 내용으로 복사하지 않는다.

#### 확인한 재사용 자산

| 자산 | component key |
|---|---|
| ProgressStep / align=center | `5bc9c95cc0b4906f44ebdf25875a18daff8930c3` |
| Item / Infomation / left·start·number | `5f02d9a1f43d6ef479cc5c6f36b3414e1b5f9a20` |
| Item / Infomation / left·end·number | `c62727408533955d60d88e88526f3ec8f752161c` |
| Item / ProgressStep / number | `72a7e48dd96459e737a0f31ba87bb3fa4e69d49e` |
| Divider / Horizontal / secondary·1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |
| 설명 Item / Slot | `41fd06c2198774ea9632479c4e156bc392076f8f` |
| TextButton / primary·xsmall | `41f394db9c0e71436d947931142d78add5404364` |
| Title / Group / left | `99d19cfa876f2805be637934f717ffd2763720ca` |
| status-circleCheck | `e9020e86e5b488d8d972d0b7a1f33acf22611daf` |

레이어·문구·서체·간격과 실제 화면을 대조했다. 참조 원본은 수정하지 않았으며 화면 링크는 기록하지 않는다.


### P22. 링크 포함 콘텐츠 박스: Card / Surface 전환과 padding32

#### 사용자 확정 적용 원칙

- **박스 안에 상세 이동·가입하기 등 링크/버튼이 있으면 실제 Card / Surface 인스턴스로 구성한다.** Data Block이나 Text Box로 표현된 기획·예시도 내부에 동작이 있으면 Card / Surface로 전환한다.
- **Card / Surface의 기본 padding이20으로 들어오더라도 사방32로 변경한다.** spacing/5xl(32) 토큰을 상하좌우에 바인딩한다. 이는 사용자가 허용한 원본값 override이며, 원본20을 그대로 유지하지 않는다.
- **Data Block과 Text Box도 사방 padding32**를 적용한다. 동작이 없는 데이터·안내 박스는 기존 분류를 유지하되, 박스 내부에 링크를 추가하면 Card / Surface로 전환한다. 박스 외부 형제 Button Area만 존재하는 경우는 기존 분류 원칙을 따른다.
- 이 규칙은 일반 콘텐츠 박스의 기준이다. P11 Body/Footer 별도 padding 카드의 외부0, P18 인증 선택 카드의20 등 명시적 업무 패턴을 일괄32로 바꾸지 않는다.
- 실제 Card / Surface의 variant·Slot·Header/Body/Footer·Affix 계층은 P11에 따라 유지한다. **padding32 보정과 슬롯 계층 보존을 함께 적용**하며, Detach나 외곽 사각형 FRAME만으로 대체하지 않는다.
- 확인한 원본은 Card 인스턴스가 아닌 Box FRAME이다. 신규 제작 때는 최신 KBDS의 적절한 outline Card / Surface를 선택해 원본 슬롯에 콘텐츠 역할을 매핑한다. 원본 Box가 Card였던 것처럼 key를 임의 부여하지 않는다.

#### 링크·준비물·주의문을 담는 카드 조합

```text
Card Group                            2열 Grid / 열 간격24 / Fill W·Hug H
└─ Card / Surface × N                  실제 인스턴스 / padding32 / Fill W
   └─ 원본 Slot                       선택한 variant의 계층 보존
      └─ 본문 콘텐츠 묶음              V gap32 / padding0 / Fill W·Hug H
         ├─ 아이콘 / 링크 묶음          V gap12
         │  ├─ 업무 아이콘 영역         56×56
         │  └─ TextButton              primary/large + 우측 chevron24
         └─ 준비물 / 주의문 묶음        V gap12 / padding 위32·우0·아래8·좌0
            ├─ Title / Group           align=left / 준비물 제목
            └─ 목록 / 주의문 묶음       V gap12
               ├─ 체크 아이콘 목록     V gap8
               │  └─ 아이콘 / Text 행  H gap4 / status-circleCheck16 + 본문
               ├─ Divider / Horizontal  secondary / 1px
               └─ TextList / Unordered  star / size12 / depth1
```

- 위 트리는 카드 콘텐츠의 역할별 배치다. 원본 카드 variant에 없는 Header·Footer·Affix를 강제로 추가하거나 원본 슬롯을 단일 임의 래퍼로 교체하지 않는다.
- 바깥은 실제 Grid 2열, 각 열이 같은 가중치의 Fill을 사용한다. 원본 폭1360에서 gap24를 제외해 각668이다. 좌측 Hug·우측 Fill로 같은 행 높이를 맞춘 구조를 확인했으며, 콘텐츠가 긴 카드 기준으로 행 높이를 맞춘다.
- **이 2열 가입 선택 패턴의 열 간격24는 일반 카드 반복 gap12의 명시적 패턴 예외**다. 668폭과 현재391높이를 다른 화면에 고정하지 않는다.
- 원본은 흰색 fill, radius12, 1px outline, strokesIncludedInLayout=true다. 신규 Card는 대응하는 실제 outline variant의 표면·라운드·테두리 토큰을 유지하고 padding만 사용자 확정32로 보정한다. 테두리1을 별도 padding으로 중복 추가하지 않는다.
- 원본 외곽668, padding32×2, 레이아웃 포함 테두리1×2로 내부602가 관찰됐다. 실제 Card의 테두리 포함 방식에 따라 내부 폭을 계산하고602를 강제 고정하지 않는다.

#### 내부 간격과 위계

| 관계/영역 | 값 |
|---|---|
| Card / Surface·Data Block·Text Box 기본 padding | **사방32**, Card 원본20은 override |
| 이 패턴의 카드 열 간격 | **24** |
| 상단 아이콘 | 56×56 영역 |
| 아이콘 ↔ 링크 제목 | **12** |
| 상단 아이콘/링크 묶음 ↔ 하단 콘텐츠 묶음 | 부모 V gap **32** |
| 하단 준비물 묶음 padding | 위32 / 우0 / 아래8 / 좌0 |
| 준비물 제목 ↔ 목록/주의문 묶음 | **12** |
| 체크 목록 ↔ Divider ↔ star 주의문 | 각각 **12** |
| 체크 목록의 행 사이 | **8** |
| 체크 아이콘 ↔ 본문 | **4** / 아이콘16×16 |

- 원본의 부모 gap32와 하단 묶음 top padding32는 **각기 다른 속성**으로 함께 존재한다. 따라서 링크 제목의 끝과 준비물 제목 사이 실제 빈 간격은64다. 동일해 보인다는 이유로 둘 중 하나를 제거하지 않는다.
- 링크는 실제 TextButton primary/large, 라벨 KBFG Text Bold22/31, suffix=우측 line-chevron-right24, prefix=false, underline=false다. 라벨↔아이콘 gap2를 유지한다. 카드 전체 클릭 여부는 별도 기획을 따르며 내부 링크 존재만으로 전체 클릭 동작을 만들지 않는다.
- 준비물 제목은 Title / Group, KBFG Text Bold16/24다. 체크 본문은 KBFG Text Light14/20이며 일반 Text를 실제 status-circleCheck16 인스턴스와 H/gap4로 조합한다.
- 원본 체크 행은 TextList / Unordered라는 FRAME 이름을 쓰지만 실제 TextList 인스턴스가 아니다. 신규 제작은 P21의 status-circleCheck / Text, status-circleCheck / Contents 등 역할별 구조를 따른다. 이 아이콘 목록은 P21의 간격 규칙을 따른다.
- 하단 주의문은 실제 TextList / Unordered의 star/size12/depth1, KBFG Text Light12/17을 사용한다. 일반 bullet14나 체크 아이콘으로 바꾸지 않는다. 원본 높이17 고정은 줄바꿈 시 잘릴 수 있으므로 새 문구의 높이는 Hug로 계산한다.
- 원본 업무 아이콘에 있는 dummy 표기와 다른 업무의 준비물 문구는 템플릿 내용이다. 실제 기획에 맞는 검증된 아이콘·문구로 교체하고 dummy 텍스트를 완성 화면에 남기지 않는다.
- 원본 상단99 = 아이콘56 + gap12 + 링크31, 하단194 = top32 + 제목24 + gap12 + [목록76 +12 +선1 +12 +주의17] + bottom8이다. 내부325 = 상단99 + gap32 + 하단194, 카드391 = 내부325 + padding64 + 포함 테두리2다. 이 높이는 내용에 따라 재계산한다.

#### 재사용 자산

| 자산 | component key |
|---|---|
| TextButton / primary·large | `40636a4670dba28b4c3c126689c13c2ce7c3b80d` |
| line-chevron-right | `c583635d46aec2de5f463e4e4551034b4da5a7c5` |
| Title / Group / left | `99d19cfa876f2805be637934f717ffd2763720ca` |
| status-circleCheck | `e9020e86e5b488d8d972d0b7a1f33acf22611daf` |
| Divider / Horizontal / secondary·1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |
| TextList / Unordered / star·12·depth1 | `e437d68fb6da9daedafa27c4814efc94866b67e0` |

원본 구조·서체·실제 화면을 대조했다. 이 기록은 향후 제작 규칙이며 참조 원본은 수정하지 않고 화면 링크도 저장하지 않는다.


### P23. 설문 질문과 확인·동의 문항의 선택형 카드 패턴

#### 사용자 확정 제작 원칙

- 설문 형식의 문항은 질문·보조 설명·답변을 하나의 독립 박스로 묶고 세로 반복한다. **선택 컨트롤을 포함하므로 각 박스는 실제 Card / Surface 인스턴스**로 구성한다. Question/Consent FRAME만으로 외형을 복제하거나 Data Block·Text Box로 분류하지 않는다.
- **카드 사방 padding32**를 적용한다. 라이브러리 초기 padding20은 P22 사용자 확정 규칙대로32로 변경한다. 원본 일부 동의 박스의 bottom20은 관찰값이며 신규 Card의 기본32를20으로 줄이지 않는다.
- 실제 Card의 원본 Slot·Body·Groups 등 계층을 유지하고 해당 역할에 질문/설명/컨트롤을 배치한다. Detach하지 않으며 원본 슬롯을 임의 단일 래퍼로 교체하지 않는다.
- 답변 버튼이나 동의 체크가 선택되는 구조다. 기획에 카드 전체 선택이 없는 한 별도 card select 상태·radio Affix·전체 클릭 동작을 추가하지 않는다. **답변용 SelectButton과 Card / Surface의 select variant는 서로 다른 개념**이다.
- 확인한 원본 Question과 Consent는 FRAME이며 Card / Surface로 이미 구현된 상태가 아니다. 신규 제작 때 실제 KBDS outline Card를 선택한다. 미확인 Card key를 원본에서 확인한 것처럼 기록하지 않는다.

#### 전체 반복과 문항 종류

```text
Question Group                       V gap12 / Fill W·Hug H / padding0
├─ Card / Surface                    설문 문항 / padding32
│  └─ 원본 Slot 구조
│     └─ 질문 / 답변 콘텐츠            V gap20 / Fill W·Hug H
│        ├─ Title / Section           align=left
│        │  └─ Slot                   V gap8
│        │     ├─ 질문 제목
│        │     └─ Item / Label        description-14 / 선택적 설명
│        └─ SelectButton              type=word / variant=single
│           └─ slot                   H gap6
│              └─ Item / Word / Single × N
└─ Card / Surface                    확인·동의 문항 / padding32
   └─ 원본 Slot 구조
      └─ 확인 / 동의 콘텐츠            V gap16 / Fill W·Hug H
         ├─ Title / Section           제목 + 선택적 description-14
         ├─ Divider / Horizontal      secondary / 1px
         └─ ConsentFinal              variant=plain / 1개
            또는 ConsentFinal Group  V gap0 / 복수
```

- 원본 반복 폭1012, 문항 외부 gap**12**다. Card / Surface는 가로 Fill·세로 Hug이며 현재 화면에서는 padding32×2를 제외한 내용 폭948이다. 1012/948을 모든 화면에 고정하지 않는다.
- 원본은 설문3개·동의4개가 섞인7개 문항이다. 개수와 순서는 예시이며 기획에 따라 조합한다.
- **Question Group gap12는 P15의 ConsentGroup 상호 gap20과 별개**다. 본 설문·확인 카드 반복에 적용하고 다른 약관 그룹 간격을12로 일괄 변경하지 않는다.
- 제목은 실제 Title / Section, 사용자 공통 스펙 Title/xl∙18∙Bold(KBFG Text Bold18/25)를 사용한다. 질문↔보조 설명은 Slot gap**8**, 설명은 Item / Label description-14, KBFG Text Light14/20이다.
- 원본 제목 Slot이 Hug인 경우에도 긴 질문·설명은 카드 가용 폭 안에서 줄바꿈하고 세로 Hug로 계산한다. 제목/보조 설명의 원본 높이25/20이나 Slot53을 고정하지 않는다.
- 설문 답변·확인 동의 패턴은 입력/데이터를 표로 만드는 일반 규칙의 역할별 예외다. 예/아니요 문항을 임의 Table 행으로 변환하지 않는다.

#### 설문 답변 SelectButton

- 질문·설명 전체 Title / Section 다음 **gap20**으로 실제 SelectButton을 배치한다. SelectButton은 type=word, variant=single, Fill W·Hug H이며 내부 slot은 H/gap**6**, MIN/CENTER다.
- 각 선택지는 실제 Item / Word / Single, Hug W·Hug H, 높이40, padding 위2·우12·아래2·좌16, radius6을 유지한다. 라벨은 KBFG Text Bold14/20이다.
- 원본은 “네” 비선택45폭, “아니요” 선택90폭이다. 폭 차이는 라벨과 선택 체크 아이콘을 포함한 Hug 결과이므로 버튼 폭을45/90으로 고정하거나 양쪽을 강제 Fill로 늘리지 않는다.
- selected=true 항목은 실제 선택 variant와 line-checkMark-bold20을 사용한다. 색·테두리만 변경하거나 별도 체크 아이콘을 수동으로 덧붙이지 않는다.
- 선택지는 단일선택 의미를 유지한다. 원본에서 “아니요”가 선택돼 있어도 실제 초기 답변·선택 상태·활성 조건은 기획 데이터로 적용한다. 원본 문구를 근거로 답변의 업무 효과를 새로 만들지 않는다.
- 원본 설문 카드177 = padding64 + Title53 + gap20 + SelectButton40이다. 실제 Card의 테두리 계산·텍스트 줄바꿈에 따라 높이를 Hug로 다시 계산한다.

#### 확인·동의 카드

- **Title / Section → Divider → ConsentFinal** 순서이며 각 형제 gap은**16**이다. Divider는 실제 secondary/1px 인스턴스로 카드 안 내용 폭을 채운다.
- 설명이 없는 문항은 제목만 유지하고 빈 설명 Slot 높이를 남기지 않는다. 제목과 본문에 다른 업무의 예시 문구가 섞여 있으면 기획의 실제 문구로 교체한다.
- 동의는 실제 **ConsentFinal variant=plain**을 사용한다. P15 최종 동의용 muted variant를 이 흰색 카드 내부에 중복 적용하지 않는다.
- ConsentFinal 내부 Container는 상하 padding4·좌우0, Item / Consent 1d는 상하12·좌우0, Prefix24 + gap8 + Label Fill이다. 라벨은 KBFG Text Bold16/24이며 한 줄 현재56높이, 두 줄80높이 등 콘텐츠에 따라 Hug로 늘어난다.
- 복수 동의는 ConsentFinal Group(V/gap**0**) 안에 실제 ConsentFinal들을 반복한다. 각 컴포넌트 자체 padding으로 간격을 확보하므로 임의 gap12/20을 추가하지 않는다.
- 동의 아래 상세 설명이 필요하면 같은 항목의 세로 묶음 안에 TextList 래퍼를 두고 **왼쪽 padding32**로 동의 라벨 시작선(체크24 + gap8)에 맞춘다. ConsentFinal↔바로 아래 설명 래퍼의 gap은0이다.
- 상세 설명은 실제 TextList / Unordered의 **dash/size14/depth1**, KBFG Text Light14/20을 사용한다. 동의 항목에 붙는 복수 dash는 `TextList Group`으로 묶고 항목 간격 4px을 적용한다.
- 원본 동의 카드 일부 padding 위32·우32·아래20·좌32, 다른 카드는 사방32로 관찰됐다. 신규 Card 제작은 사용자 확정 사방32를 적용하므로 원본194/214/246/330 높이를 고정하지 않는다.
- 체크 상태, 필수·선택 여부, 동의가 진행에 미치는 영향은 기획을 따른다. 예시의 법률·한도·상품 조건·문구를 다른 업무의 기본값으로 재사용하지 않는다.

#### 확인한 재사용 자산

| 자산 | component key |
|---|---|
| Title / Section / left | `3f4d2d1fdde69c122f754927d46b0b2aacb2948e` |
| Item / Label / section | `aa47c7184504e3f335ceb35219e8165762ea682c` |
| Item / Label / description-14 | `a7351a40309e2e4e9f616ca8c86867e9a7e0eebe` |
| SelectButton / word·single | `7b6e4a769ba3ff3401fbc04068873ddcf5128dbd` |
| Item / Word / Single / selected=false | `0aa745072fcb556409dd4d354a11afd582006a62` |
| Item / Word / Single / selected=true | `403764ddf4f1684762dfba5f7ff303f6c811f3dc` |
| line-checkMark-bold | `f3ed1e8d7e0286362be3334bf8a06c82aaa926ac` |
| Divider / Horizontal / secondary·1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |
| ConsentFinal / plain | `ed8ff12cbe279b93e2e49c4dccce51472844bd1b` |
| Item / Consent / 1d | `ebac2930b3bb7662d3b37ef88d01213c7785aa81` |
| TextList / Unordered / dash·14·depth1 | `4cdd6bf4ad8ea8f9b7fecaf98d814f28214a1479` |

원본의 계층·선택 상태·서체·간격과 실제 캡처를 대조했다. 원본은 수정하지 않았으며 참조 화면 링크는 저장하지 않는다.


### P24. 출금계좌 Select·가입기간·SegmentedControl 입력과 표 하단 보조 링크

#### 공통 적용

- 아래 조합은 실제 Grid Table의 값 Cell → Slot-Content 안에 배치한다. Header는 라벨180 fixed, 값 열은 FLEX1, row HUG, row/column gap0인 원본을 확인했다. 전체1360에서 Cell1180은 실측이며 다른 화면에서는 가용 폭을 채운다.
- Table / Header·Cell padding은 상하12·좌우16, Cell은 좌측·세로 중앙 정렬이다. 셀 높이65/121/113은 현재40/96/88 콘텐츠와 padding·선의 결과이며 고정하지 않는다.
- InputField는 실제 인스턴스를 사용하고 hasTitle#9060:7=false, hasFooter#6511:42=false로 셀 라벨과 중복되는 제목·하단 안내를 숨긴다. 별도 안내가 필요한 업무는 기획에 따라 노출한다.
- 원본의 외부 Table 래퍼와 내부 Table Grid 이름은 관찰값이다. 신규 제작에서는 실제 Grid 프레임을 Table로 명명하고 바깥 조합 래퍼와 구별한다.

#### 1. 출금계좌 선택형 InputField

```text
Table / Cell                          Fill W·Hug H / padding12 16
└─ Slot-Content                       Hug W·Hug H
   └─ InputField                      폭400 fixed / 높이40 / entered=true
      └─ Item / Input                 variant=select-default / _entered=true
         └─ Item / FilledStyle        variant=account / entered=true
            ├─ 계좌 정보 묶음          은행 아이콘·은행명·구분선·계좌번호
            └─ Item / Affix           icon / line-chevron-down
```

- **출금계좌를 Select로 표시할 때 select-default 입력 안에 account FilledStyle을 사용한다.** 일반 텍스트 Select 하나에 은행명·계좌번호를 붙인 문자열로 단순화하지 않는다.
- 계좌 입력 폭400 fixed·높이40이며 남는 셀 폭 전체로 무조건 늘리지 않는다. 계좌 정보와 우측 드롭다운 Affix를 실제 원본 계층으로 보존한다.
- FilledStyle은 H/gap8, padding 위4·우12·아래4·좌12다. 은행 아이콘, 은행명, 세로 구분선, 계좌번호와 chevron을 유지한다.
- 원본 은행명은 KBFG Text Medium14, 계좌번호 라벨은 KBFG Text Bold14로 관찰됐다. 신규 숫자 전용 계좌번호 표시는 기존 공통 Pretendard 규칙을 우선 적용하며 은행명은 KBFG Text를 유지한다.
- 외부 InputField entered와 내부 _entered·account entered 상태를 실제 값에 맞춘다. 특정 은행·계좌번호를 기본 데이터로 고정하지 않는다.

#### 2. 가입기간: 빠른 개월 선택 + 직접 입력

```text
Table / Cell
└─ Slot-Content
   └─ 기간 입력 묶음                  V gap16 / Hug W·Hug H
      ├─ BoxButton Group              H gap4 / Hug
      │  └─ BoxButton × N             secondary/small / 높이40
      └─ InputField                   폭400 fixed / 높이40
         └─ Item / Input              variant=amount
            └─ Item / FilledStyle     variant=basic-unittext
               ├─ 직접 입력 라벨/값
               └─ unittext            개월
```

- 이 패턴은 달력 날짜 범위가 아닌 **기간 수치(개월) 입력**이다. CalendarPicker·시작일/종료일 입력으로 대체하지 않는다.
- 원본 버튼은6개월/12개월/24개월/36개월, 각각 Hug 폭58/67/67/67, 높이40이며 버튼 사이 gap**4**다. 기간 목록과 허용 범위는 기획을 따르고 이 네 값을 전역 기본값으로 강제하지 않는다.
- **빠른 선택 버튼 그룹↔직접 입력은16**이다. 그룹271폭, 아래 입력400폭이므로 전체 묶음 폭400·높이96(40+16+40)으로 확인됐다.
- 직접 입력은 실제 amount 입력의 basic-unittext 구성으로 단위 “개월”을 우측에 표시한다. 원본 placeholder는 “가입기간 직접 입력”이며 내부 텍스트는 오른쪽 정렬 계열의 네이티브 구성을 유지한다.
- 원본은 외부 InputField entered=true/Item / Input _entered=true지만 FilledStyle entered=false 및 placeholder가 표시된 상태다. 이 상태 불일치를 복제 규칙으로 삼지 않는다. 신규 제작은 실제 입력값 유무에 맞게 외부·내부 상태를 일치시킨다.
- BoxButton 선택이 입력값을 갱신하는 방식, 입력 제한·검증·기본값은 기획에 따라 적용한다.

#### 3. SegmentedControl + 연락처 입력

```text
Table / Cell
└─ Slot-Content                       V gap8 / Hug W·Hug H
   ├─ SegmentedControl               size=medium / disabled=false / 높이40
   │  └─ Slot                        H gap0
   │     ├─ Item / Medium            position=left / 이메일 / selected=true
   │     └─ Item / Medium            position=right / SMS / selected=false
   └─ InputField                     폭500 fixed / 높이40 / entered=false
      └─ Item / Input                variant=email / H gap8
         ├─ filed1                   폭300 / H gap4
         │  ├─ Item / FilledStyle    이메일 로컬 부분
         │  ├─ At                    @
         │  └─ Item / FilledStyle    도메인 선택 / chevron-down
         └─ Item / FilledStyle       남은192 Fill / 도메인 직접입력
```

- **이 셀 내부 조합의 SegmentedControl↔InputField 간격은8**이다. P13의 출금계좌 SegmentedControl / Contents gap16과 구별한다. 상위 조합의 역할이 같지 않으므로 P13의16을 일괄 덮어쓰지 않는다.
- 원본 SegmentedControl은192×40, 항목은 각각96 Hug, 내부 gap0이다. selected·position·disabled는 실제 Item variant로 표현하고 수작업 테두리로 재현하지 않는다.
- 이메일 입력 전체500 = 로컬/도메인 묶음300 + gap8 + 직접입력192다. filed1 내부 gap4, 외부 입력행 gap8을 서로 구별한다.
- 원본에서 도메인 선택과 별도 직접입력 필드가 함께 노출된다. 특정 도메인 선택 시 직접입력 표시를 바꾸는 조건 및 SMS 선택 시 입력 구성은 정적 예시만으로 확정하지 않고 기획을 따른다.
- 입력값 없이 보이는 “텍스트영역”, “직접입력”은 예시 placeholder다. 실제 placeholder·값으로 교체하고 모든 입력을 같은 텍스트로 고정하지 않는다.
- 콘텐츠88 = SegmentedControl40 + gap8 + InputField40이며 셀113은 이 내용의 결과다. 숨김·줄바꿈·검증 안내 추가 시 Hug로 재계산한다.

#### 4. 표 다음의 보조 이동 TextButton

```text
제목 / 표 / 보조 링크 묶음             V gap20 / Fill W·Hug H
├─ Title / Headline                   실제 원본 제목 컴포넌트
├─ Table                             실제 Grid
└─ TextButton                        primary/small / 좌측 정렬
   ├─ Label
   └─ line-chevron-right             suffix16
```

- 제목↔Table 및 **Table↔보조 이동 TextButton은 각각20**이다. 텍스트·아이콘 gap2, 라벨 KBFG Text Medium14/20, 버튼 높이20이다.
- 실제 TextButton primary/small을 사용하고 hasPrefix=false, hasSuffix=true, suffix=우측 chevron16, underline=false 구성을 유지한다. 원본은 버튼 인스턴스 자체 Fill W, primary MIN / counter CENTER로 좌측에 콘텐츠를 배치한다.
- 원본 제목은 Title / Headline Bold20/28, 표 내부에는 SelectButton word/single이 들어 있다. 제목·표·버튼의 현재 높이28+20+65+20+20=153은 실측이며 문구·행 수에 따라 Hug로 계산한다.
- **이 보조 이동 링크 gap20은 P19의 저장·인쇄 도구 행 gap16, P17의 더보기 gap16과 구별한다.** 아래로 향하는 다운로드 아이콘이나 BoxButton 더보기 유형을 보조 이동 링크에 적용하지 않는다.
- 제목 “타이틀입니다”, 라벨 “레이블명”, 링크 “텍스트버튼”은 기획 문구로 교체한다. 단일 액션을 여러 버튼 그룹으로 늘리지 않는다.

#### 재사용 자산

| 자산 | component key |
|---|---|
| InputField / entered=true | `f689ed1a91c3666eab721996119a0b3540668190` |
| InputField / entered=false | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |
| Item / Input / select-default·entered | `f8bed42a8ed0d1e4e4f0634209a7babd6f3e5cf4` |
| Item / FilledStyle / account·entered | `1e7694d804539d1e341c6c7bfb0aa4c2f040e266` |
| BoxButton / secondary·small | `b20b82eee273f930c668788109e73de668023c03` |
| Item / Input / amount·entered | `37f87b24570c9f551aabdd03fafd56df1fac43ad` |
| Item / FilledStyle / basic-unittext·empty | `8078fce8f5b08945848f5693638edc3955cf4ca0` |
| SegmentedControl / medium | `0913c191bc17e51c03c037c519dcc4149ac4ac23` |
| Item / Medium / left·selected | `218a71973ac5b1d4b695e4788e1497ef069b1918` |
| Item / Medium / right·unselected | `e30d31349bfb0fb6adbb2ef75b3105bd93fb8af1` |
| Item / Input / email·empty | `c2325fc6a61d51fc09e3395d91a1f1db2a2845d5` |
| TextButton / primary·small | `95687195c8b0873f0e13393cf059964ecfde2604` |
| line-chevron-right | `c583635d46aec2de5f463e4e4551034b4da5a7c5` |

원본의 구조·상태·간격과 네 영역의 실제 캡처를 대조했다. 원본은 변경하지 않았으며 화면 링크는 기록하지 않는다.


### P25. 명확한 행 라벨이 없는 입력 — 제목·설명과 Container

- **구조·제목 매핑·폭 및 최신 표면·간격·서체 기준은 3.0.4다.** 입력별 제목이 있는 폼은 3.0.4의 2열 Grid를 적용한다. 이 패턴의 라벨 없는 입력은 기획에 따라 단일 열로 구성한다.

#### 적용 조건과 판단

- 데이터 조회·입력은 기본적으로 Table을 사용한다. 다만 **입력별 라벨·항목명이 기획에 명확하게 제시되지 않아 라벨/값 2열을 구성하기 어려운 입력 묶음**은 이 패턴으로 구성한다.
- 상위 섹션의 제목이나 안내 설명은 있어도 입력 자체에 대응하는 행 제목이 없을 수 있다. 테이블을 만들기 위해 임의의 Header 라벨을 발명하거나 섹션 제목을 중복해 넣지 않는다.
- 기본형은 `Container > Padding > Slot` 안에 `Title / Section`과 설명을 먼저 두고, 그 아래에 입력과 빠른 선택 버튼을 배치한다. 집중형은 3.0.4의 외부 제목 구조를 적용한다.
- 실제 `Container` 인스턴스의 사방 padding32·radius12와 내부 `Border`의 1px 변수를 사용한다.

#### 구조와 컴포넌트 조합

```text
Padding > Slot                       KBDS Container 내부 / V gap24 / Fill W·Hug H
├─ Title                             V / Fill W·Hug H / padding0
│  └─ Title / Section                실제 인스턴스 / 슬롯 내부 gap8
└─ InputField Group               V gap24 / Hug W·Hug H
   └─ InputField / BoxButton Group  H gap8 / Fixed W500 / MIN·MAX(아래 정렬)
      ├─ InputField               Fill W / 높이40
      │  └─ Item / Input          amount
      │     └─ Item / FilledStyle  basic-unittext
      │        ├─ 입력값 / placeholder
      │        └─ unittext        개월
      └─ BoxButton Group          H gap4 / Hug W·Hug H
         └─ BoxButton × N         secondary/small / 높이40
```

- `Title / Section` 인스턴스를 감싼 `Title`은 Box 안에서 입력 그룹 앞에 둔다. **제목·설명 묶음과 입력 그룹 사이의 간격은 24px**이다.
- 섹션 제목과 설명은 3.0.4의 KBFG Text Bold18/25·Light14/20을 적용한다. `Title / Section` 슬롯의 제목과 설명 간격은 8px이다.
- 입력은 InputField와 네이티브 amount → basic-unittext 조합을 사용한다. Title·Footer는 숨김(hasTitle=false, hasFooter=false) 상태이며 단위 “개월”은 입력 내부 우측의 unittext를 유지한다.
- 입력+빠른 선택 버튼 그룹의 **조합 전체 폭500 고정**, 입력은 Fill, 버튼 그룹은 Hug이며 Box 전체 Fill과 구별한다. 직접 입력과 빠른 선택은 같은 가로 행에 두고 사이 gap**8**, 아래쪽 정렬(counter MAX)한다. Title을 노출하는 다른 변형에서도 컨트롤 하단을 맞춘다.
- 빠른 선택은 실제 BoxButton secondary/small, H gap**4**, 높이40, 각 버튼 폭Hug다. 원본6/12/24/36개월과 버튼58/67/67/67폭은 현재 문구의 결과이며 기간 옵션·허용 범위는 기획을 따른다.
- 원본 입력 행400 +8 +271 =679는 과거 실측이다. 신규 제작은 전체500 = 입력 Fill +gap8 +버튼 그룹 Hug로 구성한다. 전체 InputField Group은 Hug이며 Box의 남는 오른쪽 공간을 채우도록 임의로 버튼을 확대하지 않는다.
- P25에서 여러 빠른 선택 입력 조합을 묶을 때는 `InputField Group`에 V gap24를 적용한다. 원본은 자식 가로행 하나여서 추가 시각 간격이 없다. 단일 필드만 구성하는 다른 화면은 기존 단일 항목 래퍼 명명 규칙도 함께 따른다.

#### 간격·크기와 적응

| 관계/영역 | 값 |
|---|---|
| 섹션 제목 ↔ 설명 | 8 |
| Box 내부 제목·설명 묶음 ↔ 입력 그룹 | **24** |
| Container 내부 Padding | **32 사방** |
| InputField Group | V gap24 / Hug |
| 입력 ↔ 버튼 그룹 | **8** / 아래 정렬 |
| 빠른 선택 버튼 상호 | **4** |
| InputField | Fill W ×40 |
| 가로 입력 행 | 전체500 fixed ×40 |
| 전체 섹션 | 원본1012×190 / Fill W·Hug H |

- 과거 원본 제목·설명64와 전체190은 이전 서체·gap20에서 관찰한 결과다. 신규 제작에서는 최신 서체와 gap24에 따라 Hug로 다시 계산한다. Container의 내부 Border는 콘텐츠 padding32 계산과 분리한다.
- 과거 원본 프레임의 표면은 관찰 기록이다. 신규 제작은 3.0.4의 `Surface`·`Border` 설정을 따른다.
- 전체 섹션·Box의 폭과 높이는 과거 실측값으로 고정하지 않는다. Box 안의 개별 입력 행에는 3.0.4의 전체500 기준을 적용한다. 긴 제목·설명은 가용 폭에서 줄바꿈하고 Hug로 증가시킨다. Box 폭이 좁아질 때 컨트롤을 잘라내지 않고 가용 폭·기획에 맞게 입력 행을 재배치한다.
- 원본 InputField/Item / Input은 entered=true지만 내부 FilledStyle은 entered=false로 placeholder가 보인다. 이 불일치를 고정 템플릿으로 복제하지 않고 실제 입력값 유무에 맞게 상태를 일치시킨다.
- “타이틀입니다”는 실제 제목으로 교체한다. “가입기간은 가입 후 변경할 수 없어요” 등의 업무 조건은 해당 기획에 있을 때만 사용한다. placeholder는 “가입기간 직접 입력”, 단위는 “개월”이지만 다른 입력 목적에서는 해당 값·단위로 교체한다.
- P24의 기간 패턴은 Table 셀 안에서 **버튼 위→gap16→입력 아래**다. 본 패턴은 Container의 Slot 안에서 **입력 왼쪽→gap8→버튼 오른쪽**이다. 입력 목적이 비슷해도 부모 구성·순서·간격을 혼합하지 않는다.

#### 재사용 자산

| 자산 | component key |
|---|---|
| InputField / entered | `f689ed1a91c3666eab721996119a0b3540668190` |
| Item / Input / amount·entered | `37f87b24570c9f551aabdd03fafd56df1fac43ad` |
| Item / FilledStyle / basic-unittext·empty | `8078fce8f5b08945848f5693638edc3955cf4ca0` |
| BoxButton / secondary·small | `b20b82eee273f930c668788109e73de668023c03` |

원본 계층·컴포넌트·서체·간격과 화면 캡처를 대조했다. 원본은 변경하지 않았으며 참조 화면 링크는 저장하지 않는다.


### P26. 가로 요약형 Data Block: 라벨·데이터 값·단위 열거

#### 적용 범위와 분류

- 총 금액·계좌 수·수수료·성공/실패 건수 등 여러 요약 데이터를 한 박스 안에 가로 열거할 때 이 패턴을 사용한다. **사용자 정의 조합 명칭은 Data Block**이다.
- 정보 조회가 주목적이고 내부 선택·링크 동작이 없는 패턴이므로 Card / Surface로 분류하지 않는다. 내부에 링크·선택 동작이 추가되는 경우는 P22의 Card 전환 기준을 따른다.
- 원본은 SummaryBox → Slot → Item / Surface(solid) → Slot → Item / Content와 Divider의 네이티브 조합이다. 이 자산을 Data Block 래퍼 안에서 재사용할 수 있으며 컴포넌트·슬롯을 유지한다. 실제 SummaryBox 인스턴스 자체를 Detach해 Data Block FRAME으로 바꾸지 않는다.
- 이 패턴은 일반 입력·조회 Table과 구별되는 **상단 요약 수치 영역**이다. 세부 내역 표까지 모두 이 요약 카드로 치환하지 않는다.

#### 구조

```text
Data Block                            사용자 정의 Auto Layout / Fill W·Hug H
└─ SummaryBox                         실제 인스턴스 / Fill W·Hug H
   └─ Slot                            H gap8
      └─ Item / Surface               variant=solid / 회색 표면·무테
         └─ Slot                      H gap32 / Fill W
            ├─ Item / Content         Fill W / 라벨 + 값·단위
            ├─ Divider / Vertical     secondary / 1px / 세로 Fill
            ├─ Item / Content         Fill W
            ├─ Divider / Vertical
            └─ Item / Content …       마지막 뒤 Divider 없음
```

- 원본 SummaryBox의 외부 gap16과 그 바깥 Container의 gap24는 각각 직접 자식 하나라 현재 시각 간격을 만들지 않는다. 실제 데이터↔구분선 간격은 Item / Surface의 Slot gap32다.
- SummaryBox의 Slot gap8도 Surface 하나일 때 데이터 열 간격을 만들지 않는다. 내부 Slot의32와 혼동하지 않는다.
- Item / Content와 Divider를 번갈아 배치한다. 각 데이터 열은 동등한 Fill이며 개별 폭을 실측 소수값으로 고정하지 않는다.
- 원본 전체1360, 좌우 padding32를 제외한1296에서 Divider4×1과 자식 사이 gap8×32를 제외해 5개 데이터 열이 각각207.2로 계산된다. 열 개수·가용 폭에 따라 다시 분배한다.

#### 표면·padding·높이

- **신규 Data Block의 padding은 사용자 확정 사방32**를 적용한다. SummaryBox 조합 재사용 시 실제 표면인 Item / Surface의 padding을32로 보정하고 외부 래퍼에32를 추가해 중복하지 않는다.
- 원본 Surface는 상하20·좌우32, radius12, fill=surface/neutral/tertiary-muted, strokes=[]다. **이 가로 요약형은 회색 무테·radius12의 명시적 패턴**으로 기록하며 일반 Data Block의 아웃라인형 스타일을 중복 적용하지 않는다.
- 원본 전체 높이96 = 상20 + 내부56 + 하20이다. 같은 내부56을 유지하면서 사방32를 적용하면120으로 계산된다. 96이나120을 전역 고정 높이로 쓰지 않는다.
- 원본 내부 Slot은 높이56 fixed, 각 데이터·Divider는 세로 Fill이다. 실제 텍스트가 늘어나는 신규 제작에서는 콘텐츠를 담는 높이를 확보하고 같은 행의 Divider를 Fill로 맞춰 줄바꿈·글꼴을 잘라내지 않는다.
- 반복 수가 바뀌면 마지막 Divider를 제거한다. 항목 수5와 원본 예시 금액·건수는 고정하지 않는다.

#### 항목 내부 위계

```text
Item / Content                        실제 인스턴스 / Fill W
└─ Container                          V gap8 / padding0
   ├─ Top                             라벨 행
   │  └─ subLabel                     KBFG Text Medium14/20
   └─ Bottom                          값·단위 행
      └─ Container                    H gap1
         ├─ mainLabel                 Pretendard SemiBold20/25
         └─ unitLabel                 KBFG Text Medium16/24
```

- 라벨↔값·단위 행 간격은 **8**, 숫자↔단위는 **1**이다. 금액용 다른 Amount 패턴의 gap4를 이 조합에 일괄 적용하지 않는다.
- 숫자는 Pretendard SemiBold20/25, 라벨은 KBFG Text Medium14/20, 단위는 KBFG Text Medium16/24를 사용한다. 숫자·단위를 한 텍스트로 합쳐 숫자 서체 규칙을 잃지 않는다.
- 원본 항목 내부 텍스트 높이53 = 라벨20 + gap8 + 값행25이며 항목 영역56 안에 놓인다. 이 차이를 숨은 gap으로 추가하지 않는다.
- 실패 건수 등 상태 강조 데이터는 해당 상태의 디자인 토큰을 값·단위에 적용한다. 모든 수치를 빨간색으로 통일하거나 성공/실패 의미를 문구만 보고 새로 만들지 않는다.
- 텍스트가 아닌 데이터 분류·표시 단위·마스킹·정렬은 기획을 따른다. 색상·폰트·단위가 서로 다른 수치를 단일 문자열로 평탄화하지 않는다.

#### 확인한 재사용 자산

| 자산 | component key |
|---|---|
| SummaryBox | `ac8b7b22c4ce82ef89da0d169d5e1cb4bb62fe19` |
| Item / Surface / solid | `f5a63d3d0715c038047d7617618f3a634029c74c` |
| Item / Content | `b17cd25a149b8916e9ab99756d87923cc3707e90` |
| Divider / Vertical / secondary·1px | `36f3dfe374b19393f111739f1c8e8f370b4029ab` |
| 인쇄용 line-print(정정) | `888e4c8f0187f5fdab8711f9717cd588c4d8b9e3` |

원본 계층·컴포넌트·간격·서체와 화면 캡처를 대조했다. 참조 원본은 수정하지 않았으며 화면 링크는 저장하지 않는다.


### P27. 중요사항 설명의 텍스트 위계와 필수 이해 확인 카드

#### 텍스트 hierarchy

| 역할 | 컴포넌트·텍스트 | 서체·크기·행간 |
|---|---|---|
| 화면 전체 제목 | Title / Page / left | KBFG Text Bold26/36 |
| 독립 설명 섹션 제목 | Title / Headline / left | KBFG Text Bold20/28 |
| 섹션 안 세부 주제 제목 | Title / Group 또는 원본 group 제목 구성 | KBFG Text Bold16/24 |
| 일반 설명·bullet·dash 목록 | Item / Label description-14, TextList / Unordered | KBFG Text Light14/20 |
| Solid 핵심 안내 | Infobox / Solid medium/info | KBFG Text Medium14/20 |
| 필수 확인 카드 제목 | Title / Section / left | KBFG Text Bold18/25 |
| 확인 카드 서문 | 일반 Text | KBFG Text Medium14/20 |
| 각 확인 질문 | Title / Element | KBFG Text Medium14/20 |
| 네/아니요 답변 | SelectButton word/single | KBFG Text Bold14/20 |

- 역할에 맞는 실제 컴포넌트와 텍스트 스타일을 유지한다. 설명 섹션 Headline20을 Section18로 일괄 치환하거나, 소주제 Group16을 독립 섹션 제목과 같은 크기로 올리지 않는다.
- 질문의 Title / Element14는 P23의 설문 카드 주질문 Title / Section18과 역할이 다르다. 본 패턴에서는 **카드 전체 제목이18, 내부 반복 질문이14**다.
- 일반 설명은 일반 Text 또는 description-14, 항목 목록은 실제 TextList / Unordered로 구분한다. 단순 문단을 임의 bullet 항목으로 바꾸지 않는다.

#### 설명 본문의 구조와 간격

```text
본문                                   V gap48 / Fill W·Hug H
├─ 설명 영역                           V gap48
│  ├─ Title / Page
│  ├─ 설명 섹션                        V gap20
│  │  ├─ Title / Headline
│  │  └─ Infobox / TextList             V gap16
│  │     ├─ Infobox / Solid             medium/info
│  │     └─ TextList Group              bullet14 / V gap4
│  ├─ 설명 섹션                        V gap20
│  │  ├─ Title / Headline
│  │  └─ TextList Group                 bullet14 / V gap8
│  └─ 설명 섹션                        V gap20
│     ├─ Title / Headline
│     └─ Text Group                     V gap16
│        ├─ 소주제 제목 / 일반 설명 묶음 V gap8
│        └─ Title / TextList            V gap12
│           ├─ Title / Group            필요 시 description-14 포함
│           └─ TextList / Unordered     dash14
└─ 확인 / CTA 영역                      V gap48
   ├─ Card / Surface                    필수 이해 확인
   └─ Button Area                       중앙 / ButtonGroup large
```

- 화면 제목과 독립 섹션, 설명 영역과 확인 영역은 gap**48**, 섹션 제목↔본문은**20**이다.
- Solid 안내↔그 아래 목록은**16**, 세부 설명 주제 묶음끼리는**16**, 소주제 제목↔일반 설명은**8**, Title / Group 묶음↔그 아래 dash는**12**다. 서로 다른 부모의 간격을 하나로 평탄화하지 않는다.
- 본문 독립 목록은 항목 간격 8px (`spacing/md`), Infobox에 붙는 보조 안내 목록은 4px (`spacing/xs`)을 적용한다. 한 항목의 줄바꿈은 해당 항목 높이로 계산한다.
- Infobox / Solid는 medium/info, padding 상하12·좌우16, radius12다. 제목·목록 전체를 동일한 회색 박스로 감싸지 않고 강조 안내만 해당 Infobox로 표현한다.
- 문구 강조 색상은 의미에 맞는 원본 토큰을 유지한다. 모든 수치·법률명에 임의로 링크 동작을 추가하지 않는다.
- 제목 “타이틀입니다” 등은 실제 기획 제목으로 교체한다. 법률·상품 조건·권리 설명은 예시 문구를 새로운 업무 기본값으로 복사하지 않는다.

#### ‘꼭 확인해주세요’ 필수 이해 확인 패턴

- 제목은 **가변 문구**다. “꼭 확인해주세요”를 모든 화면의 고정 문자열로 쓰지 않고 해당 업무의 실제 안내 제목으로 교체한다.
- 내부에 답변 선택 동작이 있으므로 P22/P23에 따라 **실제 Card / Surface 인스턴스**로 감싼다. 원본은 FRAME이지만 신규 제작은 적절한 outline Card와 원본 Slot 계층을 유지한다. padding20 기본값은 사방**32**로 보정한다.
- 답변 버튼이 선택되는 구조이며 카드 자체가 단일 선택지는 아니다. 불필요한 card select 상태·추가 radio Affix·전체 클릭 동작을 만들지 않는다.

```text
Card / Surface                         Fill W·Hug H / padding32
└─ 원본 Slot 계층
   └─ 확인 콘텐츠                       V gap20
      ├─ 제목 / 서문 묶음                V gap20
      │  ├─ 아이콘 / 제목 행             H gap6 / MIN·CENTER
      │  │  ├─ IconContainer             size24
      │  │  │  └─ status-circleAlertGray
      │  │  └─ Title / Section           가변 제목 / 18 Bold
      │  └─ Text                         가변 서문 / 14 Medium
      ├─ Divider / Horizontal            secondary / thickness=1px
      └─ Question Group                  V gap20
         └─ 질문 / 답변 묶음 × N          V gap12
            ├─ Title / Element           질문 / 14 Medium
            └─ SelectButton              type=word / variant=single / Hug
               └─ slot                   H gap6
                  └─ Item / Word / Single × N
```

| 관계/영역 | 값 |
|---|---|
| 카드 padding | 사방32 |
| 경고 아이콘 | 24×24 / 실제 status-circleAlertGray |
| 아이콘 ↔ Title / Section | **6** |
| 아이콘·제목 행 ↔ 서문 | **20** |
| 제목·서문 묶음 ↔ Divider ↔ 질문 묶음 | 각각 **20** |
| 질문 묶음 상호 | **20** |
| 각 질문 ↔ 답변 SelectButton | **12** |
| SelectButton 내부 선택지 상호 | **6** |
| 답변 컨트롤 높이 | 40 |
| 카드 ↔ 하단 CTA | **48** |
| 최하단 CTA 버튼 상호 | **12** |

- 원본 아이콘/제목 행 폭177은 fixed로 설정돼 있으나, **가변 제목에서는 Hug 또는 가용 폭 내 Fill + 줄바꿈/Hug로 대응**한다. 긴 제목을177폭에 고정해 자르지 않는다. 아이콘24와 gap6은 유지한다.
- 원본 박스 폭1012, padding32·레이아웃 포함 테두리1로 내부946이다. 실제 Card의 테두리 포함 방식을 기준으로 계산하고946을 고정하지 않는다.
- 원본은 radius12, fill 없음, outline1px이다. 신규 제작은 실제 outline Card variant의 표면·라운드·테두리 토큰을 재사용하고 임의 FRAME 사각형으로 재현하지 않는다.
- SelectButton은 실제 word/single, 각 Item / Word / Single의 selected variant를 사용한다. 선택된 항목의 체크 아이콘은 네이티브 구조를 유지한다. 원본은 문항별 네/아니요 선택이 서로 다르므로 답변을 일괄 기본 선택하지 않는다.
- 한 줄 문항의 묶음72 = 질문20 + gap12 + 답변40, 3문항256 =72×3 +20×2다. 제목·서문65 = 제목행25 +20 +서문20, 내부362 =65 +20 +Divider1 +20 +질문256, 원본 외곽428 =362 +padding64 +포함 테두리2다.
- 위 높이428·질문 수3은 현재 내용의 결과다. 가변 제목·서문·질문·답변 수와 줄바꿈에 따라 Hug로 재계산한다. 긴 질문을 한 줄 높이20으로 고정하지 않는다.
- 다음 단계 허용·답변 검증·필수 문항 여부는 기획을 따른다. 법적 보호와 관련된 서문이나 대출 조건은 해당 업무의 확정 문구를 사용한다.

#### CTA와 다른 안내 컴포넌트 구별

- 하단 ButtonGroup은 count=multi/size=large, 좌측 tertiary·우측 primary, 각 현재154×56, gap12, 가운데 배치다. 라벨 placeholder는 실제 동작 문구로 교체한다.
- 이 패턴은 펼침·접힘이 없는 **확인 카드**다. “알려드립니다” Accordion이나 ConsentGroup으로 자동 치환하지 않는다. Accordion의 hasDivider=false 규칙은 이 카드 내부의 질문 구분 Divider를 제거하라는 의미가 아니다.

#### 재사용 자산

| 자산 | component key |
|---|---|
| Title / Page / left | `366007b354df25708d9dce4a7788c2b44e30dba3` |
| Title / Headline / left | `bf50f457ca5583c356608499f2a479e58248073a` |
| Title / Group / left | `99d19cfa876f2805be637934f717ffd2763720ca` |
| Title / Section / left | `3f4d2d1fdde69c122f754927d46b0b2aacb2948e` |
| Title / Element | `e4916a803defee8f227f104ea4dce8d6b4f28d74` |
| Item / Label / description-14 | `a7351a40309e2e4e9f616ca8c86867e9a7e0eebe` |
| Infobox / Solid / medium·info | `18356a16cb958afdf54f8fe4da07401b6412640d` |
| IconContainer / 24 | `0e7e37a41288aa4a8b3d714c968640ed93076152` |
| status-circleAlertGray | `6103f2735acff9e9b8542d7da313e72ae562cc33` |
| Divider / Horizontal / secondary·1px | `b154a5e09047df6dcbf02775b74e664260c48b01` |
| SelectButton / word·single | `7b6e4a769ba3ff3401fbc04068873ddcf5128dbd` |
| Item / Word / Single / selected | `403764ddf4f1684762dfba5f7ff303f6c811f3dc` |
| Item / Word / Single / unselected | `0aa745072fcb556409dd4d354a11afd582006a62` |

원본 계층·컴포넌트·서체·간격과 화면 캡처를 대조했다. 원본은 변경하지 않았으며 참조 화면 링크는 저장하지 않는다.


### P28. 계좌 요약 액션 카드·거래 조회 조건·건수 우측 컨트롤

#### 1. 계좌 정보와 잔액·액션을 결합한 카드

- 계좌 선택·이체·조회·더보기 등 동작이 있으므로 **실제 Card / Surface 인스턴스**로 구성한다. 원본은 FRAME이며 신규 제작에서 적절한 outline Card로 전환한다.
- Card의 원본 Slot 계층을 유지하고 내부에 실제 List와 잔액/버튼 조합을 배치한다. 기본20 또는 원본 위32·좌우32·아래24를 그대로 복사하지 않고 사용자 확정 **사방 padding32**를 적용한다.
- P11의 회색 Footer 분리형 padding0 카드와 다른 패턴이다. 이 예시에는 별도 회색 Footer가 없으므로 P11 구조를 기계적으로 추가하지 않는다.

```text
Card / Surface                         Fill W·Hug H / padding32
└─ 원본 Slot 계층
   └─ 계좌 / 액션 콘텐츠               V gap8
      ├─ List                          실제 인스턴스
      │  └─ Body                       H gap16
      │     ├─ Slot-Middle             Fill W
      │     │  └─ Body                 H gap12
      │     │     ├─ 은행 아이콘 영역    24
      │     │     └─ 정보 영역          V gap2
      │     │        ├─ 상품명·선택 chevron
      │     │        └─ 상태 Label + 은행명·계좌번호
      │     └─ Slot-Suffix             Item / Suffix / iconButton / 24
      └─ 잔액 / 버튼 행                 H gap0 / 왼쪽 padding32 / CENTER
         ├─ Account Balance           Fill W / 왼쪽 padding4
         │  └─ 잔액 묶음               H gap8
         │     ├─ 라벨·금액·단위        내부 gap4
         │     ├─ Divider / Vertical   secondary / 1px / 높이12
         │     └─ 라벨·금액·단위 …
         └─ BoxButton Group           Fill W / H gap8 / MAX·CENTER
            ├─ BoxButton              이체 / secondary·small / 120×40
            └─ BoxButton              조회 / secondary·small / 120×40
```

- 상단 List↔하단 잔액/버튼 행은 **8**이다. List의 Middle↔Suffix는**16**, 은행 아이콘↔정보는**12**, 상품명 행↔계좌 정보 행은**2**다.
- 상태 Label↔은행/계좌 묶음은8이다. 실제 Label·아이콘·List Slot을 사용하고 전체를 일반 Text 한 줄로 합치지 않는다.
- 하단 잔액/버튼 행은 왼쪽 padding32, 잔액 영역 내부 왼쪽4로 정보 시작선을 맞춘다. 금액 묶음 사이 Divider 전후 gap8, 라벨·수치 조합 내부 gap4, 버튼 상호 gap8이다.
- 원본 두 하단 영역은 각각 Fill로 같은 폭632를 나누고 버튼 영역은 MAX 정렬이다. 단순 고정 x/y나 빈 프레임으로 우측 정렬하지 않는다.
- 상품명 KBFG Text Bold16/24, 상태 Label Bold12/17, 은행명 Medium12/17, 계좌번호 Pretendard Regular13/17, 잔액 라벨 KBFG Text Medium14/20, 금액 Pretendard Regular15/20으로 확인됐다. 원본 단위 “원”도 Pretendard였으나 신규 일반 UI 단위는 공통 KBFG Text 원칙과 해당 네이티브 스타일을 기준으로 적용한다.
- 원본 List Body 높이48 안에 Slot-Middle60이 들어 있는 불일치가 있다. **48을 고정 복제해 내용을 겹치게 하지 말고** 실제 List/부모 높이를 콘텐츠에 맞춰 계산한다. 원본 외곽1360×152 및 하단 padding24도 신규 고정 높이·기본값으로 사용하지 않는다.
- 특정 은행·계좌·금액과 이체/조회 버튼 개수는 기획을 따른다. 선택용 chevron과 더보기 suffix의 실제 역할을 유지한다.

#### 2. 거래 조회 조건 Grid 표

- 실제 Table Grid를 **Table**로 명명하고 2열 Grid로 구성한다. 원본 전체1360, 라벨**160 fixed** + 값**FLEX1(현재1200)**, row/column gap0, 행 HUG다. 다른 표의 라벨180/200을 전역 기본값으로 덮어쓰지 않는다.
- Header/Cell은 실제 인스턴스, padding 상하12·좌우16이다. Header 콘텐츠는 최신 P19의 왼쪽 정렬을 적용한다. 원본 첫 Header가 위쪽 정렬인 것은 복합 조회 기간 행의 관찰값이며 신규 세로 정렬은 기획·콘텐츠와 맞춘다.

```text
Table                                  GRID / 160 fixed + FLEX1 / gap0
├─ 조회 기간
│  └─ Slot-Content → 기간 조건 묶음      V gap16 / Hug
│     ├─ Radio Group                    H gap16 / 기간조회·월별조회
│     ├─ InputField                     400 fixed ×40 / Item / Input period
│     └─ BoxButton Group                H gap4 / secondary·small
├─ 조회 내용
│  └─ Radio Group                       H gap16 / 전체·입금·출금
├─ 조회조건
│  └─ InputField                        400 fixed ×40 / amount-start-end
└─ 보낸 분/받는 분 내통장 표시
   └─ InputField                        400 fixed ×40 / default
```

- Radio는 medium, 실제 네이티브 Radio/Item / Radio 상태를 사용한다. 그룹 상호 gap**16**, 각 Radio 내부 아이콘↔라벨 gap8, 높이24다. 원본 outer checked=false와 내부 checked=true가 혼재하므로 실제 선택 상태를 맞추고 이 불일치를 복사하지 않는다.
- 조회 기간의 **Radio Group↔기간 입력↔빠른 선택 버튼은 각각16**이다. 빠른 선택 버튼 간격은**4**, 높이40, Hug 폭이다.
- 기간 입력400 내부는 시작/종료 입력 묶음352 + gap8 + 달력 BoxButton40이다. 시작값↔물결↔종료값은 내부 gap4이며 두 입력은 각각166.5 Fill 실측이다. 달력은 실제 네이티브 period 구성의 단일 suffix 버튼으로 사용하고 입력마다 임의로 달력 두 개를 추가하지 않는다.
- 빠른 선택 예시는 오늘/1주일/1개월/3개월/6개월/12개월/24개월이다. 옵션·허용 조회 범위는 기획을 따른다.
- 기간 조건136 = Radio24 +16 +입력40 +16 +버튼40이며 셀161은 padding·선 포함 결과다. 조회 내용49, 금액범위65, 표시문구65, 전체341은 현재 내용의 결과로 높이는 Hug 재계산한다.
- 금액 범위는 실제 **amount-start-end** 입력으로 최소금액·최대금액과 각 단위 “원”, 중간 “~”를 유지한다. 전체400, 내부 gap4이며 일반 날짜 범위나 독립 문자열로 대체하지 않는다.
- 표시문구는 default 입력, 원본 placeholder는 최대20자 안내다. 입력 제한·조회 방식 전환·선택에 따른 노출은 해당 기획 조건을 따른다. InputField Title/Footer는 불필요한 중복을 숨긴다.

#### 3. 건수 우측 정렬·표시 개수 컨트롤

- 사용자가 전달한 우측 그룹의 실제 구성은 BoxButton이 아닌 **select-default InputField 2개**다. 기능에 맞게 InputField Group을 사용하고 버튼 모양으로 재작성하지 않는다. 별도 액션 버튼이 필요한 경우에는 기존 P01/P16의 실제 BoxButton Group을 적용한다.

```text
Amount / InputField Group              H gap20 / MIN·MAX / Fill W·Hug H
├─ Amount                              Fill W / H gap4 / CENTER
│  ├─ Left                             건수 라벨 / Hug
│  └─ Right                            H gap2 / 숫자 + 단위
└─ InputField Group                    Hug W·Hug H / H gap8 / CENTER
   ├─ InputField                       select-default / 152 fixed ×40 / 정렬 방식
   └─ InputField                       select-default / 152 fixed ×40 / 표시 개수
```

- **건수 영역↔우측 그룹은20**, 필드 상호**8**, 건수 라벨↔숫자/단위 묶음은**4**, 숫자↔단위는**2**다. 부모 counter MAX로 높이24의 건수와 높이40의 필드 하단을 맞춘다.
- Amount는 남는 폭 Fill, 우측 그룹은 Hug312(152+8+152)이다. 전체1360에서 Amount1028, 그룹312, gap20이다.1028을 고정하지 않는다.
- 건수 라벨은 KBFG Text Medium14/20, 숫자 Pretendard SemiBold17/24, 단위 “건”은 KBFG Text Bold14/20이다.
- 원본 필드 문구는 “최근 거래내역 순”, “10개씩 보기”다. 정렬·페이지 크기 옵션은 기획에 맞춰 교체한다. 우측 필드의 외부 entered=false/내부 _entered=true 불일치는 고정 규칙이 아니며 실제 값과 상태를 일치시킨다.
- 원본 이름 Amount / Button Group은 실제 역할과 다르므로 신규 조합은 **Amount / InputField Group** 등 실제 자산 구성이 드러나게 명명한다.
- 이 행 아래 결과 Table과의 간격은 부모 목록 조합의 **20**을 유지한다. 총 건수·필드 중 일부가 비노출될 때 빈 그룹·불필요한 여백을 남기지 않는다.

#### 재사용 자산

| 자산 | component key |
|---|---|
| List | `efc578a125431c008569ed3affe51759bb11531b` |
| Item / Suffix / iconButton | `648fdb7c47d14666faa86ece4766fd639f8d4356` |
| BoxButton / secondary·small | `b20b82eee273f930c668788109e73de668023c03` |
| Radio / medium·bold·unchecked | `a74b3740e5e5e0c5f6a09bbb44fe88dee6248cdb` |
| InputField / empty | `6a180f941f7bc12168489ec44f9203d0f3a4e7cc` |
| Item / Input / period·empty | `a69bf9237990a9897dd7ab431a56ab62b592818f` |
| Item / Input / amount-start-end·empty | `cf639656a56928b009a21426c05cde657401f755` |
| Item / Input / select-default·entered | `f8bed42a8ed0d1e4e4f0634209a7babd6f3e5cf4` |
| Item / Input / default·empty | `1a21da059bc9d4f0221961b447fec3e41c87a5f9` |
| line-calendar | `84f0af579a4680dbe2c2dd3f3de7faf0f228a020` |

원본 계층·상태·서체·간격과 세 영역의 실제 화면을 대조했다. 참조 원본은 변경하지 않았으며 화면 링크는 저장하지 않는다.
