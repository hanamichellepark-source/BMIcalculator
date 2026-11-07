BMI Concierge - GitHub Pages 올리는 법

1) github.com 에서 New repository (이름 예: bmi-app, Public) 만들기
2) 이 폴더 안의 파일 전체(index.html, manifest.webmanifest, sw.js, .nojekyll, icons 폴더)를 저장소 맨 위에 업로드
   (웹에서 "Add file > Upload files" 로 끌어다 놓기 → Commit)
3) Settings > Pages > Source: "Deploy from a branch", Branch: main / (root) > Save
4) 1~2분 뒤 https://<내아이디>.github.io/<저장소이름>/ 주소가 생김
5) 폰 브라우저로 그 주소 열기
   - iPhone: Safari > 공유 > 홈 화면에 추가
   - Android: Chrome > ⋮ > 앱 설치 / 홈 화면에 추가

앱을 수정해서 업데이트할 때: index.html 을 새 파일로 덮어쓰고, sw.js 의 VERSION 숫자를 하나 올리기 (bmi-concierge-v2 ...)
