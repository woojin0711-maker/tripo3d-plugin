# Tripo3D 파이프라인 플러그인

Claude가 아래 순서로 3D 모델을 만들도록 하는 Claude Code 플러그인입니다.

대상 조사 → 컨셉 이미지 → 파트 분할 시트 → Tripo Studio에서 3D 생성 → 가공 및 내보내기

작업 순서는 같지만 AI가 매번 새로 만들기 때문에 결과물은 달라질 수 있습니다.

## 1. 준비물

| 준비물 | 용도 |
|---|---|
| Claude 데스크톱 앱의 Code 탭 (로컬 세션) | 작업 실행. 클라우드 세션에서는 PC에 설치된 `agy`와 `codex`를 쓸 수 없습니다. |
| Claude Code CLI (`claude`), Git | 플러그인 설치. Windows에서는 Git Bash가 포함된 Git for Windows를 설치합니다. |
| Claude in Chrome 확장 프로그램 | Tripo에 이미지 업로드, 결과 다운로드. WSL과 API 키 로그인은 지원하지 않습니다. |
| Antigravity CLI (`agy`) | 기본 이미지 생성 도구 |
| Codex CLI (`codex`) | `agy`가 실패할 때 쓰는 이미지 생성 도구 |
| Tripo Studio 계정과 크레딧 | 3D 생성 |

- 각 도구에는 본인 계정으로 로그인합니다. 비밀번호나 API 키를 다른 사람과 주고받지 마세요.
- `agy` 1.5.20과 `codex` 0.162.1이 설치된 PC에서 만들었습니다. 버전이 다르면 이미지 저장 위치가 다를 수 있습니다.
- 완성된 모델을 Blender로 보내려면 Blender MCP도 연결합니다(선택).

## 2. 설치

터미널에서 한 줄씩 실행합니다.

저장소가 비공개라면 먼저 저장소 초대를 수락하고, [GitHub CLI](https://cli.github.com)(`gh`)를 설치한 뒤 초대받은 계정으로 로그인합니다.

```
gh auth login
```

```
gh auth setup-git
```

플러그인을 설치합니다.

```
claude plugin marketplace add woojin0711-maker/tripo3d-plugin
```

```
claude plugin install tripo3d@tripo3d-marketplace
```

설치한 뒤 Code 탭에서 새 로컬 세션을 엽니다. `~/.claude/skills/tripo3d`에 같은 스킬이 이미 있다면 둘 중 하나만 사용하세요.

## 3. 첫 테스트

새 세션에 아래처럼 입력합니다.

```
/tripo3d:tripo3d 간단한 오리지널 로봇 캐릭터를 만들어줘. Tripo에서 Generate를 누르기 전에 멈춰줘.
```

Tripo 생성 크레딧을 쓰지 않고 이미지 생성부터 업로드까지 확인할 수 있습니다. `agy`나 `codex` 사용량은 들 수 있습니다.

## 4. 사용 전 확인

- **비용:** 2026년 10월 HD Model/H3.1 기준으로 텍스처 포함 1회에 50크레딧(형태 30 + 텍스처 20)입니다. 바뀔 수 있으니 생성 전에 확인하세요.
- **공개 범위:** Tripo의 기본값은 `Public`입니다. 비공개 작업이라면 생성 전에 Private을 쓸 수 있는지 확인하세요.

## 5. 업데이트

자동 업데이트는 기본으로 꺼져 있습니다. 새 버전을 받으려면 한 줄씩 실행한 뒤 새 세션을 여세요.

```
claude plugin marketplace update tripo3d-marketplace
```

```
claude plugin update tripo3d@tripo3d-marketplace
```
