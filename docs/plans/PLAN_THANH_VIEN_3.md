# KẾ HOẠCH CHI TIẾT CHO THÀNH VIÊN 3 (QA, TESTING & DOCUMENTATION LEAD)
## Vai trò: Kỹ sư Kiểm thử, Soạn thảo Báo cáo & Thuyết trình (QA, Testing & Docs Lead)
**Thành viên thực hiện:** Nguyễn Hữu Linh (MSSV: 20237455)  
**Đề tài:** Thiết kế và mô phỏng hệ thống mạng doanh nghiệp an toàn sử dụng VLAN, Inter-VLAN Routing và ACL trên Cisco Packet Tracer  
**Tài liệu tham chiếu:** [`PROJECT_PLAN.md`](PROJECT_PLAN.md) | [`PLAN_THANH_VIEN_1.md`](PLAN_THANH_VIEN_1.md) | [`PLAN_THANH_VIEN_2.md`](PLAN_THANH_VIEN_2.md) | File chốt cuối: [`NETWORK_NHOM8_FINAL.pkt`](../../NETWORK_NHOM8_FINAL.pkt)

---

## TRẠNG THÁI HOÀN THÀNH TOÀN BỘ 5 GIAI ĐOẠN (100% HOÀN TẤT)

### GIAI ĐOẠN 0: CHUẨN BỊ MÔI TRƯỜNG & QUY TRÌNH KIỂM THỬ
* [x] Cài đặt **Cisco Packet Tracer 9.0.1 (64-bit)** đồng bộ phiên bản với TV1 & TV2.
* [x] Fork repo nhóm, thiết lập chuẩn `origin` (Fork) & `upstream` (repo TV1), làm việc trên nhánh riêng (`feat/tv3-qa-docs` đã merge PR #1; nhánh chốt `feat/tv3-final-qa`).
* [x] Chuẩn hóa **Ma trận kiểm thử T01–T13** tại [`docs/qa/TEST_MATRIX_NHOM8.md`](../qa/TEST_MATRIX_NHOM8.md).

### GIAI ĐOẠN 1: KIỂM THỬ AUDIT ĐỢT 1 (`NETWORK_NHOM8_v1_Core.pkt` — 30/11/2026)
* [x] Chạy thực đo T01–T11 trên bản `v1`: xác nhận 5/11 PASS (Core, SSH, NAT/PAT) và phát hiện 6/11 FAIL (`BUG-01..BUG-05`).
* [x] Lưu đủ 32 ảnh minh chứng đợt 1 tại `docs/qa/evidence/` và gửi báo cáo lỗi kèm bộ lệnh sửa cho TV1/TV2 tại [`docs/qa/QA_ISSUES_FOR_TV1_TV2.md`](../qa/QA_ISSUES_FOR_TV1_TV2.md).

### GIAI ĐOẠN 2: NGHIỆM THU ĐỢT 2 (`v2` → `FINAL` — 14/12/2026)
* [x] Tiếp nhận `NETWORK_NHOM8_v2_Security.pkt` từ TV2; phát hiện và ghi nhận bug mất SVI `ip access-group` khi reload của Catalyst 3560 trên Packet Tracer 9.0.1 (`PT-BUG-3560`), tạo sẵn script nạp nhanh [`Configs/APPLY-SVI-ACL-ON-OPEN.txt`](../../Configs/APPLY-SVI-ACL-ON-OPEN.txt).
* [x] Chạy kiểm thử nghiệm thu toàn bộ **T01–T13**: **đạt 13/13 PASS (100%)**, bao gồm `nslookup` + `http://portal.nhom8.internal`, bộ đếm `matches` trên cả 5 ACL (`V2_08`), **Simulation Mode dấu X đỏ + hộp thoại Layer 3 `HR-ACL` drop (`V2_10`–`V2_12`)** và **kiểm chứng bật/tắt ACL 3 trạng thái (`V2_13`)**.
* [x] Lưu đủ 13 ảnh nghiệm thu đợt 2 tại `docs/qa/evidence_v2/` và chốt bản mô phỏng cuối **`NETWORK_NHOM8_FINAL.pkt`**.

### GIAI ĐOẠN 3: BÁO CÁO KỸ THUẬT FINAL (WORD & LATEX)
* [x] Ghép hoàn chỉnh quyển Báo cáo Word **đủ 5 chương** (tích hợp bản thảo Chương 1–2 TV1, Chương 3 TV2, Chương 4–5 hoàn chỉnh TV3 kèm ảnh `evidence` & `evidence_v2`, đầy đủ thông tin GVHD Nguyễn Đình Hân, Lớp 174392 và 3 thành viên) tại [`docs/report/BaoCao_KyThuat_Nhom8_TV3.docx`](../report/BaoCao_KyThuat_Nhom8_TV3.docx).
* [x] Xuất sẵn mã nguồn **LaTeX Chương 4 & Chương 5** tại [`docs/report/CHUONG_4_5_LATEX_FOR_LETX.tex`](../report/CHUONG_4_5_LATEX_FOR_LETX.tex) để copy nhanh sang dự án LaTeX chung của nhóm trên `letx.app`.

### GIAI ĐOẠN 4: SLIDE BẢO VỆ, KỊCH BẢN DEMO & TỔNG DUYỆT
* [x] Nâng cấp bộ Slide thuyết trình **17 trang 16:9 bản FINAL (13/13 PASS)** kèm ảnh Simulation X đỏ, Layer 3 PDU Drop, `portal.nhom8.internal`, bộ đếm ACL `matches` và T13 toggle 3 pha tại [`docs/report/Slide_BaoVe_Nhom8.pptx`](../report/Slide_BaoVe_Nhom8.pptx).
* [x] Cập nhật [`docs/report/KICH_BAN_DEMO_VA_QA.md`](../report/KICH_BAN_DEMO_VA_QA.md) bổ sung quy trình dán 10 dòng `APPLY-SVI-ACL-ON-OPEN.txt` trước giờ demo và câu hỏi vấn đáp số 13 về lỗi SVI reload trên Packet Tracer.
* [ ] Chép `NETWORK_NHOM8_FINAL.pkt` và `APPLY-SVI-ACL-ON-OPEN.txt` sang đủ 3 laptop thành viên, tổng duyệt thuyết trình & Live Demo trước ngày bảo vệ.
