# Block Five 회사 사이트 — blockfive.kr

앱 만드는 스튜디오 사이트. 순수 HTML/CSS, 빌드 없음, GitHub Pages(main, root) 자동 배포.

```
index.html              # 홈 — 스튜디오 소개 · 앱(원포투·행테·고민장터·타로알람) · 처리방침 목록
onefortwo/index.html    # 원포투 제품 페이지
onefortwo/privacy.html  # 원포투 개인정보 처리방침 (정본 = fortwo 저장소 lib/screens/more/legal_screen.dart, 같은 문안)
onefortwo/terms.html    # 원포투 이용약관
onefortwo/delete.html   # 원포투 계정 삭제 요청(Play 데이터 안전 양식의 '계정 삭제 요청 URL', 10-17 v1.2)
appfinder/index.html    # 내부 도구 — 앱 키워드 판정기(맥스 방식: 검색어 → 상위 앱 평점 수·출시일 → 빈자리 판정). 홈에서 링크하지 않음, noindex
app-ads.txt             # 애드몹 — 한 계정, 모든 앱 공용(스토어의 개발자 웹사이트를 blockfive.kr로)
assets/site.css         # 공용 스타일 · assets/onefortwo/ 스크린샷
```

새 앱은 `<앱>/index.html` 폴더 하나로 늘린다. 사도돼는 출시하지 않으므로 싣지 않는다.
