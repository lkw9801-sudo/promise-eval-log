# 약속 탑승권 · 화면 평가 러너 (6조)

두 가지 화면(A 기존안 / B 개선안)을 직접 써 보게 하고, 걸린 시간과 설문 응답을 구글 시트로 모으는 웹페이지예요. 서버 없이 GitHub Pages 한 곳에서 돌아가요.

## 링크

| 용도 | 링크 |
|---|---|
| 실제 기록 링크 (참여자에게 배포) | https://lkw9801-sudo.github.io/promise-eval-log/study/ |
| 확인용 (기록 안 됨) | https://lkw9801-sudo.github.io/promise-eval-log/study/?dry=1&g=1  (순서 바꾼 그룹은 `g=2`) |
| 응답 시트 | https://docs.google.com/spreadsheets/d/1qHhWTCMGSu5ChCJspSeSMExElmfijweKvu28-IbYP2A/edit |
| 이 폴더 (GitHub) | https://github.com/lkw9801-sudo/promise-eval-log/tree/main/study |

- 테스트로 실제 기록 경로를 써 보려면 주소 끝에 `?reset=1&test=1`을 붙여요. 시트에 `test:true`로 남아서 나중에 걸러 낼 수 있어요.
- 링크를 열면 그룹 1/2가 무작위로 정해져요. 한쪽으로 치우치면 `?g=1` 또는 `?g=2`를 붙인 링크를 배포해서 맞춰요.

## 파일

| 파일 | 하는 일 |
|---|---|
| `index.html` | 러너. 안내, 과업, 설문 문항, 마지막 비교, 응답 전송이 모두 여기 있어요. |
| `proto.html` | 참가자가 직접 쓰는 앱 화면(기존안·개선안). 예시 데이터는 토요일 낮 12:50으로 고정돼 있어요. |
| `img/` | 마지막 비교 화면의 대표 사진(`a.png`, `b.png`). |

## 어디를 고치면 되나 (`index.html`)

- **설문 문항:** `const ITEMS = [` 아래 9개 문장.
- **상황 문구·시각:** `const SCN`, `scnText`.
- **누를 곳 안내 글(설명 화면):** `function howTo`.
- **마지막 비교 화면의 화면 설명:** `rFinal` 안의 `DESC`.
- **그룹별 화면 순서:** `const GROUPS`.
- **앱 화면 동작·깜빡임:** `proto.html` (연구용 CSS는 `html.study` 로 시작하는 줄들).

## 수정해서 올리는 법

1. GitHub에서 파일을 열고 연필 아이콘(Edit)을 눌러 고쳐요. 휴대폰에서도 돼요.
2. 아래쪽 Commit changes를 누르면 1~2분 뒤 위의 링크에 반영돼요.
3. **`proto.html`이나 `img/`를 고쳤다면** `index.html`의 `BUILD: '20261130o'` 값도 아무 새 값으로 바꿔요. 안 바꾸면 브라우저가 예전 화면을 보여줄 수 있어요(최대 10분).
4. 확인할 때는 확인용 링크 끝에 `&v=숫자`를 바꿔 붙여서 열어요. 예전 화면이 캐시돼 있을 수 있어요.

큰 수정은 브랜치를 따로 만들어서 고친 뒤 Pull request로 합치는 걸 권해요. 단, 미리보기는 `main`에만 배포돼요.

## 되돌리기

배포 전에 현재 상태를 백업해 뒀어요.
- 브랜치 `backup/2026-11-30` (2026-11-30 12:30 시점의 러너 완성본)
- 되돌리려면 GitHub 상단의 브랜치 선택에서 `backup/2026-11-30`을 고른 뒤 `study/index.html`, `study/proto.html`의 내용을 복사해서 `main`의 같은 파일에 다시 커밋하면 돼요.

## 팀원 추가

- 같이 고칠 팀원: 저장소 Settings → Collaborators → Add people에서 GitHub 아이디로 초대해요(초대받은 사람이 수락해야 해요).
- 시트를 같이 보려면 구글 시트의 공유 버튼으로 따로 공유해요. GitHub 권한과는 별개예요.
- 초대 없이도 저장소가 공개라서 Fork 후 Pull request는 할 수 있어요.

## 주의

- 이 저장소는 **공개**예요. 이름·학번 같은 개인정보는 코드나 시트 주소와 함께 올리지 마세요. 응답 시트 자체는 구글 계정 권한으로 보호돼요.
- 실제 수집 전에 시트에 남은 테스트 줄(`test:true`, 그리고 `TSELF`, `TUMT7G`, `PB3FB4`, `PVFMYE`)을 지워요.
- 참여자 한 명이 끝까지 하면 시트에 4줄(`start`, `s1`, `s2`, `final`)이 올라가요. 중간에 그만두면 그 줄까지만 남아요. 분석할 때는 `pid`로 합쳐요.
