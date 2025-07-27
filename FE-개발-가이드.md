![dnd banner](https://github.com/user-attachments/assets/6256fd9e-cb31-4e1e-b98b-7aadda97b8ef)

<br />

# ✍️ 코드 컨벤션

**Prettier + ESLint 설정**으로 코드 포맷팅 및 스타일 일관성을 유지합니다.

<br />

# 🛠️ 기술 스택

<table>
  <tr>
    <th>구분</th>
    <th>이름</th>
    <th>선정 이유</th>
  </tr>
  <tr>
    <td rowspan="2">개발 환경 및 언어</td>
    <td>React</td>
    <td>업데이트된 18~19 버전 학습하여 최신 기능과 성능 개선 활용</td>
  </tr>
  <tr>
    <td>TypeScript</td>
    <td>타입 추가로 코드 안정성과 가독성 향상</td>
  </tr>
  <tr>
    <td>아키텍처</td>
    <td>FSD</td>
    <td>기능별 코드 분리로 모듈성과 확장성 높은 아키텍처 구축</td>
  </tr>
  <tr>
    <td rowspan="2">UI 개발 및 스타일링</td>
    <td>Styled-components</td>
    <td>CSS-in-JS 방식으로 컴포넌트 기반 스타일링을 통해 스타일의 재사용성과 유지보수성 향상</td>
  </tr>
  <tr>
    <td>Storybook</td>
    <td>UI 컴포넌트를 독립적으로 개발, 문서화, 테스트하여 재사용성 향상</td>
  </tr>
  <tr>
    <td rowspan="3">데이터 관리</td>
    <td>Zustand</td>
    <td>가볍고 유연한 클라이언트 상태 관리 라이브러리로, 낮은 러닝커브와 간단한 설정</td>
  </tr>
  <tr>
    <td>TanStack-Query</td>
    <td>서버 상태 관리를 최적화하여 데이터 페칭, 캐싱, 동기화 등을 쉽게 처리</td>
  </tr>
  <tr>
    <td>Axios</td>
    <td>HTTP 통신 라이브러리로, 간편하고 안정적인 API 요청 및 응답 처리 제공</td>
  </tr>
</table>

<br />

# 📝 커밋 컨벤션

### 커밋 메세지 규칙

`type: 작업내용 (#issue-number)`

| 타입 | 설명 |
| --- | --- |
| feat | 기능 추가 |
| fix | 버그 수정 |
| chore | 빌드 설정 변경, 패키지 설치, CI/CD 설정 등 |
| style | 코드 포맷팅 등 코드 의미에 영향이 없는 변경 사항 |
| refactor | 기능 변경 없이 코드 내부 구조, 설계, 성능 개선 |
| docs | README, 주석, 문서 파일 수정 |
| revert | 이전 커밋으로 복구 |
| test | 테스트 코드 추가 및 수정 |

### 커밋 메세지 자동화

1. 브랜치명에 `#issue-number`가 포함되어있으면 커밋메세지에 이슈 번호가 자동으로 추가됩니다.

    - 'feature/#1/abc' 브랜치에서 작성한 커밋메세지에 이슈 번호 적혀있지 않을 경우 linting하여 자동으로 '(#1)' 추가

    - 브랜치명에 #issue-number번호가 없는 경우 `(no-issue)`가 자동으로 커밋 메세지에 추가됩니다.

3. `git commit` 실행 시 자동으로 템플릿이 표시됩니다.

4. 모든 커밋은 commitlint를 통해 형식을 검증 받으며, 형식에 맞지 않는 커밋은 거부됩니다.

<br />

# 🌱 브랜치 전략

[Github Flow](https://inpa.tistory.com/entry/GIT-%E2%9A%A1%EF%B8%8F-github-flow-git-flow-%F0%9F%93%88-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%A0%84%EB%9E%B5#github-flow_%EC%A0%84%EB%9E%B5) 기반 브랜치 생성

  - **main / develop / feature** 브랜치 구성 (운영 시 긴급 대응 건 hotfix 추가)

  - **Feature 브랜치 생성 규칙**: `feat/#(issue-number)/(issue-eng-name)`
    - _ex. feat/#3/ci-cd-config_
 
<br />

# 💡 이슈 관리

| 구분 | 관리 방법 |
| --- | --- |
| 이슈 생성 단위 | 기능별로 이슈를 생성합니다. |
| 이슈 제목 규칙 | `[commit type] 작업내용` |
| 이슈 그룹화 | gitHub의 `milestone`을 사용하여 이슈를 그룹화합니다. |

<br />

# 📁 파일 네이밍 컨벤션

| 파일 구분 | 네이밍 컨벤션 |
| --- | --- |
| 컴포넌트 | 파스칼 케이스 |
| 유틸, 훅 등 그 외 | 카멜 케이스 |
| 이미지 | 디자이너와 협의하여 Figma 상 파일명과 동일하게 SVG로 관리 <br /> <i>ex.icn_(이미지명).svg, bg_(이미지명).svg, img_(이미지명).svg</i> |

<br />

# 🤝 Pull Request

| 구분 | 관리 방법 |
| --- | --- |
| PR 제목 | `관련 이슈 제목과 동일하게 설정`합니다. |
| 코드 리뷰 | 상대방이 코드 리뷰를 완료해야만 merge가 가능합니다. |
| 코드 리뷰 AI 도입 | gemini 연동 예정입니다. |