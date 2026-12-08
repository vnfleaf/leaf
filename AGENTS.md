# 리프 사주·타로 — AI 관리 안내

정적 사이트 하나에 두 서비스가 들어 있어요. 주소: https://vnfleaf.github.io/leaf/

## 구조
- index.html: 첫 화면(타로·사주 고르기와 바로가기)
- tarot/: 리프타로. 자세한 규칙은 tarot/AGENTS.md
- saju/: 리프사주. 자세한 규칙은 saju/AGENTS.md
- sitemap.xml: tarot/sitemap.xml과 saju/sitemap.xml을 묶은 목록. robots.txt가 이걸 가리켜요.
- img/: 첫 화면용 아이콘과 공유 이미지
- google469c92515e30dd31.html: 구글 Search Console 소유권 확인 파일. 지우지 마세요.
- .nojekyll: 지우지 마세요.

## 공통 규칙
- 두 서비스의 머리글에는 같은 '타로 | 사주' 탭(.svc)이 있어요. 한쪽을 바꾸면 다른 쪽도 맞춰 주세요.
- 사이트 이름은 '리프 사주·타로'(각 site.json의 name). 안에서는 리프타로, 리프사주라고 불러요.
- 구글 애널리틱스 G-3HVF644QE7을 모든 페이지에 넣어요. 타로·사주 화면은 주소(#)가 바뀔 때 page_view를 직접 보내요.
- 각 서비스의 데이터를 고친 뒤 그 폴더에서 `node tools/validate.mjs`와 `node tools/build-pages.mjs`를 실행하세요.
- 옛 주소(vnfleaf.github.io/moontarot/, /wolhasaju/)는 이 사이트로 자동으로 넘겨 주는 페이지만 남아 있어요.
