# committee-recommendation-application

**협회를 거쳐 받는 위원 추천 신청서류를 갖추고, 직인 요청 메일 초안까지 만드는 Claude 스킬** — 기술사 실무에서 검증

지자체·공공기관의 공동주택 품질점검단, 기술자문위원 같은 위원 모집이 협회(기술사회 등)를 통해 오면,
추천서·추천명단·재직증명서·증빙을 갖춰 협회에 직인을 요청해야 합니다. 이 스킬은 모집 메일 확인부터
제출 폴더 정리, 협회 회신용 직인 요청 메일 초안까지의 절차를 Claude가 일정한 기준으로 처리하게 합니다.
기술법인 진성이 정보통신기술사 업무에서 실제 추천 신청에 쓰면서 다듬었습니다.

> **English summary** — A Claude skill for Korean professional engineers applying to public committees
> (quality inspection panels, technical advisory boards) through their professional association. It prepares the
> recommendation form (HWPX), nominee list (XLSX), same-day employment certificate and supporting evidence, numbers
> the submission files, and drafts a reply email asking the association to affix its official seal. All personal
> data is read from the user's own profile file; nothing personal ships with the skill. MIT License.

## 하는 일

1. 메일함에서 모집 메일을 찾아 마감일·첨부·제출처를 정리합니다.
2. 같은 건이나 비슷한 건의 이전 작업(보낸 메일, PC 폴더)을 찾아 재사용합니다.
3. 추천서(hwpx)를 채우고, 서명·도장·손글씨 체크 이미지를 규칙대로 배치한 뒤 한컴오피스로 PDF를 만듭니다.
4. 추천명단(xlsx)을 공고 서식에 맞춰 작성합니다.
5. 재직증명서를 **당일 날짜**와 이번 건 용도로 새로 만듭니다.
6. 추천서에 적은 위원 활동만, 활동마다 증빙 하나(위촉장 우선)를 골라 `01_`부터 결번 없이 번호를 붙여 제출 폴더에 모읍니다.
7. 모집 메일에 회신하는 형태로 **직인 요청 메일 초안**을 만듭니다. 발송은 사용자가 직접 합니다.

## 필요한 것

| 항목 | 용도 | 비고 |
| --- | --- | --- |
| Windows PC + 한컴오피스 | hwpx → PDF 변환 | PDF를 만들지 않으면 없어도 됩니다 |
| Python 3, `pip install lxml pyyaml pymupdf openpyxl` | 문서 처리·확인 | |
| 메일 커넥터(Gmail 등) | 모집 메일 찾기, 초안 만들기 | 메일 발송은 하지 않습니다 |
| [pe-hwpx](https://github.com/byungiri/pe-hwpx) 스킬 (권장) | 한글 양식 채우기·날인·원본 보존 검증 | 없으면 스킬 안의 직접 처리 방식으로 동작 |
| Chrome 확장(Claude in Chrome) (선택) | 첨부 다운로드·첨부 붙이기 우회 | 커넥터가 첨부를 지원하면 불필요 |

## 설치

### Claude Code (플러그인)

```
/plugin marketplace add byungiri/committee-recommendation-application
/plugin install committee-recommendation-application@byungiri-committee
```

### claude.ai (웹·데스크톱 앱)

1. [Releases](https://github.com/byungiri/committee-recommendation-application/releases)의 Assets에서
   `committee-recommendation-application-v1.0.0.zip`(또는 `.skill`)을 내려받습니다.
   (Source code zip은 폴더 구조가 달라 업로드되지 않습니다.)
2. Claude 설정에서 코드 실행·파일 생성을 켭니다.
3. 스킬 화면의 「Skill 업로드」로 올립니다.

## 첫 사용 준비

이 스킬에는 개인정보가 없습니다. 성명·연락처·자격·경력·폴더 위치·추천기관은 모두 **본인 이력 파일**에서 읽습니다.

1. **이력 파일 만들기**
   [examples/profile.example.yaml](skills/committee-recommendation-application/examples/profile.example.yaml)을
   복사해 아래 위치에 `profile.yaml`로 저장하고 본인 정보로 바꿉니다.
   - Windows: `%USERPROFILE%\.committee-recommendation\profile.yaml`
   - macOS/Linux: `~/.committee-recommendation/profile.yaml`

   직접 만들기 번거로우면 Claude에게 "위원 추천 스킬 첫 설정 해 줘"라고 하면 질문하면서 채워 줍니다.
2. **추천기관 지정**: `recommender` 항목에 소속 협회 이름과 기관장 직함을 적습니다(예: (사)○○기술사회 회장).
   추천서의 「추천기관장」란과 직인 요청 메일에 그대로 쓰입니다.
3. **증빙서류 폴더**: 자격증·학위·경력·재직증명서 원본·위원 위촉장을 한 폴더에 모으고 `paths.evidence`에 적습니다.
   권장 구조는 [evidence-folder-structure.md](skills/committee-recommendation-application/examples/evidence-folder-structure.md)를 보십시오.
4. **도장·서명 이미지 폴더**: 손글씨 체크·서명·성명 자필·개인 도장 PNG(투명 배경)를 종류마다 여러 장 준비해
   `paths.seal_images`에 적고, 파일 이름을 `images`에 나열합니다. 사용 규칙은
   [signature-seal-check-rules.md](skills/committee-recommendation-application/references/signature-seal-check-rules.md)에 있습니다.

준비가 끝나면 "○○시 품질점검단 위원 추천 메일 왔어. 직인 요청까지 준비해 줘"처럼 요청하면 됩니다.

## 저장소 구성

```
.claude-plugin/            플러그인·마켓플레이스 정보
skills/committee-recommendation-application/
  SKILL.md                 작업 절차(본체)
  references/              서명·도장·체크 이미지 사용 규칙
  examples/                이력 파일 견본, 증빙 폴더 구조 예시
```

## 면책 고지

본 스킬은 서류 작성 보조 도구이며, 제출 서류의 내용·사실관계·제출 적정성에 대한 최종 확인과 책임은 작성자에게 있습니다.
서명·직인 이미지는 사용자 본인의 자산으로 본인 명의 서류를 작성하는 경우에만 사용해야 하며, 타인 명의 서류 작성에
사용할 수 없습니다. 협회 직인은 협회가 직접 날인하며, 이 스킬은 날인을 요청하는 메일 초안만 만듭니다.
발주기관·협회 양식의 저작권과 이용 조건은 각 기관의 방침을 따릅니다.

## 라이선스

MIT License. Copyright (c) 2026 기술법인 진성 (Jinseong Technical Corporation)
