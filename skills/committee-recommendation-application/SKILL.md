---
name: "committee-recommendation-application"
description: "기술사회 등 협회(추천기관)를 경유하는 위원(품질점검단·자문위원·평가위원 등) 추천 모집 메일을 받아 추천서·추천명단·재직증명서·증빙을 갖추고, 협회에 직인 요청 메일 초안을 만들 때 사용. 트리거 - 위원 추천, 추천서 직인, 품질점검단, 자문위원 모집, 협회 추천, 추천명단."
---

# 협회 경유 위원 추천 신청서류 작성 및 직인 요청

협회 등 추천기관을 거쳐 지자체·공공기관 위원(공동주택 품질점검단, 기술자문위원 등)에 추천받는 건을 처리한다.
결과물은 ① PC 제출 폴더의 신청서류 1식, ② 협회 모집 메일에 대한 회신 형태의 **직인 요청 메일 초안(메일 임시보관함)**이다.
메일 발송은 사용자가 직접 한다.

이 스킬에는 개인정보가 들어 있지 않다. 성명·연락처·자격·경력·폴더 위치·추천기관은 모두 사용자의
**이력 파일(profile.yaml)**에서 읽는다. 아래 본문의 `{name}`, `{paths.evidence}` 같은 표기는 이력 파일의 항목이다.

## 0. 첫 사용 준비 (이력 파일)

1. 이력 파일을 찾는다. 순서: 사용자가 대화에서 알려 준 경로 → `~/.committee-recommendation/profile.yaml`
   (Windows: `%USERPROFILE%\.committee-recommendation\profile.yaml`).
2. 없으면 첫 사용으로 보고 다음을 진행한다.
   - 이 스킬의 `examples/profile.example.yaml`을 위 기본 위치에 복사한다.
   - 사용자에게 항목을 채워 달라고 요청한다. 대화로 받아 대신 채워도 된다. 필수 항목은 성명, 소속·직위,
     연락처, 보유자격, 추천기관(`recommender`), 폴더 위치(`paths`)다.
   - 증빙 폴더 구조는 `examples/evidence-folder-structure.md`를 안내한다.
3. 이력 파일을 읽은 뒤 `paths`의 폴더가 실제로 있는지 확인하고, 없는 폴더는 사용자에게 알린다.
4. 이력 파일 내용은 작업 중에만 쓰고, 외부(웹 검색어, 외부 서비스 요청 등)로 보내지 않는다.

## 1. 원칙

- 추천서의 **추천인(추천기관장)은 협회**로 기재한다. 예: 「추천기관장 : {recommender.name} {recommender.head_title} (직인)」.
  추천일자와 직인란은 공란으로 두어 협회가 채우게 한다.
- 피추천인 기재란과 개인정보 동의서 서명란은 본인이 작성한 것으로 완성한다.
- 서명·도장·손글씨 체크는 `references/signature-seal-check-rules.md`를 따른다. 같은 이미지를 한 페이지에 두 번 쓰지 않고,
  체크박스는 인쇄 문자 대신 손글씨 체크 이미지로 덮는다. 이미지는 `{paths.seal_images}`의 **사용자 본인 자산**만 쓴다.
- 기존 파일을 수정할 때는 지시받은 부분만 최소로 고친다. 먼저 백업하고, 고친 뒤 원본과 diff로 비교한다.
- 첨부 다운로드와 메일 발송은 사용자 승인을 받는다. 협회로 나가는 메일은 초안까지만 만들고 발송은 사용자가 한다.

## 2. 공고 메일과 기존 이력 확인

1. 메일 커넥터(Gmail 등)에서 모집 메일을 찾는다. 마감일, 첨부 목록, 제출처를 확인한다.
2. 같은 건이나 유사 건의 기존 작업을 찾는다.
   - 보낸편지함: 예) `in:sent 품질점검단`
   - PC 작업 폴더: `{paths.work_root}\<건명>`. 파일명 키워드로 하위 폴더를 검색한다
     (PowerShell `Get-ChildItem -Recurse`).
3. 이미 작성된 추천서가 있으면 새 양식과 문구를 대조한 뒤 재사용한다.
4. 협회 마감일과 기관 최종 마감일을 둘 다 적어 둔다.

## 3. 공고 첨부파일을 PC로 내려받기

1. 메일 커넥터에 첨부 다운로드 도구가 있으면 그것을 먼저 쓴다. 저장 위치는 `{paths.work_root}\<건명>\00_공고_<기관>_<YYYYMMDD>\`.
2. 도구가 없거나 막히면 다음 우회 방식을 쓴다(Gmail 웹 + Chrome 확장 기준).
   - PC에서 127.0.0.1 임시 HTTP 서버를 띄운다(Python `http.server`). CORS 허용 헤더와
     `Access-Control-Allow-Private-Network: true`를 붙이고, POST로 받은 바이트를 위 폴더에 저장한다.
   - Gmail 메일 화면에서 `span[download_url]` 속성으로 첨부 URL을 얻는다. `fetch(url,{credentials:'include'})`로 받은
     바이트를 로컬 서버에 POST한다.
   - 작업이 끝나면 임시 서버 프로세스를 반드시 종료한다.

hwpx 내용을 빠르게 보려면 브라우저 JS에서 ZIP 중앙 디렉터리를 파싱한 뒤 `DecompressionStream('deflate-raw')`로
`Contents/section0.xml`을 풀어 텍스트를 확인할 수 있다.

## 4. 추천서(hwpx) 작성·수정

**pe-hwpx 스킬이 설치되어 있으면 그것을 우선 쓴다**(https://github.com/byungiri/pe-hwpx). 수정하지 않은 부분을 바이트 단위로
보존하고, 변경 범위 검증까지 해 준다.

| 할 일 | pe-hwpx 명령 |
| --- | --- |
| 양식 구조·빈칸 파악 | `python -m pehwpx scan 추천서.hwpx` |
| 라벨 옆 칸 찾기 | `python -m pehwpx locate 추천서.hwpx "label:성명"` |
| 이력 파일 값으로 채우기 | `python -m pehwpx fill 추천서.hwpx 채움.json --data profile.json -o 결과.hwpx` |
| 서명·도장·체크 배치 | `python -m pehwpx stamp 결과.hwpx 배치.json --assets {paths.seal_images} --pdf 결과.pdf -o 날인.hwpx` |
| 원본 대비 변경 범위 확인 | `python -m pehwpx verify 원본.hwpx 결과.hwpx` |

`--data`는 JSON을 받으므로 profile.yaml을 임시 JSON으로 변환해 넘긴다(`python -c "import yaml,json,sys;json.dump(yaml.safe_load(open(sys.argv[1],encoding='utf-8')),open(sys.argv[2],'w',encoding='utf-8'),ensure_ascii=False)" profile.yaml profile.json`).
채움 파일에서는 `"from": "name"`, `"from": "recommender.name"`처럼 이력 파일 항목을 가리킨다. 작업이 끝나면 임시 JSON은 지운다.

pe-hwpx가 없을 때는 다음 방식으로 직접 처리한다.

- 텍스트 추출은 PC Python으로 한다. 순서는 zipfile → section XML → 태그 제거다.
- Windows 콘솔 한글이 깨지면 `$env:PYTHONIOENCODING='utf-8'`를 설정한다. 스크립트는 파일로 저장해 실행하고, `2>&1`로 오류까지 확인한다.
- 서식(정렬 등)을 바꿀 때는 기존 paraPr를 고치지 않는다. 대신 `Contents/header.xml`의 `<hh:paraProperties itemCnt=...>`에
  새 paraPr를 복제해 추가하고 itemCnt를 1 늘린다. 그다음 해당 문단의 `paraPrIDRef`만 새 ID로 바꾼다.
  - 예: 주소란 RIGHT → LEFT 정렬
- 수정 후 zip 전체 항목을 원본과 diff해서 의도한 변경만 있는지 확인한다.

공통:

- PDF는 반드시 **수정한 hwpx를 한컴오피스로 변환**해 만든다. PDF를 직접 고치지 않는다(한컴오피스 설치 PC 필요).
  - PowerShell: `New-Object -ComObject HWPFrame.HwpObject` → `RegisterModule("FilePathCheckDLL","FilePathCheckerModule")`
    → `Open(src,"HWPX","forceopen:true")` → `SaveAs(out,"PDF","")` → `Quit()`
- 변환 결과는 PyMuPDF(`import pymupdf`)로 PNG 렌더링해 육안으로 확인한다.

## 5. 추천명단(xlsx)

- 이번 공고의 새 서식을 복사해서 작성한다. 이전 기관 서식을 재사용하지 않는다.
- 예시 행(홍길동 등)은 값을 지우고, 1행에 이력 파일의 본인 정보를 넣는다.
- 자격 명칭과 학력·경력 표기는 추천서와 일치시킨다(이력 파일 `qualifications`의 표기 그대로).
- 주요 경력에는 위원 활동(`committees`)을 줄바꿈으로 나열하고, wrap_text를 켜고 행 높이를 확보한다.

## 6. 재직증명서 — 항상 당일 발급

- 이전 날짜 발급본을 재사용하지 않는다.
- 가장 최근 발급한 재직증명서 hwpx를 찾아 두 곳만 고친다.
  - 「용 도 : <해당 신청 건> 제출용」
  - 발급일: 오늘 날짜
  - 찾는 위치: `{paths.work_root}\<건명>\제출서류*\*재직증명서*.hwpx` 중 최신본, 또는 `{paths.employment_cert}`
  - pe-hwpx가 있으면 `python -m pehwpx make 재직증명서.hwpx --set "용도=<건명> 제출용" -o ...`로 처리한다.
- 원본과 diff해서 두 문자열만 바뀌었는지 확인한다. 한컴으로 PDF를 만든 뒤 날짜·용도와 법인 도장을 확인한다.
- 결과는 `재직증명서_{organization}_{name}_<YYYYMMDD>.hwpx/.pdf`로 저장한다.

## 7. 증빙서류 선별 기준

- **추천서에 기재한 위원 활동만** 증빙을 첨부한다. 추천서에 없는 위원 위촉장은 넣지 않는다.
- 한 위원 활동에는 증빙 하나만 붙인다. **위촉장이 있으면 위촉장만** 첨부한다. 위촉장이 없을 때만 명단·위촉동의서 등을 대체 증빙으로 쓴다.
  증빙 파일 위치는 이력 파일 `committees[].evidence`(없으면 `{paths.evidence}`에서 검색)다.
- 추천서 사진란에 사진이 이미 들어가 있으면 증명사진 파일은 별도로 첨부하지 않는다.
- 기본 구성은 다음과 같다.
  - 추천서(한글 파일+PDF), 추천명단(xlsx)
  - 자격증 사본, 재직증명서(당일), 경력증명서, 학위증명서
  - 위원 증빙

## 8. 제출 폴더와 파일명

- 폴더: `{paths.work_root}\<건명>\제출서류_<용도>_<YYYYMMDD>\`. 예: `제출서류_직인요청_20261013`
- 파일명은 `NN_서류명_{name}.ext`로 하고, **01부터 결번 없이 연번**을 매긴다. 한글 파일과 PDF처럼 같은 문서의 두 형식은 같은 번호를 쓴다.
- 서류를 빼거나 추가하면 번호를 다시 매긴다.
- PowerShell에서 파일명에 `[ ]`가 있으면 `Copy-Item -LiteralPath`를 쓴다. 그렇지 않으면 복사가 조용히 실패한다. 복사 후에는 해시로 검증한다.

## 9. 직인 요청 메일 초안

1. 메일 커넥터의 초안 만들기 도구로, 모집 메일에 대한 **회신** 형태로 만든다(Gmail: `create_draft`의 `replyToMessageId`). 본문만 넣는다.
2. 커넥터가 첨부를 지원하지 않으면 Gmail 웹 작성창에서 붙인다.
   - PC 제출 폴더를 GET으로 제공하는 localhost 서버를 띄운다.
   - 페이지 JS에서 `fetch` → `File` → `DataTransfer` 순으로 만든 파일을 `input[type=file][name="Filedata"]`의 `files`에 넣고 `change` 이벤트를 발생시킨다.
3. 첨부 삭제는 JS `click()`이 듣지 않는다. 실제 마우스 클릭으로 각 칩의 「첨부파일 삭제」 X를 누른다.
   - 목록 맨 아래 칩을 반복해서 지우면 위치가 고정되어 편하다.
4. Gmail은 새 첨부를 목록 끝에 붙인다. 중간 번호 파일을 교체할 때는 그 번호부터 끝까지 지우고 순서대로 다시 첨부한다.
5. 본문을 수정할 때는 작성창 contenteditable의 텍스트 노드를 바꾸고 `input` 이벤트를 발생시킨다. 이후 초안 조회 도구로 서버 저장본을 확인한다.
6. 끝나면 임시 서버를 종료하고, 다운로드 폴더의 확인용 임시 파일을 지우고, 제출 폴더를 탐색기로 연다.

### 메일 본문 틀

`{ }`는 이력 파일 값, `< >`는 이번 공고에서 채울 값이다.

```
제목: [직인 요청] <공고명> 위원 추천서 / <분야> {name}({title_short})

{recommender.name} {recommender.contact_title}께

안녕하십니까. {organization} {position} {name}({title_short})입니다.

<월 일> 안내하여 주신 「<공고명>」 위원 모집과 관련하여, <분야> 추천을 받고자 추천서 및 구비서류를 작성하여 송부합니다. 추천서 하단의 추천기관장란에 {recommender.head_title}님 직인 날인을 요청드립니다.

□ 피추천인 정보
- 성    명 : {name} ({birth_date})
- 지원분야 : <분야>
- 소속/직위 : {organization} / {position}
- 보유자격 : {qualifications 이름(취득 연월) 나열}
- 연 락 처 : {phone} / {email}

□ 직인 요청 사항
- 대상 문서 : 01_추천서(개인정보동의서 포함)_{name} (한글 파일 및 PDF)
- 날인 위치 : 추천서 하단 「추천기관장 : {recommender.name} {recommender.head_title} (직인)」
- 추천일자 : 「<YYYY>년 월 일」란은 공란으로 두었으니, 날인일자를 기재하여 주시기 바랍니다.
- 개인정보 수집이용 및 제공 동의서는 본인이 서명을 마쳤습니다.

□ 송부 서류(첨부 N건)
1. 추천서 1부 (개인정보 수집이용 및 제공 동의서 포함, 한글 파일 및 PDF)
2. 위원 추천명단 1부 (엑셀 파일)
3. 자격증 사본
4. 재직증명서 및 경력증명서
5. 학위증명서
6. 유사 위원회 위촉 증빙 N건 (<위원별 증빙 나열>)

<기관> 제출 기한이 <기한>이므로, 날인 후 <기관>으로 일괄 제출하여 주시거나 날인본을 회신하여 주시면 제가 직접 제출하겠습니다. 기재 내용 중 보완할 사항이 있으면 회신하여 주시기 바랍니다. 즉시 수정하여 재송부하겠습니다.

바쁘신 중에도 협조하여 주셔서 감사합니다.

{name} 드림
```

## 10. 완료 보고

- 다음을 짧게 보고한다.
  - 첨부 목록(번호순 표)
  - 저장 폴더 경로
  - 협회·기관 마감일
  - 사용자가 할 일: 메일 확인 후 「보내기」
- 탐색기로 제출 폴더를 열어 둔다.
