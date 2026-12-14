# BỘ ẢNH MINH CHỨNG CẤU HÌNH & KIỂM THỬ — NHÓM 8 (ĐỢT 1: `NETWORK_NHOM8_v1_Core.pkt`)

Toàn bộ ảnh dưới đây được chụp trực tiếp trên **Cisco Packet Tracer 9.0.1** (ngày 30/11/2026) từ file `NETWORK_NHOM8_v1_Core.pkt` và lưu tại thư mục [`docs/qa/evidence/`](evidence/). Chi tiết phân tích PASS/FAIL xem tại [`docs/qa/TEST_MATRIX_NHOM8.md`](TEST_MATRIX_NHOM8.md) và danh sách lỗi cần TV2 khắc phục ở bản `v2` xem tại [`docs/qa/QA_ISSUES_FOR_TV1_TV2.md`](QA_ISSUES_FOR_TV1_TV2.md).

---

## 1. Kiến trúc mạng & Baseline cấu hình thiết bị

### 1.1. Sơ đồ Topology tổng thể (3 tầng: Edge/ISP — Core — Access)
![Topology tổng thể Nhóm 8](evidence/Hinh4.01_Topology_TongThe.png)

### 1.2. Bảng VLAN, cổng Trunk 802.1Q, Interface & Định tuyến trên `CoreSW-Nhom8`
![Bảng VLAN trên CoreSW-Nhom8](evidence/Hinh4.02_CoreSW_VLAN.png)
![Cổng Trunk 802.1Q trên CoreSW-Nhom8](evidence/Hinh4.02a_CoreSW_Trunk.png)
![Trạng thái các giao diện trên CoreSW-Nhom8](evidence/Hinh4.02_CoreSW_Interface_Baseline.png)
![Bảng định tuyến trên CoreSW-Nhom8](evidence/Hinh4.02b_CoreSW_Route.png)

### 1.3. Địa chỉ IP thực tế trên các máy trạm mẫu
![IPConfig HR-PC1](evidence/Hinh4.02_HR-PC1_IPConfig.png)
![IPConfig HR-PC2](evidence/Hinh4.02_HR-PC2_IPConfig.png)
![IPConfig IT-PC1](evidence/Hinh4.02_IT-PC1_IPConfig.png)

### 1.4. Danh sách ACL khai báo & bằng chứng SVI chưa gắn `ip access-group` (BUG-01)
![Danh sách ACL trên CoreSW-Nhom8](evidence/Hinh4.03_CoreSW_ACL.png)
![SVI trên CoreSW-Nhom8 chưa gắn ip access-group](evidence/Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png)

---

## 2. Kết quả kiểm thử từng kịch bản (T01 – T11)

### T01 — Kết nối cùng VLAN HR (`HR-PC1` → `HR-PC2`) — **PASS**
![T01 Ping cùng VLAN HR](evidence/Hinh4.04_T01_Ping_CungVLAN.png)

### T02 — Kiểm thử chặn HR → Finance (`HR-PC1` → `FIN-PC1`) — **FAIL (do BUG-01)**
![T02 HR ping Finance bị lọt do chưa gắn ACL](evidence/Hinh4.05_T02_HR_to_Finance_Blocked.png)

### T03 — Kiểm thử chặn Finance → HR (`FIN-PC1` → `HR-PC1`) — **FAIL (do BUG-01)**
![T03 Finance ping HR bị lọt do chưa gắn ACL](evidence/Hinh4.06_T03_Finance_to_HR_Blocked.png)

### T04 — Kiểm thử chặn Finance → IT (`FIN-PC1` → `IT-PC1`) — **FAIL (do BUG-01 & BUG-02)**
![T04 Finance ping IT bị lọt](evidence/Hinh4.07_T04_Finance_to_IT_Check.png)

### T05 — Kiểm thử dịch vụ máy chủ nội bộ VLAN 50 (HTTP, FTP, DNS) — **FAIL tổng hợp (HTTP/FTP đạt, DNS đang OFF)**
![IP cấu hình WEB-Server](evidence/Hinh4.08d_T05_Server_IP.png)
![Cấu hình dịch vụ HTTP](evidence/Hinh4.08_T05_HTTP_Service_Settings.png)
![Cấu hình dịch vụ DNS đang OFF](evidence/Hinh4.08a_T05_DNS_Service_Settings.png)
![Cấu hình dịch vụ TFTP](evidence/Hinh4.08b_T05_TFTP_Service_Settings.png)
![Cấu hình dịch vụ FTP](evidence/Hinh4.08c_T05_FTP_Service_Settings.png)
![IT-PC1 ping tới WEB-Server](evidence/Hinh4.08e_T05_IT_to_WEB_Server_Ping.png)
![IT-PC1 đăng nhập FTP thành công](evidence/Hinh4.08f_T05_FTP_Access.png)
![IT-PC1 mở Web Browser truy cập HTTP 192.168.50.12](evidence/Hinh4.08g_T05_HTTP_Browser.png)

### T06 — Kiểm thử cô lập Attacker → Nội bộ & Server (`ATTACKER-PC` → `WEB-Server`) — **FAIL (do BUG-01)**
![T06 Attacker ping Server bị lọt do chưa gắn BLOCK-ATTACKER](evidence/Hinh4.09_T06_Attacker_to_Internal_Blocked.png)

### T07 — Kiểm thử cô lập chiều ngược: Nội bộ → Attacker (`IT-PC1` → `ATTACKER-PC`) — **FAIL (do BUG-03)**
![T07 IT-PC1 ping Attacker-PC nhận 4/4 gói](evidence/Hinh4.10_T07_Internal_to_Attacker_Check.png)

### T08 — Quản trị SSHv2 hợp lệ từ IT & Management — **PASS**
![T08 SSH hợp lệ từ IT-PC1](evidence/Hinh4.11a_T08_SSH_IT_Allowed.png)
![T08 SSH hợp lệ từ MGMT-PC1](evidence/Hinh4.11b_T08_SSH_Mgmt_Allowed.png)

### T09 — Từ chối SSH & Telnet từ VLAN không được cấp quyền — **PASS**
![T09 Finance bị từ chối SSH và Telnet](evidence/Hinh4.12a_T09_SSH_Telnet_Finance_Denied.png)
![T09 Attacker bị từ chối SSH](evidence/Hinh4.12b_T09_SSH_Attacker_Denied.png)

### T10 — Truy cập Internet (`8.8.8.8`) & biên dịch NAT/PAT trên `EdgeRouter-Nhom8` — **PASS**
![T10 IT-PC1 ping 8.8.8.8 thành công](evidence/Hinh4.13_T10_Internet_Ping_IT.png)
![T10 Thống kê NAT Hits 4 trên EdgeRouter-Nhom8](evidence/Hinh4.13_T10_NAT_Translations_Statistics.png)
![T10 Bảng dịch địa chỉ NAT active trên EdgeRouter-Nhom8](evidence/Hinh4.13b_T10_NAT_Active_Translations.png)

### T11 — Chặn Attacker truy cập ra Internet (`8.8.8.8`) — **PASS**
![T11 Attacker bị chặn ra Internet 8.8.8.8](evidence/Hinh4.14_T11_Attacker_to_Internet_Blocked.png)
