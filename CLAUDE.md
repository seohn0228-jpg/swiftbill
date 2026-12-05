# SwiftBill — 작업 규칙

- **대표(사용자)에게 하는 말은 무조건 한국어(해요체)로만 한다.** 툴 화면은 영어지만 설명·보고·질문은 전부 한국어로 쓴다. 영어 문구를 보여 줄 때는 뜻을 한국어로 풀어 준다.
- 짧고 쉽게, 결론 먼저. 전문 용어는 풀어서 쓴다.
- 사이트: GitHub Pages(main 브랜치), 주소 https://seohn0228-jpg.github.io/swiftbill/
- 설정: `index.html` 스크립트 맨 위 `CUSTOMER_CODES`(구매자 코드), `CHECKOUT_URL`(검롯 상품 주소).
- 작업 방식: `dev` 브랜치에서 고치고 시험한 뒤, 대표 확인을 받고 `main`에 합친다(사이트는 main으로 열림).
- 문의 메일: swiftbill26@gmail.com (index.html `CONTACT_EMAIL`과 정책 페이지 3개에 들어 있음). 환불: 구매 후 7일 안 전액(2026-11-26 대표 결정).
- 무료: 한 달 PDF 3회(2026-11-26 대표 결정). Pro: 검롯 라이선스 키, 기기 3대까지.
- 가격: 출시 기념가 $9(정가 $15). 화면에는 정가 대신 "40% 할인"으로 표시(2026-11-26 대표 결정, 검롯이 손님 나라 돈으로 바꿔 보여 줘서 줄 그은 $15와 섞이지 않게). 첫 구매 20건 또는 1~2달 뒤 12~15달러로 올릴지 정함.
- 검롯: 상품 SwiftBill Pro(id r_D8j14r5tISLeNkBdcCbg==, https://swiftbill4.gumroad.com/l/Pro, 계정 swiftbill26). 맞춤 랜딩 페이지 = marketing/landing.html, 2026-11-26 공개. 고칠 때 검롯 CLI(go로 빌드, 키는 환경 네트워크 시크릿 api.gumroad.com)로 page preview → publish → 실제 페이지에서 구매 버튼 눌러 결제 화면 확인. 되돌리기: products page clear.
- 방문 통계: GoatCounter(쿠키 없음, IP 저장 안 함, 추적 거부·GPC 브라우저는 안 셈). index.html `GOATCOUNTER_CODE`='swiftbill'(2026-11-27 켬, 대시보드 https://swiftbill.goatcounter.com, 계정 swiftbill26). 이벤트: export-free, export-pro, limit-hit, pro-window-*, checkout-click, pro-unlocked(인보이스 내용·키는 안 보냄). 결제 링크에 utm 꼬리표가 이어 붙음. 홍보 링크는 marketing/utm-links.md. **방문·클릭은 GoatCounter, 검롯 페이지 방문·구매·전환율은 검롯 Analytics 숫자만 쓴다(클릭 ≠ 구매).**
- 라이선스(2026-11-27 개편): Pro는 저장된 증거로만 판단(pro:true 무시). 관리자 키는 해시로 매번 확인. 검롯 키는 방문 때마다(10분에 1번까지) 재확인, 잘못된/환불/비활성 키는 Pro 끔, 서버·인터넷 오류로는 끄지 않음(마지막 확인 후 30일까지 오프라인 사용). 기기 등록(+1) 성공해야 Pro, 3대 넘으면 거절. 기기 수 초기화는 검롯 CLI `licenses decrement`로 대표 요청 시.
- 백업 브랜치: backup-2026-11-27(개편 전 사이트). Pro 기능: 백업(.json)·복원, 복제, 번호 이어 매기기, 같은 번호 저장 시 덮어쓰기.
- 서버 없는 한계(과장 금지): 코드 수정·검롯 요청 차단·시크릿 창/저장소 삭제로 무료 횟수·Pro를 완전히 막을 수 없음.
- 묶음(2026-11-27, 대표 결정 방법 B): 묶음 상품 Swift Freelancer Kit(id 51hSZcZ0TpRMp9nudAF_Aw==, https://swiftbill4.gumroad.com/l/kit, 14달러). `BUNDLE_PRODUCT_ID` 키도 받음, 묶음 키는 같은 사이트 공유 저장소 `swiftkit.license.v1`로 SwiftReceipt와 함께 Pro(기기는 브라우저당 1번). 공유 키는 바뀔 때만 다시 씀(탭끼리 무한 확인 방지). 위쪽 [Invoices | Receipts] 전환 버튼, 480px 이하 남은 횟수 표시 숨김, Pro 창에 묶음 안내. 바꾸기 전 백업 브랜치: backup-before-bundle-2026-11-27. SwiftReceipt 저장소(seohn0228-jpg/swiftreceipt)가 SwiftBill 저장 내용(swiftbill.doc/history/profile.v1)을 읽어 영수증을 만드므로 저장 형식을 바꾸면 그쪽도 확인.
- 사용자 피드백 반영(2026-12-02, Adam): ① 무료 횟수는 "문서마다 한 달에 1번"만 셈(같은 문서를 다시 내보내면 무료 — 브라우저는 인쇄 창 저장/취소를 알려 주지 않아서 이 방식으로 '취소해도 안 깎임'을 해결, flags.keys에 최근 60개 문서 지문) ② 카운터 '2/3 free exports this month'(툴팁: 매월 1일 초기화), Pro 창 '7-day full refund' ③ Save에 PRO 표시 + '초안은 브라우저에 자동 저장' 안내, 무료 Save 누르면 '작업은 안전' 문구 ④ New: 무료는 '다시 못 엽니다, 먼저 PDF로' 확인 창, Pro는 자동으로 Saved에 넣고 새로 시작 ⑤ 정책 링크가 미리보기에 덮여 안 눌리던 문제(1280·1440px) — 푸터를 grid 밖으로 옮김. 카운터는 660px 이하에서 숨김.
- 검색엔진 알림(2026-12-05): IndexNow 키 파일 `1631d4f8f20ec1fea7d324212517e9e7.txt`(SwiftBill·SwiftReceipt 폴더 각각). 새 페이지를 만들거나 크게 고치면 sitemap 주소를 IndexNow로 다시 보낸다: POST https://api.indexnow.org/indexnow (host seohn0228-jpg.github.io, key, keyLocation=https://seohn0228-jpg.github.io/<앱>/1631d4f8f20ec1fea7d324212517e9e7.txt, urlList). 2026-12-05 첫 제출: indexnow.org 202, Bing 200, 네이버 200. 구글은 IndexNow를 안 써서 서치 콘솔(대표)로. 공개 README(앱 링크·기능·무료/Pro) 작성. 저장소 설명·주제 태그는 이 작업 공간에서 바꿀 수 없어(설정 쓰기 차단) 대표가 GitHub About에서 입력.
