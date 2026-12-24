# 린트 적용 가이드 (업무 PC용)

싱글 파일 HTML / vanilla JS / Python 프로젝트에 린트를 붙이는 절차입니다.
"포테이토 피라미드 & pstack" 정리본의 템플릿을 시험해 보고, 결함을 고친 버전을 담았습니다.

핵심 원칙: 규칙 문서를 늘리기보다, 잘못된 코드를 자동으로 막는 장치(린트·테스트)에 먼저 투자한다.

## 1. 준비물 확인

```
node -v
npm -v
python --version
```

- Node.js: **22.22 이상 22.x 또는 24.8 이상** (html-validate 11 요구 버전)
- 그보다 낮으면 ESLint 10만 사용 가능: 20.19 이상 20.x / 22.13 이상 22.x / 24 이상
- Python은 Python 프로젝트일 때만 필요
- 사내망에서 설치가 막히면 npm·pip 프록시나 사내 미러 주소를 IT 담당자에게 확인

## 2. HTML / JS 프로젝트

### 2-1. 설치 (프로젝트 루트에서)

작업 전에 커밋하거나 폴더를 백업해 두세요. `package.json`이 없을 때만 첫 줄을 실행합니다.

```
npm init -y
npm install --save-dev eslint @eslint/js globals eslint-plugin-html html-validate
```

Git을 쓴다면 `.gitignore`에 `node_modules/`를 추가합니다.

### 2-2. `eslint.config.mjs` 생성 (프로젝트 루트)

이미 ESLint 설정 파일이 있으면 덮어쓰지 말고 필요한 규칙만 옮기세요.

```javascript
import js from "@eslint/js";
import globals from "globals";
import html from "eslint-plugin-html";

// 공통 안내 메시지
const TIMER = "임시방편 타이머 대신 이벤트·Promise·명확한 상태 전이로 해결하세요.";
const XSS = "XSS 위험: textContent 또는 검증된 안전한 DOM 생성 함수를 사용하세요.";

export default [
  { ignores: ["**/node_modules/**", "**/dist/**", "**/*.min.js"] },
  // 추천 규칙을 별도 블록으로 두어 아래 rules가 덮어쓰지 않게 함
  { files: ["**/*.{js,mjs,html}"], ...js.configs.recommended },
  {
    files: ["**/*.{js,mjs,html}"],
    languageOptions: { ecmaVersion: 2022, sourceType: "script", globals: { ...globals.browser } },
    linterOptions: { reportUnusedDisableDirectives: "warn" },
    rules: {
      "no-empty": ["error", { allowEmptyCatch: false }],
      "preserve-caught-error": ["error", { requireCatchParameter: true }],
      // HTML 삽입 경로 차단 (점 표기, 대괄호 표기, 메서드 호출)
      "no-restricted-syntax": ["error",
        { selector: "AssignmentExpression[left.property.name=/^(innerHTML|outerHTML)$/]", message: XSS },
        { selector: "AssignmentExpression[left.property.value=/^(innerHTML|outerHTML)$/]", message: XSS },
        { selector: "CallExpression[callee.property.name='insertAdjacentHTML']", message: XSS }
      ],
      "no-restricted-globals": ["warn", { name: "setTimeout", message: TIMER }, { name: "setInterval", message: TIMER }],
      "no-restricted-properties": ["warn",
        { object: "window", property: "setTimeout", message: TIMER },
        { object: "window", property: "setInterval", message: TIMER }
      ]
    }
  },
  // .mjs는 항상 ES 모듈 (설정 파일 자체의 파싱 오류 방지)
  { files: ["**/*.mjs"], languageOptions: { sourceType: "module", globals: { ...globals.node } } },
  { files: ["**/*.html"], plugins: { html } }
];
```

프로젝트에 맞게 바꿀 곳:

- `<script type="module">`을 쓰면 `sourceType: "script"`를 `"module"`로 변경
- CDN 라이브러리(예: Chart, firebase)가 `no-undef`로 잡히면 `globals`에 `Chart: "readonly"`처럼 추가
- `onclick="save()"`처럼 HTML 속성에서만 부르는 함수는 `no-unused-vars`로 잘못 잡힐 수 있음. 지우지 말고 `addEventListener`로 바꾸거나 예외 처리

### 2-3. 실행

```
npx eslint .
npx html-validate --preset standard,a11y "*.html"
```

하위 폴더의 HTML까지 검사하려면 `"*.html"` 대신 `"**/*.html"`을 쓰되, `node_modules`가 섞이지 않게 `"src/**/*.html"`처럼 폴더를 지정합니다.

## 3. Python 프로젝트

### 3-1. 설치

```
python -m pip install ruff
```

### 3-2. `ruff.toml` 생성 (프로젝트 루트)

```toml
[lint]
select = [
  "E722",   # 빈 except 금지
  "BLE001", # 광범위한 except Exception 감지
  "S110",   # try-except-pass 금지
  "S112",   # try-except-continue 금지
  "B",      # 잠재 버그 패턴
  "F",      # 미정의 변수, 미사용 import
  "TRY002", # Exception 직접 raise
  "TRY003", # raise 위치의 긴 메시지
  "TRY004", # 타입 오류에 TypeError 외 예외 사용
  "TRY201", # 불필요한 raise 변수 지정
  "TRY203", # 의미 없는 try-except
  "TRY401", # logging.exception의 중복 예외 인자
]
```

`pyproject.toml`에 이미 `[tool.ruff]`가 있으면 그쪽에 합치세요. `ruff.toml`이 있으면 `pyproject.toml`의 Ruff 설정은 무시됩니다.

### 3-3. 실행

```
python -m ruff check .
```

## 4. 위반이 많이 나올 때 정리 순서

1. 첫 실행 결과의 규칙별 건수를 기록한다.
2. 건수가 많은 규칙은 잠시 `"error"`를 `"warn"`으로 낮춘다. 경고만 있으면 ESLint는 실패로 끝나지 않는다.
3. XSS(`no-restricted-syntax`)와 오류 숨김(`no-empty`, `preserve-caught-error`)부터 고친다.
4. 정리가 끝난 규칙을 다시 `"error"`로 올린다.

`--fix`는 코드를 자동으로 바꾸므로 커밋한 뒤에만 쓰고, 변경 내용을 확인합니다.
타이머 규칙은 경고입니다. 디바운스나 토스트 닫기처럼 정당한 `setTimeout`까지 없앨 필요는 없습니다.

## 5. 원본 템플릿에서 고친 점

| 원본 문제 | 영향 | 수정 |
|---|---|---|
| `rules`가 ESLint 추천 규칙을 덮어씀 | 미정의 함수, 미사용 변수를 못 잡음 | 추천 규칙을 별도 블록으로 분리 |
| `innerHTML` 점 표기 대입만 차단 | `outerHTML`, `insertAdjacentHTML`, `el["innerHTML"]` 통과 | 세 경로를 모두 차단 |
| `.mjs`를 일반 스크립트로 해석 | 설정 파일 자체의 파싱 오류로 항상 실패 | `.mjs`는 모듈로 지정 |

## 6. 나중에 할 일

| 시기 | 항목 | 비고 |
|---|---|---|
| 린트 정착 후 | Firebase 보안 규칙 에뮬레이터 테스트 | 프로젝트 ID는 `demo-` 접두어 사용, JDK 필요 |
| 린트 정착 후 | Playwright 스모크 테스트 | 핵심 화면 1~2개부터 |
| 검토 후 | pstack 플러그인 | 기존 스킬과 겹치는지 먼저 비교 |
| 보류 | Bombadil, TLA+, Lean | 소규모 앱에는 과함 |

이 표의 항목은 아직 시험하지 않았습니다.

## 7. 완료 체크리스트

- [ ] Node.js 버전 확인
- [ ] 커밋 또는 백업
- [ ] 패키지 설치, 설정 파일 생성
- [ ] 첫 실행, 규칙별 건수 기록
- [ ] XSS와 오류 숨김 항목 수정
- [ ] 앱 주요 기능이 그대로 동작하는지 직접 확인
