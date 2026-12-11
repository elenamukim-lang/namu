# Codex 안내 정리 — elenamu.global

목적: @elenamu.global Amazon 어필리에이트 릴스를 Muse와 Codex가 함께 만든다.
레포: elenamukim-lang/namu, main 브랜치, 폴더: `affiliate/`
마지막 J번호: J159 (2026-12-10), 다음: J160

## 역할 분담

| 담당 | 하는 일 | 하지 않는 일 |
|---|---|---|
| Muse | 제품 조사, 일본어 내레이션/캡션 작성, J번호 관리, `affiliate/jobs/J<번호>.json` 작성, 초안 검수, Instagram 업로드/예약 | 영상 렌더링을 직접 하지 않음 |
| Codex | jobs 파일을 읽고 영상 렌더링, `affiliate/output/J<번호>.mp4` + 커버 저장, status 업데이트 | 캡션/J번호/가격을 임의로 바꾸지 않음, Instagram에 직접 올리지 않음 |
| 사용자 | Linktree에 J번호 링크 등록, 최종 초안 승인 | — |

## 1단계: Codex를 레포에 연결하기

아래 둘 중 편한 방법으로 연결한다. 처음 한 번만 하면 된다.

**방법 A — Codex 웹/앱에서**
1. Codex에서 GitHub 연결을 확인한다.
2. 레포 `elenamukim-lang/namu`를 선택한다.
3. `affiliate/README.md`와 `affiliate/codex-prompt.md`를 읽게 한다.

**방법 B — 로컬 Codex CLI에서**
1. `git clone https://github.com/elenamukim-lang/namu.git`
2. `cd namu`
3. Codex를 실행하고, 아래 “처음 보낼 문장”을 붙여넣는다.

연결이 안 되면, Codex에 레포를 직접 보여주지 말고 이 가이드 파일(`affiliate/CODEX-GUIDE.md`)과 jobs 파일을 함께 전달한다.

## 2단계: Codex에 처음 보낼 문장 (복사해서 붙여넣기)

```
You are working in the repo elenamukim-lang/namu, folder affiliate/.

Read affiliate/README.md, affiliate/codex-prompt.md, affiliate/J-TRACKER.md, and affiliate/CODEX-GUIDE.md first.

Your job is to render Instagram Reels from the job files in affiliate/jobs/.
Do not post to Instagram. Do not change the caption, J-number, or price.
When a job file has status "ready", render it and set status to "rendered".
Output: affiliate/output/J<번호>.mp4 and affiliate/output/J<번호>-cover.jpg
```

## 3단계: 매번 J 작업할 때 보낼 문장

J번호만 바꿔서 보낸다. 예: J160

```
Render affiliate/jobs/J160.json.
Follow affiliate/codex-prompt.md exactly.
Output to affiliate/output/J160.mp4 and affiliate/output/J160-cover.jpg, then update the job status to "rendered" and commit.
Report the output paths, duration, and resolution when done.
```

Muse가 jobs 파일을 새로 올리면, 같은 문장으로 J번호만 바꿔서 Codex에 보내면 된다.

## 영상 스펙 (기존 릴스 기준)

- 세로 1080x1920, MP4, 약 10초
- AI 생성 여성 발표자 정면 미디엄 클로즈업, 흰 블라우스, 따뜻한 실내 조명, 미소
- 화면 상단 배너: 「広告・AI人物/音声」
- 제품 사진 + 일본어 자막 표시 (jobs 파일의 `on_screen_text_ja` 사용)
- 내레이션: jobs 파일의 `narration_ja`를 일본어 여성 AI 음성으로, 차분하게 2문장
- 자막과 내레이션 내용은 일치시킬 것

## 캡션 규칙

- jobs 파일의 `caption_ja`를 그대로 사용한다. 임의로 바꾸지 않는다.
- 캡션 구조: + 제품명 + 스펙 1~2줄 + “프로フィールのリンク →「J<번호>」” + Amazon 어필리에이트 고지 + AI 인물/음성 고지 + “실제 사용 리뷰가 아님” + 해시태그
- 가격, 재고, 할인 정보를 새로 만들지 않는다.
- 실제 사용 리뷰처럼 표현하지 않는다.

## 파일 규칙

- 작업 파일: `affiliate/jobs/J<번호>.json`
- status: `ready` → `rendering` → `rendered` → (Muse가 업로드 후) `published`
- 영상: `affiliate/output/J<번호>.mp4`
- 커버: `affiliate/output/J<번호>-cover.jpg`
- J번호는 J-TRACKER.md 기준으로 이어간다. 중복 사용 금지.

## 완료 보고 — Codex가 알려줘야 할 것

작업이 끝나면 Codex는 아래를 알려준다 (커밋 메시지나 채팅으로):

- J번호, 출력 경로, 영상 길이, 해상도
- 사용한 제품 사진 출처 (Amazon 상품 페이지 이미지인지)
- 내레이션 음성/자막이 jobs 파일과 일치하는지
- 실패했거나 확정이 안 된 부분

Muse는 그 보고를 보고 영상을 검수한 뒤, 사용자에게 초안을 보여주고 승인받으면 Instagram에 올린다.

## 문제 생겼을 때

- **영상 파일이 너무 커서 GitHub에 안 올라갈 때**: MP4를 GitHub에 직접 올리지 말고, 파일 크기/길이를 줄이거나, Muse에게 영상 파일 전달 방법을 따로 물어본다. jobs 파일의 status는 `rendered`로 바꾸지 않는다.
- **제품 사진이 없을 때**: 사진을 새로 만들지 말고, jobs 파일에 있는 제품 URL을 확인하고 Muse에게 알린다.
- **J번호가 이미 쓰인 것 같을 때**: 렌더링하지 말고, J-TRACKER.md를 확인하고 Muse에게 알린다.
- **jobs 파일 내용이 비어 있을 때**: 추측해서 채우지 말고, Muse에게 알린다.
