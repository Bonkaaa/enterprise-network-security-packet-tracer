# NHẬT KÝ THEO DÕI LỖI QA (AUDIT ĐỢT 1 → XÁC MINH ĐÓNG LỖI ĐỢT 2)

* **Phiên bản Audit đợt 1:** `NETWORK_NHOM8_v1_Core.pkt` (30/11/2026)
* **Phiên bản Nghiệm thu đợt 2:** `NETWORK_NHOM8_v2_Security.pkt` → chốt `NETWORK_NHOM8_FINAL.pkt` (14/12/2026)
* **Người kiểm thử:** Thành viên 3 — Nguyễn Hữu Linh (MSSV: 20237455)

---

## 1. Bảng theo dõi trạng thái toàn bộ các lỗi đã phát hiện

| Mã lỗi | Mức độ | Đối tượng | Mô tả lỗi ở Đợt 1 (`v1`) | Trạng thái Đợt 2 (`FINAL`) | Bằng chứng xác minh |
|:---:|:---:|---|---|:---:|---|
| **BUG-01** | **Nghiêm trọng** | `CoreSW-Nhom8` (`Vlan10`, `20`, `99`) | Đã khai báo ACL nhưng chưa gắn `ip access-group` lên các SVI → HR↔Finance và Attacker→Server ping lọt. | **ĐÃ SỬA & VERIFIED** *(lưu ý PT-BUG-3560 bên dưới)* | `V2_01`, `V2_02`, `V2_05`, `V2_08`, `V2_10`, `V2_11` |
| **BUG-02** | **Cao** | `CoreSW-Nhom8` (`FIN-ACL`) | `FIN-ACL` thiếu dòng chặn `Finance → IT` (`192.168.30.0/24`). | **ĐÃ SỬA & VERIFIED** (`4 match(es)`) | `V2_02_T03_T04_Finance_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **BUG-03** | **Cao** | `CoreSW-Nhom8` (`Vlan99 out`) | Chỉ chặn chiều ra của VLAN 99, chưa chặn chiều Nội bộ → Attacker (`IT-PC1` ping `.99.10` nhận 4/4). | **ĐÃ SỬA & VERIFIED** (`BLOCK-TO-ATTACKER out`, `4 match(es)`) | `V2_06_T07_Internal_to_Attacker_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **BUG-04** | **Trung bình** | `DNS-Server` & `WEB-Server` | Dịch vụ DNS đang OFF; trang HTTP dùng mẫu mặc định Cisco Packet Tracer. | **ĐÃ SỬA & VERIFIED** (`portal.nhom8.internal` → `.50.12`, trang web Nhóm 8) | `V2_03_T05_DNS_Lookup_FTP.png`, `V2_04_T05_HTTP_Portal_Nhom8.png` |
| **BUG-05** | **Thấp** | `AccessSW1/2` & `CoreSW` | Hostname AccessSW còn là `Access-SW1/2`; `CoreSW` dùng `enterprise.lab`. | **ĐÃ SỬA & VERIFIED** (`AccessSW1-Nhom8`, `AccessSW2-Nhom8`, `nhom8.internal`) | `V2_09_AccessSW_Hostnames.png`, `Configs/CORE-SW-Nhom8.txt` |
| **DOC-01** | **Trung bình** | Repo tài liệu | File `Thiết kế mạng nhóm 8.pdf` còn cụm từ nhạy cảm và file PDF gốc EsosaSEC vẫn nằm trong repo. | **CẦN TV1 DỌN TRƯỚC KHI NỘP** | Rà soát thư mục gốc trước ngày nộp cuối |

---

## 2. Phát hiện kỹ thuật quan trọng về phần mềm mô phỏng (`PT-BUG-3560`)

Trong quá trình nghiệm thu đợt 2 trên `NETWORK_NHOM8_v2_Security.pkt` bằng **Cisco Packet Tracer 9.0.1**, QA xác nhận một **lỗi tồn tại cố hữu của trình mô phỏng Cisco Packet Tracer (8.x / 9.0) trên Switch Layer 3 Catalyst 3560 (IOS `12.2(37)SE1`)**:

* **Hiện tượng:** Khi áp dụng lệnh `ip access-group <NAME> in/out` lên giao diện ảo **SVI (`interface Vlan10`, `Vlan20`, `Vlan99`)**, bộ lọc hoạt động chính xác 100% trong phiên làm việc hiện tại, nhưng Packet Tracer **không ghi dòng lệnh này vào `running-config` / NVRAM**. Khi đóng và mở lại tệp `.pkt` (hoặc chuyển sang máy khác mở), 4 dòng gắn `ip access-group` trên SVI bị mất trắng dù các tập luật ACL và mọi cấu hình khác vẫn còn nguyên.
* **Giải pháp vận hành & bảo vệ đồ án:**
  1. Giữ nguyên kiến trúc SVI trên Catalyst 3560 đúng với thiết kế đã báo cáo.
  2. Chuẩn bị sẵn tệp script 10 dòng tại [`Configs/APPLY-SVI-ACL-ON-OPEN.txt`](../../Configs/APPLY-SVI-ACL-ON-OPEN.txt).
  3. Trước mọi phiên kiểm thử hoặc **trước giờ Live Demo bảo vệ**, mở `NETWORK_NHOM8_FINAL.pkt` → mở tab CLI của `CoreSW-Nhom8` → dán 10 dòng trong `APPLY-SVI-ACL-ON-OPEN.txt` (mất ~3 giây) để kích hoạt đầy đủ 4 liên kết SVI ACL.
