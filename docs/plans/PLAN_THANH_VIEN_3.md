# KẾ HOẠCH CHI TIẾT CHO THÀNH VIÊN 3 (QA, TESTING & DOCUMENTATION LEAD)
## Vai trò: Kỹ sư Kiểm thử, Soạn thảo Báo cáo & Thuyết trình (QA, Testing & Docs Lead)
**Đề tài:** Thiết kế và mô phỏng hệ thống mạng doanh nghiệp an toàn sử dụng VLAN, Inter-VLAN Routing và ACL trên Cisco Packet Tracer  
**Tài liệu tham chiếu:** [`PROJECT_PLAN.md`](PROJECT_PLAN.md) | [`PLAN_THANH_VIEN_1.md`](PLAN_THANH_VIEN_1.md) | File kiểm thử đợt 1: [`NETWORK_NHOM8_v1_Core.pkt`](../../NETWORK_NHOM8_v1_Core.pkt)

---

## TỔNG QUAN TRÁCH NHIỆM CỦA THÀNH VIÊN 3

Là **Thành viên 3**, bạn đảm nhiệm vai trò **đảm bảo chất lượng (QA)**, thu thập bằng chứng kiểm thử thực tế trên Cisco Packet Tracer (Realtime Mode & Simulation Mode), tổng hợp quyển **Báo cáo kỹ thuật hoàn chỉnh**, thiết kế **Slide bảo vệ đồ án** và điều phối **kịch bản Live Demo & Vấn đáp**.

Công việc của bạn gồm **5 Giai đoạn**:
1. **Giai đoạn 0:** Chuẩn bị môi trường Packet Tracer 9.0.1, đồng bộ Git nhánh riêng `feat/tv3-qa-docs` và chuẩn hóa ma trận kịch bản kiểm thử.
2. **Giai đoạn 1:** Kiểm thử đánh giá hiện trạng (Audit đợt 1) trên bản `NETWORK_NHOM8_v1_Core.pkt`, thu thập ảnh minh chứng và lập báo cáo lỗi gửi TV1/TV2.
3. **Giai đoạn 2:** Kiểm thử nghiệm thu (Regression & Simulation Test đợt 2) ngay khi TV2 bàn giao `NETWORK_NHOM8_v2_Security.pkt`, chốt bản `NETWORK_NHOM8_FINAL.pkt`.
4. **Giai đoạn 3:** Hoàn thiện **Chương 4 & Chương 5**, ghép Chương 1–2 (TV1) và Chương 3 (TV2) vào quyển Báo cáo Word chuẩn học thuật và xuất PDF.
5. **Giai đoạn 4:** Hoàn thiện Slide thuyết trình (16–18 slide), kịch bản Demo trực tiếp và tổng duyệt vấn đáp cùng cả nhóm.

---

## GIAI ĐOẠN 0: CHUẨN BỊ MÔI TRƯỜNG & QUY TRÌNH KIỂM THỬ

* [x] Cài đặt **Cisco Packet Tracer 9.0.1 (64-bit)** đồng bộ phiên bản với nhóm trưởng (`9.0+`).
* [x] Fork repo nhóm và tạo nhánh làm việc riêng `feat/tv3-qa-docs` (`origin` trỏ Fork, `upstream` trỏ repo TV1).
* [x] Rà soát toàn bộ tài liệu thiết kế ([`PROJECT_PLAN.md`](PROJECT_PLAN.md), [`README.md`](../../README.md), `Configs/*.txt`) để phát hiện sớm mâu thuẫn chính sách trước khi chạy test.
* [x] Chuẩn hóa **Ma trận kiểm thử T01–T13** tại [`docs/qa/TEST_MATRIX_NHOM8.md`](../qa/TEST_MATRIX_NHOM8.md) và thư mục lưu ảnh chuẩn hóa [`docs/qa/evidence/`](../qa/evidence/).

---

## GIAI ĐOẠN 1: KIỂM THỬ ĐÁNH GIÁ BẢN `v1` (`NETWORK_NHOM8_v1_Core.pkt`)

* [x] Kiểm tra baseline hạ tầng: Topology, VLAN, Trunk 802.1Q, Routing Table, danh sách ACL, cấu hình SVI và IP thực tế của các máy trạm/Server.
* [x] Chạy thực tế các ca kiểm thử Realtime Mode:
  * **T01** (Cùng VLAN HR): **PASS** (4/4 reply).
  * **T02** (HR → Finance): **FAIL** — phát hiện ACL chưa gắn vào SVI `Vlan10`.
  * **T03** (Finance → HR): **FAIL** — phát hiện ACL chưa gắn vào SVI `Vlan20`.
  * **T04** (Finance → IT): **FAIL** — thiếu rule chặn IT trong `FIN-ACL` và chưa gắn SVI.
  * **T05** (Dịch vụ Server VLAN 50): **FAIL tổng hợp** (HTTP & FTP hoạt động bằng IP `192.168.50.12`, nhưng DNS đang OFF và chưa có tên miền nội bộ / trang web Nhóm 8).
  * **T06** (Attacker → Nội bộ/Server): **FAIL** — `BLOCK-ATTACKER` chưa gắn vào `Vlan99`.
  * **T07** (Nội bộ → Attacker): **FAIL** — `IT-PC1` ping `192.168.99.10` nhận 4/4 reply (chưa cô lập chiều vào).
  * **T08** (SSH từ IT & Management): **PASS** (`IT-PC1` và `MGMT-PC1` đăng nhập được `CoreSW-Nhom8#`).
  * **T09** (Chặn SSH/Telnet trái phép): **PASS** (`FIN-PC1` và `ATTACKER-PC` bị `% Connection refused`).
  * **T10** (Internet & NAT/PAT): **PASS** (`IT-PC1` ping `8.8.8.8` thông 100%, bắt được bảng `show ip nat translations` dịch `192.168.30.10 -> 203.0.113.2`).
  * **T11** (Chặn Attacker ra Internet): **PASS** (mất 4/4 gói).
* [x] Thu thập đủ **32 ảnh minh chứng sạch** trong [`docs/qa/evidence/`](../qa/evidence/) và thay thế bộ ảnh mẫu cũ trong [`docs/qa/Screenshots.md`](../qa/Screenshots.md).
* [x] Lập báo cáo lỗi kèm lệnh sửa cụ thể gửi TV1 & TV2 tại [`docs/qa/QA_ISSUES_FOR_TV1_TV2.md`](../qa/QA_ISSUES_FOR_TV1_TV2.md).

---

## GIAI ĐOẠN 2: KIỂM THỬ NGHIỆM THU BẢN `v2` & CHỐT `FINAL.pkt` (CHỜ TV2 BÀN GIAO)

* [ ] Nhận file `NETWORK_NHOM8_v2_Security.pkt` từ TV2 (đã gắn ACL vào SVI, bổ sung rule `Finance → IT`, cô lập 2 chiều VLAN 99, bật DNS + tùy biến HTTP, chuẩn hóa hostname AccessSW).
* [ ] Chạy lại toàn bộ các ca từng FAIL (`T02`, `T03`, `T04`, `T05` qua tên miền DNS, `T06`, `T07`) và chụp đè ảnh kết quả PASS mới kèm bộ đếm `show ip access-lists`.
* [ ] Chạy **T12 (Simulation Mode)**: Bắt gói tin PDU từ HR → Finance và từ Attacker → Server, chụp ảnh dấu **X đỏ** tại `CoreSW-Nhom8` và hộp thoại **PDU Information (OSI Model / Layer 3)** chứng minh ACL drop gói tin.
* [ ] Chạy **T13 (Bật/tắt ACL)**: Chứng minh sự thay đổi quyền truy cập khi gỡ/gắn lại `HR-ACL` trên `Vlan10` (hoàn nguyên cấu hình ngay sau khi chụp).
* [ ] Xác minh `write memory` trên toàn bộ thiết bị, đóng mở lại file xác nhận giữ nguyên cấu hình và lưu bản chốt **`NETWORK_NHOM8_FINAL.pkt`**.

---

## GIAI ĐOẠN 3: HOÀN THIỆN BÁO CÁO KỸ THUẬT WORD & XUẤT PDF

* [x] Dựng khung Báo cáo kỹ thuật hoàn chỉnh chuẩn học thuật tại [`docs/report/BaoCao_KyThuat_Nhom8_TV3.docx`](../report/BaoCao_KyThuat_Nhom8_TV3.docx) (A4, Times New Roman 13pt, lề chuẩn, Trang bìa, Mục lục, Danh mục hình/bảng).
* [x] Hoàn thiện nội dung **Chương 4 (Kịch bản kiểm thử, kết quả thực đo & phân tích)** chèn ảnh minh chứng thực tế từ `docs/qa/evidence/` và **Chương 5 (Kết luận, đánh giá hạn chế & hướng phát triển)**.
* [ ] Điền thông tin trường, khoa, giảng viên và họ tên/MSSV 3 thành viên vào trang bìa.
* [ ] Nhận bản cuối Chương 1–2 (TV1) và Chương 3 (TV2) ghép vào quyển báo cáo tổng, cập nhật lại ảnh & kết quả đợt 2 sau khi có `v2`.
* [ ] Rà soát chính tả, cập nhật Mục lục tự động (`Update Field`) trong Word và xuất file PDF nộp bài.

---

## GIAI ĐOẠN 4: HOÀN THIỆN SLIDE, KỊCH BẢN DEMO & TỔNG DUYỆT BẢO VỆ

* [x] Thiết kế bộ Slide thuyết trình 17 trang tại [`docs/report/Slide_BaoVe_Nhom8.pptx`](../report/Slide_BaoVe_Nhom8.pptx) (tỷ lệ 16:9, tích hợp sơ đồ & ảnh kiểm thử thực tế).
* [x] Soạn thảo kịch bản thuyết trình, luồng Live Demo 5 phút và bộ 12 câu hỏi vấn đáp tại [`docs/report/KICH_BAN_DEMO_VA_QA.md`](../report/KICH_BAN_DEMO_VA_QA.md).
* [ ] Cập nhật slide kết quả kiểm thử sau khi có ảnh Simulation Mode dấu X đỏ từ bản `v2`.
* [ ] Chép `NETWORK_NHOM8_FINAL.pkt` sang đủ 3 laptop thành viên và tổng duyệt chạy demo trước buổi bảo vệ.
