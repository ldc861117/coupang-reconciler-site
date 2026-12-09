# 쿠팡 구매내역·증빙 엑셀 정리기 (Coupang Business Expense & Receipt Reconciler)

**100% 브라우저 로컬 처리**로 쿠팡 PC 웹(`mc.coupang.com`)의 분리배송 중복결제를 제거하고, 쿠팡캐시 차감 후 **실카드결제액**과 매출전표·현금영수증 링크를 **4개 시트 통합 엑셀(`.xls`) 및 UTF-8 BOM `.csv`**로 정리하는 크롬 확장 프로그램 공식 사이트 저장소입니다.

- 🧩 **Chrome 웹 스토어 공식 설치 (무료 시작)**: https://chromewebstore.google.com/detail/ogakjogenpophdfifgppijpebigeoinb
- 🔑 **평생 소장 Pro 라이선스 ($9.99 1회 결제)**: https://www.creem.io/payment/prod_tKQiIDyNB4t8cCWSuh557
- 🌐 **공식 제품 홈페이지**: https://coupang.metamirror.club/
- 🧮 **무료 쿠팡 분리배송 중복결제 & 1월 부가세 매입세액공제 자가진단기**: https://coupang.metamirror.club/coupang-split-delivery-vat-checker.html
- 📘 **2027년 1월 부가세 확정신고·홈택스 선택불공제 실무 가이드 & 미니 계산기**: https://coupang.metamirror.club/hometax-vat-guide.html
- 🔒 **개인정보처리방침 (서버 전송 ZERO)**: https://coupang.metamirror.club/privacy.html
- 💳 **14일 환불 정책**: https://coupang.metamirror.club/refund.html
- 📩 **고객지원**: `support@metamirror.club`

## 핵심 기능 (Why Korean Sole Proprietors & Accountants Use It)
1. **분리배송(로켓배송 다박스) 중복결제 원천 차단**: 동일 주문번호(`orderId`)가 여러 배송 카드로 나뉘어도 `[주문요약]` 시트에서는 결제액을 단 1회만 합산하고, `[품목상세]` 시트에 모든 개별 상품을 보존합니다.
2. **쿠팡캐시 차감 실카드결제액 자동 계산**: `주문총결제액 - 쿠팡캐시 사용액 = 실카드결제액` 공식으로 법인·사업자카드 청구서와 1원 단위까지 대사합니다.
3. **세무사 제출용 4-Sheet 통합 엑셀 & 한셀/Mac 엑셀 한글 완벽 호환**: `[주문요약]` · `[품목상세]` · `[증빙매칭]` · `[확인필요]`.
4. **업무용 / 개인용 1클릭 분리**: 개인 소비를 경비 합계에서 즉시 제외하고, 수령인 주소·전화번호·공동현관 비밀번호는 아예 읽지 않습니다.

---

### English Summary
A 100% client-side Chrome extension for Korean sole proprietors, startup finance teams, and tax accountants (`세무사`) to deduplicate Coupang split-delivery shipment cards, reconcile Coupang Cash deductions against corporate credit card statements, and export 4-sheet accounting Excel (`.xls`) & UTF-8 BOM CSV files locally without uploading any order data.
