# 🎧 13th · TEAM 8

```
내 취향의 음악을 중심으로, 나만의 감성을 담아 꾸미는 뮤직룸 서비스
```

- 기획/디자인: 2025.07.10 - 2025.08.07
- 개발: 2025.07.25 - 2025.08.28 (유저 테스트 기간 포함)

<br />

# 🚀 시작하기

### 1️⃣ volta 설치

node.js 버전 통일을 위해 버전을 프로젝트별로 자동으로 전환해주는 `volta`를 사용하고 있습니다.<br />일관된 개발 환경을 유지하고 라이브러리가 올바르게 동작하도록 volta를 설치하는 것을 권장드립니다.

<details>
  <summary>Mac/Linux 사용자</summary>

  1. **설치 스크립트 실행**:<br />터미널을 열고 다음 명령어를 실행합니다.

      ```bash
      curl https://get.volta.sh | bash
      ```

  2. **셸 재시작 또는 소스**:<br />설치 완료 후, 터미널을 완전히 닫았다가 새로 열거나 다음 명령어를 실행하여 셸 프로필을 다시 로드합니다.

      - Zsh 사용 시: source ~/.zshrc
      - Bash 사용 시: source ~/.bash_profile (또는 source ~/.bashrc)

  3. volta 설치 확인:<br />새 터미널에서 다음 명령어를 실행하여 volta가 설치되었는지 확인합니다.<br />volta의 버전 번호가 출력되면 성공입니다.

      ```
      volta --version
      ```
</details>

<details>
  <summary>Windows 사용자</summary>

  1. **volta 다운로드**:<br />[volta github](https://github.com/volta-cli/volta/releases)에서 설치 관리자(`volta-x.x.x-installer.exe`)를 다운로드하여 실행합니다.

  2. **설치 확인**:<br />새 터미널/명령 프롬프트를 열고 다음 명령어를 실행하여 volta가 설치되었는지 확인합니다.<br />volta의 버전 번호가 출력되면 성공입니다.

      ```
      volta --version
      ```
</details>

### 2️⃣ 프로젝트 클론 및 환경 설정

1. **프로젝트 클론**:

    ```bash
    git clone https://github.com/dnd-side-project/dnd-13th-8-frontend.git
    cd dnd-13th-8-frontend
    ```

2. **의존성 설치**:<br />프로젝트 디렉토리로 이동하면 volta가 `package.json`에 명시된 node.js 버전을 자동으로 감지하고 활성화합니다.<br />따라서 `yarn install` 실행 시, volta가 활성화한 node.js v22.12.0 버전이 사용됩니다.

    ```bash
    yarn install
    ```

3. **개발 서버 실행**:<br />모든 의존성 설치가 완료되면 개발 서버를 실행합니다.

    ```bash
    git clone https://github.com/dnd-side-project/dnd-13th-8-frontend.git
    cd dnd-13th-8-frontend
    ```

<br />

# 📚 문서 찾아보기

### 📑 [프론트엔드 개발 가이드](https://github.com/dnd-side-project/dnd-13th-8-frontend/wiki/FE-%EA%B0%9C%EB%B0%9C-%EA%B0%80%EC%9D%B4%EB%93%9C)

<br />

# 🙌 기여하기

버그를 발견했거나 제안할 내용이 있다면 [GitHub Issues](https://github.com/dnd-side-project/dnd-13th-8-frontend/issues)에 남겨주세요!