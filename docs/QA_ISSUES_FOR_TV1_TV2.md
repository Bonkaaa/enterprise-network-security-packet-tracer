# BÁO CÁO LỖI & ĐIỂM CẦN CHỈNH SỬA GỬI THÀNH VIÊN 1 & THÀNH VIÊN 2 (QA AUDIT ĐỢT 1)

* **Nguồn kiểm thử:** `NETWORK_NHOM8_v1_Core.pkt` trên Cisco Packet Tracer 9.0.1
* **Người lập:** Thành viên 3 (QA, Testing & Docs Lead)
* **Ngày lập:** 30/11/2026

---

## 1. Danh sách lỗi kỹ thuật cần sửa trong bản `v2` (`NETWORK_NHOM8_v2_Security.pkt`)

| Mã lỗi | Mức độ | Thiết bị / Thành phần | Hiện trạng thực đo trên bản `v1` | Bằng chứng ảnh | Phụ trách sửa |
|:---:|:---:|---|---|---|---|
| **BUG-01** | **Nghiêm trọng (Blocker)** | `CoreSW-Nhom8` (`Vlan10`, `Vlan20`, `Vlan99`) | Đã tạo `HR-ACL`, `FIN-ACL`, `BLOCK-ATTACKER`, nhưng **chưa gắn `ip access-group ... in` vào bất kỳ SVI nào**. Kết quả: HR ping thông Finance (3/4), Finance ping thông HR (4/4), Attacker ping thông Server `192.168.50.12` (4/4). | `Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png`, `Hinh4.05`, `Hinh4.06`, `Hinh4.09` | **TV2** |
| **BUG-02** | **Cao** | `CoreSW-Nhom8` (`FIN-ACL`) | `FIN-ACL` mới chặn `Finance → HR` và SSH sang VLAN 50, **chưa có dòng chặn `Finance → IT` (`192.168.30.0/24`)** như đề cương nhóm (`Thiết kế mạng nhóm 8.pdf`). Kết quả: `FIN-PC1` ping `IT-PC1` thông (3/4). | `Hinh4.03_CoreSW_ACL.png`, `Hinh4.07_T04_Finance_to_IT_Check.png` | **TV2** *(chốt cùng TV1)* |
| **BUG-03** | **Cao** | `CoreSW-Nhom8` (`BLOCK-ATTACKER` & `Vlan99`) | `BLOCK-ATTACKER` chỉ có rule chiều nguồn `192.168.99.0/24 any` và nếu chỉ gắn `in` trên `Vlan99` thì **chưa chặn lưu lượng từ mạng nội bộ đi vào VLAN 99** (`IT-PC1` ping `192.168.99.10` nhận 4/4 reply). | `Hinh4.03_CoreSW_ACL.png`, `Hinh4.10_T07_Internal_to_Attacker_Check.png` | **TV2** |
| **BUG-04** | **Trung bình** | `WEB-Server` (`192.168.50.12`) & `DNS-Server` (`192.168.50.11`) | Dịch vụ **DNS đang OFF** (chưa có bản ghi tên miền nội bộ như `portal.nhom8.internal`); trang `index.html` trên `WEB-Server` vẫn là trang mặc định *"Welcome to Cisco Packet Tracer"*. | `Hinh4.08a_T05_DNS_Service_Settings.png`, `Hinh4.08g_T05_HTTP_Browser.png` | **TV2** |
| **BUG-05** | **Thấp (Chuẩn hóa)** | `Configs/Access-SW1-Nhom8.txt`, `Access-SW2-Nhom8.txt`, `CoreSW-Nhom8` | File config Access Switch vẫn ghi `hostname Access-SW1` / `Access-SW2` (chưa đồng bộ thành `AccessSW1-Nhom8` / `AccessSW2-Nhom8`). `CoreSW-Nhom8` vẫn giữ `ip domain-name enterprise.lab` và `username ITADMIN` (cần thống nhất giữ hay đổi sang `nhom8.internal` / `itadmin` theo `PROJECT_PLAN.md`). | `Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png`, `Configs/Access-SW*.txt` | **TV2 & TV1** |
| **DOC-01** | **Trung bình (Học thuật)** | Repo tài liệu (`Thiết kế mạng nhóm 8.pdf`, PDF gốc EsosaSEC) | File `Thiết kế mạng nhóm 8.pdf` còn dòng *"Dự án ăn cắp: https://github.com/EsosaSEC/..."* và repo vẫn để nguyên file PDF tiếng Anh gốc của tác giả tham khảo — cần gỡ bỏ/sửa thành mục "Tài liệu tham khảo" trước khi nộp bài. | `Thiết kế mạng nhóm 8.pdf` trang 1 | **TV1** |

---

## 2. Bộ lệnh Cisco IOS đề xuất để TV2 xử lý nhanh BUG-01, BUG-02, BUG-03 trên `CoreSW-Nhom8`

TV2 mở `NETWORK_NHOM8_v1_Core.pkt` trên **Packet Tracer 9.0.1**, lưu thành `NETWORK_NHOM8_v2_Security.pkt`, sau đó dán đoạn lệnh dưới đây vào CLI của `CoreSW-Nhom8`:

```cisco
enable
configure terminal

! 1. Cập nhật FIN-ACL bổ sung chặn Finance -> IT (nếu nhóm giữ ca T04 theo đề cương)
ip access-list extended FIN-ACL
 15 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
exit

! 2. Tạo ACL chặn chiều vào VLAN 99 để cô lập Attacker hoàn toàn 2 chiều
ip access-list extended BLOCK-TO-ATTACKER
 deny ip any 192.168.99.0 0.0.0.255
 permit ip any any
exit

! 3. Gắn đầy đủ ACL vào các SVI tương ứng (FIX BUG-01 & BUG-03)
interface Vlan10
 ip access-group HR-ACL in
exit
interface Vlan20
 ip access-group FIN-ACL in
exit
interface Vlan99
 ip access-group BLOCK-ATTACKER in
 ip access-group BLOCK-TO-ATTACKER out
exit

end
write memory
```

### Checklist việc còn lại trên giao diện Packet Tracer cho TV2:
1. Mở **`DNS-Server`** (`192.168.50.11`) → tab **Services → DNS** → chọn **ON** → thêm bản ghi A Record: `portal.nhom8.internal` → `192.168.50.12` (và kiểm tra các PC đã điền DNS Server = `192.168.50.11`).
2. Mở **`WEB-Server`** (`192.168.50.12`) → tab **Services → HTTP** → sửa `index.html` có tiêu đề `"HE THONG MANG NOI BO - NHOM 8"`.
3. Đổi `hostname AccessSW1-Nhom8` và `hostname AccessSW2-Nhom8` đồng bộ giữa CLI và file trong `Configs/`.
4. Bấm **Save** thành `NETWORK_NHOM8_v2_Security.pkt`, đồng bộ lại các file trong `Configs/` rồi đẩy lên GitHub/Drive để TV3 chạy nghiệm thu đợt 2 (lúc đó toàn bộ T01–T13 và Simulation Mode dấu X đỏ sẽ PASS 100%).

---

## 3. Mẫu tin nhắn ngắn gửi vào nhóm Zalo (Copy gửi luôn)

> Chào mọi người, mình (TV3) vừa chạy kiểm thử đợt 1 xong trên `NETWORK_NHOM8_v1_Core.pkt` và đã push bộ 32 ảnh minh chứng + bảng kết quả lên nhánh `feat/tv3-qa-docs` (Fork).
>
> **Kết quả kiểm tra nhanh bản v1:**
> - **Đã PASS (5/11):** Ping cùng VLAN (T01), SSH IT/Mgmt (T08), chặn SSH/Telnet trái phép (T09), Ping Internet `8.8.8.8` + NAT/PAT trên EdgeRouter (T10), chặn Attacker ra Internet (T11). Phần hạ tầng Core + NAT của TV1 chạy rất ổn.
> - **Đang FAIL cần TV2 xử lý trong bản v2 (6/11):**
>   1. `HR-ACL`, `FIN-ACL`, `BLOCK-ATTACKER` đã viết trên `CoreSW-Nhom8` nhưng **chưa gắn `ip access-group` vào `Vlan10`, `Vlan20`, `Vlan99`** nên HR↔Finance và Attacker→Server vẫn ping thông.
>   2. `FIN-ACL` chưa có dòng chặn `Finance → IT` (nhóm chốt lại là chặn theo đề cương nhé).
>   3. VLAN 99 cần gắn thêm chiều `out` để chặn luôn chiều Nội bộ → Attacker.
>   4. DNS Server đang OFF và trang HTTP vẫn là trang mặc định của Cisco.
>   5. Ngoài ra trước khi nộp nhớ dọn dòng *"Dự án ăn cắp"* trong file `Thiết kế mạng nhóm 8.pdf` và file PDF tiếng Anh gốc trong repo nhé.
>
> Mình đã ghi sẵn bộ lệnh sửa chuẩn cho TV2 trong file `docs/QA_ISSUES_FOR_TV1_TV2.md` — TV2 copy-paste vài phút là xong bản `v2`, gửi lại để mình chạy nốt Simulation Mode (dấu X đỏ) và chốt `NETWORK_NHOM8_FINAL.pkt` nhé!
