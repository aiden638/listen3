# 🎙️ 실시간 AI 버추얼 스트리머 방송 및 제어 플랫폼: 들어줘 (Listen to Me)

> **Node.js 8.10.0 및 npm 3.5.2 환경에서 100% 완벽히 호환 구동되는 초경량 제로 의존성(Zero-Dependency) 웹 아키텍처**

본 프로젝트는 AI 버추얼 스트리머와 실시간으로 소통하고 방송 화면 및 미디어 재생을 대시보드에서 원격 제어할 수 있는 고성능 방송 플랫폼입니다. 
학교 컴퓨터실 등 구버전 개발 환경(Node 8.10.0)에서도 에러 없이 즉시 구동될 수 있도록 **패키지 설치가 전혀 필요 없는 순수 바닐라 아키텍처**로 빌드되었습니다.

---

## ⚡ 1. 백엔드(FastAPI Server) 실행 방법

AI 대화 처리(Gemini API), 세션 메모리 요약 관리 및 방송 상태 동기화용 API 서버입니다.

```bash
# [1] backend 폴더로 이동
cd backend

# [2] 가상환경 활성화 (가상환경이 설치되지 않은 경우 최초 1회 생성 필요)
# 가상환경 생성: python -m venv .venv
source .venv/bin/activate

# [3] 필요한 라이브러리 설치 (최초 1회 실행)
pip install -r requirements.txt

# [4] 서버 실행
python main.py
```
* **백엔드 검증 주소**: `http://localhost:8000/docs` (FastAPI 공식 API 문서)
* *주의*: `.env` 파일 내에 올바른 `GEMINI_API_KEY`가 입력되어 있어야 AI가 원활히 작동합니다.

---

## 🎛️ 2. 프론트엔드 제어 화면(Controller Dashboard) 실행 방법

스트리머가 방송 백스테이지에서 장면 모드, 자막 크기, BGM 재생 구간, 캐릭터 노출 상태를 제어하는 화면입니다.

> 💡 **중요**: 의존성이 없는 순수 Node.js 내장 모듈 서버(`server.js`)가 내장되어 있어 **`npm install`을 할 필요가 없습니다!** 바로 아래 명령어를 실행하세요.

```bash
# [1] frontend 폴더로 이동
cd frontend

# [2] 패키지 다운로드 과정 없이 즉시 실행!
npm run dev
# 또는
node server.js
```
* **대시보드 접속 주소**: [http://localhost:5173](http://localhost:5173)

---

## 📺 3. 방송 송출 화면(Display Overlay / OBS 소스) 실행 방법

실제 관객들이 보는 화면으로, OBS Studio에 **브라우저 소스**로 추가하여 투명 투사 오버레이 화면으로 활용할 수 있습니다. 자막창과 아바타를 마우스 드래그로 원하는 크기와 장소에 자유롭게 배치 가능하며, 배치 구조는 브라우저 캐시(LocalStorage)에 자동 저장됩니다.

> 💡 **중요**: 프론트엔드와 마찬가지로 **`npm install`을 할 필요가 없습니다!** 바로 아래 명령어를 실행하세요.

```bash
# [1] display 폴더로 이동
cd display

# [2] 패키지 다운로드 과정 없이 즉시 실행!
npm run dev
# 또는
node server.js
```
* **방송 송출 오버레이 접속 주소**: [http://localhost:5174](http://localhost:5174)
* *안내*: 현대 브라우저의 소리 자동 재생 방지 정책(Auto-play Policy)으로 인해, 화면을 켠 후 첫 화면을 아무 곳이나 클릭해 오디오를 활성화하면 BGM이 정상 송출됩니다.

---

## 🕷️ 4. 외부 라이브 댓글 감지 모니터링기 실행 방법

위플랩(Weflab) 등 외부 플랫폼의 실시간 댓글을 백그라운드 브라우저로 감지하여 스트리머 서버로 전송하는 모듈입니다.

```bash
cd live_chat_to_input
pip install playwright
playwright install chromium
python weeplab_comment_monitor.py
```

---

## 💡 유용한 팁 & 트러블슈팅

### 1️⃣ "포트가 겹쳐서 막힌다" 혹은 "주소가 이미 사용 중" 에러가 뜰 때
이전 서버 인스턴스가 비정상 종료되어 포트(8000, 5173, 5174)를 점유하고 있을 때 해결하는 방법입니다.

```bash
# 8000포트(백엔드)를 점유 중인 프로세스 ID(PID) 조회
lsof -i :8000

# 확인된 PID 번호를 강제 종료 (예: PID 번호가 1234인 경우)
kill -9 1234
```

### 2️⃣ 코드가 수동으로 작동하는 핵심 원리 (Node 8.10.0 호환)
- **Vite/Webpack 빌드 제외**: Node 8.10.0에서는 최신 빌드 툴이 켜지지 않으므로, static 파일을 즉각 반환하는 초경량 내장 모듈 서버(`server.js`)를 통해 HTML/CSS/JS 파일을 브라우저로 직접 쏩니다.
- **인라인 SVG**: 인터넷이 안 되는 환경(학교 채점 컴퓨터 등)에서도 벡터 그래픽 아이콘들이 깨짐 없이 선명하게 표시됩니다.
- **LocalStorage 레이아웃 보존**: React의 복잡한 컴포넌트 생명주기를 바닐라 DOM 드래그 이벤트를 거쳐 LocalStorage와 완전 결합하여 영구적인 사용자 커스텀 레이아웃 배치를 실현했습니다.