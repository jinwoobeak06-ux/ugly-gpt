# ugly gpt

<img src="icon.png" width="96" align="right">

Claude 없이 **내 컴퓨터에서 혼자 돌아가는 AI**. 대화하고, 스크립트를 짜고, 게임·앱을 만들어서 바로 실행해 줘요.

## 바로 써보기
👉 **https://jinwoobeak06-ux.github.io/ugly-gpt/** (Chrome / Edge 최신 버전)

처음 한 번은 AI 모델을 내려받아요(고퀄 약 5GB / 빠름 약 2.5GB). 그다음부터는 바로 켜져요.

## 모드 (왼쪽 위 ugly gpt ▾)
- 💎 **고퀄** — Qwen3 8B, 앱을 가장 잘 만듦 (그래픽 메모리 8GB 이상)
- ⚡ **빠름** — Qwen3 4B, 대답이 빠름
- 🧩 **코드 전용** — AI 모델 없이 코드 규칙으로만 대답 (다운로드 없음)

## 기능
- 💬 무엇이든 대화, 답하는 중간에 ■ 멈추기
- 📜 스크립트·코드 파일 만들기 + 다운로드
- 🎮 게임·앱 만들기 → 대화창 안에서 바로 실행 (기획 → 제작 → 다듬기 → 오류 자동 수정)
- 📱 내 앱: 만든 앱 저장·다시 열기·다운로드
- 🔗 앱 연결: 만든 앱끼리 데이터 공유·메시지·서로 열기 (`UG.share / UG.get / UG.on / UG.send / UG.onMessage / UG.open`)
- ⚙ 설정: 이름·로고·색·글자 크기·AI 지시문·기능 켜고 끄기·대답 추가, 설정 내보내기/불러오기
- </> 코드: ugly gpt 자기 코드를 옆에서 보고 고치기 (💾 적용하면 바로 바뀜, ↺ 원래대로 / 주소 끝 `#original`로 복구)

## 윈도우 프로그램
- **[ugly-gpt-light-windows.zip](download/ugly-gpt-light-windows.zip)** — 가벼운 버전 (윈도우 WebView2 사용)
- **ugly-gpt-windows.zip** — 화면 엔진 내장 버전 → [Releases](../../releases)

압축을 풀고 `ugly gpt.exe` 실행. 처음에 보안 경고가 뜨면 **추가 정보 → 실행**.

## 폴더
- `index.html` — 웹 버전 (GitHub Pages)
- `desktop/` — 윈도우 프로그램(Electron) 소스

## 필요 사항
AI 모드는 WebGPU를 지원하는 그래픽카드가 필요해요. 안 되면 자동으로 🧩 코드 전용 모드로 켜져요.
