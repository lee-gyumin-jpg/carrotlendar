캐럿린더 PWA 설치 파일

구성
- index.html: 앱 시작 파일
- carrotlendar.html: 기존 파일명으로 실행할 수 있는 동일 앱 파일
- manifest.webmanifest: 홈 화면 설치 설정
- service-worker.js: 오프라인 실행 및 캐시
- icon-192.png / icon-512.png: 앱 아이콘

설치 방법
1. 이 폴더의 파일을 모두 HTTPS를 지원하는 웹 호스팅에 업로드합니다.
2. 업로드된 주소에서 index.html을 갤럭시 Chrome으로 엽니다.
3. Chrome 메뉴(⋮)에서 '앱 설치' 또는 '홈 화면에 추가'를 선택합니다.
4. 설치 후 홈 화면의 캐럿린더 아이콘으로 실행합니다.

중요
- PWA 설치와 오프라인 기능은 HTTPS 주소(또는 localhost)에서 작동합니다.
- 파일을 휴대폰에서 직접 여는 file:// 방식만으로는 PWA 설치가 되지 않습니다.
- 기존 HTML 파일을 로컬 파일로 사용하며 저장한 localStorage 데이터는 새 웹 주소의 데이터와 자동으로 합쳐지지 않습니다.
- 일정 데이터는 현재 브라우저의 localStorage에 저장됩니다. 브라우저 데이터 삭제 또는 기기 변경 전 백업에 유의하세요.
