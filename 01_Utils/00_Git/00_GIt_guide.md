# Git/GitHub 사용 가이드 (Git/GitHub Guide)

---

## 0. 깃 리포지토리의 클론


## 1. 로컬 코드의 커밋과 푸쉬

로컬에 있는 코드를 GitHub의 특정 리포지토리로 올리는 절차는, **이미 원격(remote)이 연결되어 있는 경우**와 **아직 연결되지 않은 경우**로 나뉩니다.

### 1-1. 사전 준비: 인증 방식 확인

GitHub에 push하려면 로컬 `git`이 인증 정보를 가지고 있어야 합니다. 방식은 두 가지입니다.

- **HTTPS + PAT(Personal Access Token)**: 원격 URL이 `https://github.com/...` 형태. push 시 아이디/비밀번호를 물어보면 비밀번호 자리에 PAT을 입력하거나, credential helper(예: macOS Keychain)가 자동으로 처리.
- **SSH**: 원격 URL이 `git@github.com:...` 형태. 미리 등록해둔 SSH 키로 인증.

현재 리포지토리에 어떤 방식이 설정되어 있는지 확인:

```bash
git remote -v
```

### 1-2. 케이스 A — 이미 원격 저장소가 연결된 경우

`git remote -v` 실행 시 `origin`이 이미 보인다면, 아래 순서만 반복하면 됩니다.

```bash
# 1) 현재 상태 확인 (뭐가 바뀌었는지 확인)
git status
git diff

# 2) 변경 파일을 스테이징 (원치 않는 파일이 섞이지 않도록 파일명을 직접 지정하는 것을 권장)
git add <파일 또는 폴더 경로>

# 3) 커밋 생성
git commit -m "변경 내용을 설명하는 메시지"

# 4) 원격 저장소로 push
git push origin <브랜치명>   # 예: git push origin main
```

- 현재 브랜치가 원격 브랜치를 추적(tracking)하고 있다면 `git push`만 입력해도 됩니다.
- 추적 여부는 `git branch -vv`로 확인할 수 있습니다.

### 1-3. 케이스 B — 로컬 프로젝트를 처음 특정 GitHub 리포지토리에 연결하는 경우

1. GitHub에서 먼저 빈 리포지토리를 생성합니다 (README 등 초기 파일 없이 생성하면 충돌 없이 연결하기 편함).
2. 로컬 프로젝트 폴더에서 다음을 실행합니다.

```bash
# 1) 로컬 폴더를 git 저장소로 초기화 (아직 안 되어 있다면)
git init

# 2) 원격 저장소 연결
git remote add origin https://github.com/<사용자명>/<리포지토리명>.git
# 또는 SSH 방식:
# git remote add origin git@github.com:<사용자명>/<리포지토리명>.git

# 3) 파일 스테이징 및 커밋
git add .
git commit -m "Initial commit"

# 4) 기본 브랜치명을 main으로 통일 (필요 시)
git branch -M main

# 5) 최초 push (-u 옵션으로 로컬 브랜치와 원격 브랜치를 연결/추적 설정)
git push -u origin main
```

- `-u`(`--set-upstream`) 옵션은 최초 1회만 필요하며, 이후부터는 `git push`만으로 동일한 원격 브랜치에 push됩니다.

### 1-4. 참고: 자주 쓰는 확인 명령어

| 명령어 | 용도 |
|---|---|
| `git status` | 변경/미추적 파일 확인 |
| `git remote -v` | 연결된 원격 저장소 URL 확인 |
| `git branch -vv` | 로컬 브랜치가 어떤 원격 브랜치를 추적하는지 확인 |
| `git log --oneline -5` | 최근 커밋 이력 확인 |
| `git push origin <브랜치명>` | 특정 브랜치를 지정 원격으로 push |


