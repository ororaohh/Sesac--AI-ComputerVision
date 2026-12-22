## Day 01. Git·GitHub 기초와 버전 관리 (2026-12-21)

### 오늘 배운 내용

- Git과 GitHub의 차이, 그리고 버전 관리가 필요한 이유
- VS Code 터미널(Git Bash)에서 쓰는 기본 명령어
- `git init` → `git add` → `git commit`으로 첫 기록 남기기
- 기록 확인하기: `git status`, `git log`, `git diff`
- 커밋 메시지 쓰는 법과 `.gitignore`로 올리지 않을 파일 정하기
- GitHub 저장소를 만들고 `git push`로 올리기

### 핵심 개념

- **Git:** 작업 과정을 기록하는 버전 관리 프로그램입니다. 비유하면 카메라이고, 인터넷 없이 내 컴퓨터에서 동작합니다.
- **GitHub:** Git 기록을 올려 두고 공유하는 곳입니다. 비유하면 클라우드 앨범이고, 인터넷이 있어야 합니다.
- **VS Code:** 글쓰기뿐 아니라 코드 작성, 파일 관리, 터미널 실행까지 한곳에서 하는 개발용 편집기입니다.
- **Markdown(.md):** `#`, `-`, `**` 같은 기호로 제목, 목록, 굵은 글씨를 표시하는 형식입니다. GitHub 첫 화면의 `README.md`도 Markdown입니다.
- **저장소(repository):** `git init`을 실행한 폴더입니다. 그때부터 Git이 폴더를 지켜보며, 숨김 폴더 `.git`이 생깁니다.
- **세 공간:** 작업 폴더 → (`git add`) → 스테이징 영역 → (`git commit`) → 저장소
- **파일 상태**
    
    
    | 상태 | 뜻 | VS Code 표시 |
    | --- | --- | --- |
    | Untracked | Git이 아직 추적하지 않는 새 파일 | U |
    | Staged | 다음 커밋에 넣으려고 올려 둔 상태 |  |
    | Unmodified | 커밋한 뒤 바뀐 것이 없는 상태 |  |
    | Modified | 커밋한 뒤 내용이 바뀐 상태 | M |
- **커밋(commit):** 변경 사항을 저장소에 기록하는 것입니다. 커밋 하나에는 의미 있는 변경 하나만 담습니다.
- **해시:** 커밋마다 붙는 고유 번호입니다(예: `573afea`). 주민등록번호처럼 커밋을 구분해 줍니다.
- **커밋 메시지 형식:** `유형: 변경 내용`
    
    
    | 유형 | 뜻 | 예시 |
    | --- | --- | --- |
    | `feat` | 새 기능 추가 | `feat: 회원가입 기능 추가` |
    | `fix` | 오류 수정 | `fix: 로그인 오류 수정` |
    | `docs` | 문서 작성 및 수정 | `docs: 자기소개 파일 작성` |
    | `style` | 동작에 영향 없는 서식 변경 | `style: 코드 들여쓰기 정리` |
    | `refactor` | 기능은 그대로, 구조만 개선 | `refactor: 중복 코드 정리` |
    | `test` | 테스트 작성 및 수정 | `test: 로그인 테스트 추가` |
    | `chore` | 설정, 빌드 등 기타 작업 | `chore: 개발 환경 설정` |
- **.gitignore:** Git이 무시할 목록입니다. 파일을 지우지는 않고 기록에서만 뺍니다.
- 강의에서 예시로 넣은것들,
    - `test.md`: 이 파일 무시
    - `*.csv`: 확장자가 csv인 파일 모두 무시 (`*`는 “모든”)
    - `data/`: data 폴더 전체 무시
- **origin:** GitHub 저장소 주소에 붙이는 별명입니다.
- **작업 순서:** 항상 저장(`Ctrl + S`) → add → commit → push

### 실습 내용

- **터미널 준비:** C 드라이브에 `sesac` 폴더를 만들고, `Ctrl + Shift + P` → `Select Default Profile` → `Git Bash`로 설정한 뒤 `` Ctrl + ` ``로 터미널을 열었습니다.
- **기본 명령어**
    
    
    | 명령어 | 하는 일 |
    | --- | --- |
    | `pwd` | 지금 있는 폴더 위치 보기 |
    | `ls` / `ls -al` | 파일 목록 보기 / 숨김 파일까지 자세히 보기 |
    | `cd ..` / `cd 폴더명` | 상위 폴더로 / 지정한 폴더로 이동 |
    | `mkdir 폴더명` | 새 폴더 만들기 |
    | `clear` | 화면 지우기 |
- **저장소 만들기:** `mkdir git-practice` → `cd git-practice` → `git init`
- **test.md, about-me.md 기록하기:** 파일을 만들고 저장한 뒤 아래 순서로 기록했습니다.
    
    ```bash
    git status
    git add about-me.md
    git commit -m "자기소개 파일 추가"
    git status   # nothing to commit, working tree clean 이면 완료
    ```
    
- **기록 확인하기:** `git log --oneline`으로 목록을 짧게 보고, `git diff 해시 해시`로 두 기록 사이의 차이를 비교했습니다. VS Code 왼쪽 세 번째 아이콘(Source Control)에서도 변경 내역을 봤습니다.
- **.gitignore 만들기:** `test.md`, `*.csv`, `data/` 등을 적고 커밋했습니다.
- **GitHub에 올리기:** New repository로 `git-practice` 저장소를 만들고 연결해서 올렸습니다.
    
    ```bash
    git remote add origin https://github.com/내아이디/git-practice.git
    git remote -v          # fetch, push 두 줄이 나오면 연결 완료
    git push origin main
    ```
    
    새로고침(F5)해 보니 `test.md`, `about-me.md`, `.gitignore`만 올라가 있었고, `.gitignore`에 적은 파일은 올라가지 않았습니다.
    
- **README 수정하기:** Growth Log Before에 내 목표를 적고 `docs: Growth Log Before 수정`으로 커밋해 push했습니다.
- **지난주 요약본 올리기:** 요약본 파일을 저장소 폴더에 끌어다 넣고 `docs: 생성형 ai 기초수업 요약 추가`로 커밋해 push했습니다.

### 새롭게 알게 된 점

- 일반 폴더는 Git이 신경 쓰지 않습니다. `git init`을 해야 그때부터 지켜봅니다.
- 파일을 고치면 다시 Modified 상태가 되므로, 또 add해서 스테이징 영역에 올려야 합니다.
- `git add .`은 바뀐 파일을 전부 올립니다. `git add test.md`처럼 파일을 지정하는 편이 좋습니다.
- 이미 커밋한 파일은 나중에 `.gitignore`에 넣어도 기록에서 빠지지 않습니다. 그래서 `.gitignore`부터 만들어야 합니다.
- `.gitignore`도 커밋하지 않으면 push해도 GitHub에 올라가지 않습니다.
- 개인정보나 대용량 파일은 올리지 않습니다. 대용량 파일은 내려받는 데 오래 걸립니다.
- 터미널에서 위아래 화살표로 이전 명령어를 다시 불러올 수 있습니다.

### 어려웠던 점

- **계속 실수했던부분 : ctrl + s 저장!!!! 을 안 하고 add, commit:** README를 고치고 저장하지 않은 채 올려서 바뀐 내용이 들어가지 않았습니다. (저장하지 않은 파일은 탭에 흰 동그라미가 보이고, 저장하면 X로 바뀝니다.)
- **폴더 위치:** `git-practice` 밖(예: `sesac`)에 파일을 만들면 Untracked로 남아 추적되지 않습니다. 파일을 `git-practice` 안으로 옮기면 됩니다.
- **띄어쓰기와 오타:** 명령어 사이를 띄어 쓰지 않거나 `main`을 `mian`으로 잘못 치면 명령어가 동작하지 않습니다.
- **한글 이름:** 폴더나 파일 이름에 한글이나 띄어쓰기를 쓰면 오류가 날 수 있습니다. `git status`에서 한글 파일명이 `\354\232\224...`처럼 숫자로 보였는데, `git config --global core.quotepath false`를 한 번 실행하면 한글로 보입니다. 그러므로, 파일명은 영어로 작성하는것이 효율적입니다.

### 추가로 공부할 내용

- **clone:** GitHub 저장소를 통째로 내 컴퓨터에 복사하기 (`git clone 주소`) → 자주 쓸일은 없다.
- **pull / fetch:** GitHub에서 바뀐 내용을 받아 오기. 다른 곳에서 바뀐 내용이 있으면 push하기 전에 먼저 pull합니다. 이부분은 배우지않아서 나중에.
- **되돌리기 (오늘은 이런게 있다 정도만. 오늘은 X)**
    
    
    | 상황 | 명령어 |
    | --- | --- |
    | 저장 전 수정 내용 버리기 | `git restore 파일` |
    | add 취소하기 | `git restore --staged 파일` |
    | 마지막 커밋 메시지 고치기 (push 전) | `git commit --amend -m "새 메시지"` |
    | 커밋 취소하기 | `git reset HEAD~1` |
    | 이미 push한 커밋 되돌리기 | `git revert 해시` |
- **이미 기록한 파일을 추적에서 빼기:** `git rm --cached 파일`
- **GitHub 인증:** push할 때 쓰는 브라우저 로그인과 개인 액세스 토큰(PAT)
