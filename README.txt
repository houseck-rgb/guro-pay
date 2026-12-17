[최우영스시 구로 후불결제앱 - 배포 안내]

1. GitHub에 새 저장소를 만듭니다 (예: gurolatepayment).
2. 이 폴더의 7개 파일(index.html, manifest.json, sw.js, icon-192.png, icon-512.png, apple-touch-icon.png, favicon.png)을
   전부 저장소 맨 위(루트)에 한 번에 업로드하고 Commit 합니다.
3. Vercel에서 그 저장소를 Import 하면 주소가 생깁니다 (예: gurolatepayment.vercel.app).
4. 태블릿·폰에서 주소로 들어가 "홈 화면에 앱 설치하기"를 누르세요.

- 관리자 비밀번호는 기존 앱과 같습니다.
- 메뉴·테이블 주문은 Firestore guro 전용 칸(guroMenuItems, guroTables 등)에 저장되어 어느 기기에서나 똑같이 보입니다.
