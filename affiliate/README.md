# elenamu.global — Muse + Codex 협업

계정: @elenamu.global (NAMU SERVICE)
마지막 확인된 J번호: J159 (2026-12-10, 거의日手帳2027)
다음 J번호: J160

## 역할 분담
- Muse: 제품 조사, 일본어 내레이션/캡션 작성, J번호 관리, 초안 검수, Instagram 업로드/예약, 성과 확인
- Codex: jobs/*.json 스펙을 보고 릴스 영상 렌더링 (ffmpeg / TTS / 이미지 합성 등 기존 파이프라인 사용)
- 사용자: Linktree에 J번호 링크 등록, 최종 초안 승인

## 흐름
1. Muse가 `jobs/J160.json` 같은 작업 파일을 만든다.
2. Codex가 그 파일을 읽고 `output/J160.mp4` (+ 커버 `output/J160-cover.jpg`)를 만든다.
3. Muse가 영상을 검수하고 사용자에게 초안을 보여준다.
4. 사용자 승인 후 Muse가 Instagram에 업로드/예약한다.

## 파일 규칙
- 작업 파일: `jobs/J<번호>.json`, status는 `ready` / `rendering` / `rendered` / `published`
- 영상: 1080x1920 세로, 약 10초, MP4
- 커버: 1080x1920 JPG/PNG
- 캡션은 jobs 파일 안의 `caption_ja`를 그대로 사용한다. 임의로 바꾸지 않는다.

## Codex에 넘길 지시문
`codex-prompt.md` 참고. Codex가 레포에 없을 때는 이 파일을 Codex 채팅에 붙여넣고, jobs 파일을 함께 전달한다.
