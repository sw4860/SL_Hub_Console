# SL_Hub_Console

`SL Hub` 외부 접속용 고정 링크 Redirector (GitHub Pages + GitHub Gist + Cloudflare Quick Tunnel).

## 설정 방법 (최초 1회)
1. **Secret Gist 생성** (`https://gist.github.com`):
   - 파일명: `tunnel.json`
   - 초기 내용: `{"url": ""}`
   - 생성 후 주소창 끝의 `GIST_ID` 복사
2. **GitHub Personal Access Token 생성** (`Fine-grained` 또는 `Classic`에서 `gist` 권한만 체크)
3. **GitHub Pages 배포**:
   - 이 폴더의 `index.html`에서 `REPLACE_WITH_YOUR_GIST_ID`를 위 `GIST_ID`로 변경
   - 새 GitHub 레포 `sw4860/SL_Hub_Console`에 푸시 후 Settings → Pages → `main` 브랜치 활성화
   - 고정 링크: `https://sw4860.github.io/SL_Hub_Console/`
4. **PC의 `SL_Hub.exe` → `터널 · PIN 설정`**:
   - 접속 PIN 설정 (외부 보안 필수)
   - 고정 링크, Gist ID, GitHub Token 입력 후 저장 → 자동 연결 완료
