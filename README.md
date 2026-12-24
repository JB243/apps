# JB243 Apps

정빈이의 공부방에서 사용하는 웹 앱 모음입니다. 첫 화면에서 앱을 검색하고, MathNet 문제를 번호로 열어 원문과 한국어 번역을 비교할 수 있습니다. 정답과 각 언어의 풀이는 펼쳐서 확인합니다.

## GitHub Pages에 올리기

1. GitHub에서 `apps` 저장소를 만듭니다.
2. 압축을 풀고 `index.html`과 `apps.json`이 있는 폴더의 **내용물**을 저장소 최상위에 올립니다. 저장소 최상위에서 바로 `index.html`이 보여야 합니다.
3. **Settings → Pages → Build and deployment**에서 **Deploy from a branch**를 선택하고 `main`과 `/ (root)`를 지정해 저장합니다.
4. 배포가 끝나면 Pages 설정 화면에서 사이트 주소를 확인합니다. JB243 계정의 apps 저장소라면 기본 주소는 `https://jb243.github.io/apps/`입니다.

로컬에서는 압축을 푼 폴더에서 `python3 -m http.server 8000`을 실행하고 브라우저로 `http://localhost:8000/`을 엽니다. Windows에서는 `py -m http.server 8000`을 사용할 수 있습니다. JSON과 자바스크립트 모듈을 읽으려면 HTTP를 통해 여세요.

## 새 앱을 추가할 때

목록 순서는 `apps.json` 배열 순서입니다. 새 객체를 추가할 때 앞 항목과 쉼표로 구분하고 마지막 객체 뒤에는 쉼표를 넣지 마세요. `id`는 영문 소문자, 숫자, 하이픈으로 만듭니다. 각 앱의 고유 주소에 쓰이므로 공개 후에도 같은 값을 유지하세요.

### MathNet 과목 추가

같은 형식의 문제 파일을 준비하고 `apps.json`에 아래 예시처럼 한 항목을 추가합니다. 파일명과 목차 주소는 실제 자료에 맞게 설정합니다.

```json
{
  "id": "number-theory",
  "title": "정수론",
  "category": "수학",
  "type": "mathnet",
  "description": "정수의 성질과 합동식",
  "file": "example_mathnet_number_theory",
  "start": 1
}
```

- 기본 데이터 경로는 `https://raw.githubusercontent.com/JB243/nate9389/main/bin/`입니다. 다른 경로라면 `dataRoot`에 마지막 슬래시를 포함한 폴더 URL을 적습니다. 예를 들어 `"dataRoot": "../data/"`는 이 저장소 최상위의 data 폴더입니다.
- `file`에는 두 파일이 공유하는 이름을 씁니다. 위 예시는 `example_mathnet_number_theory.json`과 `example_mathnet_number_theory_ko.json`을 읽습니다.
- 각 파일은 한 줄에 문제 하나씩 담은 JSON Lines 형식입니다. 원문 순서로 번호를 정하고 `id`로 번역을 연결합니다. 필수 값은 `id`와 `problem_markdown`입니다. 풀이가 있으면 문자열 배열 `solutions_markdown`에 넣고 정답은 `final_answer`에 넣습니다.
- 선택값인 `toc`에는 과목 목차 URL을, `count`에는 목록 카드에 표시할 문제 수를 넣습니다. 파일이 바뀌면 카드의 수치도 갱신하세요. 조회 범위는 실제 원문에서 계산합니다.
- `start`는 첫 화면에 나올 문제 번호입니다. 주소에 `n`이 있으면 그 번호를 먼저 엽니다.
- 목록에서는 `apps.json`만 읽습니다. 과목을 열 때만 원문·번역을 내려받습니다. 현재 세 과목의 파일은 과목당 합계 약 35~42 MB입니다. 처음 접속할 때는 연결 속도에 따라 시간이 걸릴 수 있습니다.

### 독립 앱 추가

1. `tools/starter/`를 `tools/text-counter/`로 복사합니다. 예제의 글자 수 세기 기능을 브라우저에서 바로 실행해 볼 수 있습니다.
2. 아래 객체를 `apps.json` 배열에 추가합니다. 폴더 이름과 `id`를 맞추세요.
3. `tools/text-counter/index.html`을 편집합니다. 앱에만 필요한 CSS와 JavaScript도 같은 폴더에 둘 수 있습니다.

```json
{
  "id": "text-counter",
  "title": "글자 수 세기",
  "category": "글쓰기",
  "type": "standalone",
  "description": "입력한 글의 길이를 확인합니다."
}
```

이 예제는 `./tools/text-counter/`에서 열립니다. 두 번째 분야가 생기면 목록에 분야 선택 메뉴가 표시됩니다. 카드 삽화가 따로 없는 앱은 제목의 앞 두 글자를 사용합니다.

## 문제 링크와 수식

문제 번호를 바꾸면 주소도 바뀝니다. 티스토리에서 개별 문제를 소개할 때 브라우저 주소를 복사해 쓰세요.

- 대수학 12번은 `./mathnet/?id=algebra&n=12`
- 기하학 7번은 `./mathnet/?id=geometry&n=7`
- 조합론 4번은 `./mathnet/?id=combinatorics&n=4`

[KaTeX](https://katex.org/docs/autorender.html)를 jsDelivr에서 불러와 문제가 바뀔 때와 풀이를 열 때 수식을 렌더링합니다. 인라인 수식은 `$...$` 또는 `\(...\)`, 독립 수식은 `$$...$$` 또는 `\[...\]`로 감쌉니다. JSON 문자열 안에서는 역슬래시를 두 번 적습니다.

```json
{"id":"sample-1","problem_markdown":"$x^2 = 2$의 양의 해를 구하여라.","final_answer":"$\\sqrt{2}$","solutions_markdown":["양변에 제곱근을 취하면 $x=\\sqrt{2}$이다."]}
```

한국어 파일에 유니코드로 저장된 식은 그대로 표시됩니다. 원문과 번역에서 표기가 다를 때는 원문 수식을 함께 확인하세요. 그림이 파일명으로만 들어 있는 경우 안내가 표시됩니다.

## 파일별 역할

| 파일 | 수정할 때 |
| --- | --- |
| `apps.json` | 앱 등록, 순서, 소개, 데이터 주소 변경 |
| `index.html`, `assets/home.js` | 검색과 앱 목록 변경 |
| `assets/catalog.js` | 앱 등록 정보 읽기와 검사 |
| `assets/style.css` | 공통 디자인 변경 |
| `mathnet/index.html`, `mathnet/viewer.js` | 모든 MathNet 과목의 문제 조회와 수식 표시 변경 |
| `tools/starter/` | 새 독립 앱을 만들 때 복사 |

[GitHub Pages 설정 안내](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [MathNet](https://huggingface.co/datasets/ShadenA/MathNet/viewer/all)
