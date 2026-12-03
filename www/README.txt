KUM2US 사이트 확장 파일

[배포 방법]
1. 압축을 푼 뒤 모든 HTML 파일과 robots.txt, sitemap.xml을 기존 사이트의 www 폴더에 업로드합니다.
2. 기존 www/index.html을 이 패키지의 index.html로 교체합니다.
3. images 폴더와 videos 폴더는 기존 폴더를 그대로 유지합니다. 이 패키지에는 기존 사진·영상 파일을 포함하지 않았습니다.
4. GitHub에 반영하고 Cloudflare Pages 배포가 완료되면 각 페이지를 확인합니다.

[파일 목록]
- index.html: 기존 지도·도시 팝업·사진/영상 기능 + 여행 준비(렌터카 가이드) 및 지역별 상세 가이드 링크
- rental-car.html: 일본 렌터카 이용 방법, 한국과 다른 운전 규칙, 지역별 렌터카 안내 (단계별·규칙별 도해 삽화 포함)
- sapporo.html, tokyo.html, kansai.html, north-kyushu.html, south-kyushu.html, miyakojima.html: 지역별 상세 가이드
- about.html, privacy.html, contact.html, sitemap.html: 사이트 기본 페이지
- sitemap.xml, robots.txt: 검색엔진 안내 파일

[배포 전 반드시 확인할 사항]
- contact.html에 실제 운영자 이메일 또는 문의 채널을 추가하세요. 임의 주소는 넣지 않았습니다.
- privacy.html은 현재 확인 가능한 사이트 기능을 기준으로 작성한 초안입니다. 실제로 Google Analytics, Cloudflare Web Analytics, 폼, 기타 추적 도구를 사용한다면 해당 처리 내용을 추가해야 합니다.
- 지역별 사진/후기는 기존 메인 지도에 등록된 도시별 미디어를 안내하도록 연결했습니다. 새 페이지에 실제 촬영 사진을 별도 배치하려면 사진 파일을 images 폴더에 올리고 해당 파일 경로를 추가해야 합니다.
- 여행 교통편, 시설 운영시간, 입장료, 화산·해양 안전 정보는 변경될 수 있으므로 출발 전 공식 사이트에서 확인하세요.
