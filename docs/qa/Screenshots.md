# BỘ ẢNH MINH CHỨNG CẤU HÌNH & KIỂM THỬ — NHÓM 8 (ĐỢT 1 `v1` & NGHIỆM THU ĐỢT 2 `FINAL`)

Toàn bộ ảnh dưới đây được chụp trực tiếp trên **Cisco Packet Tracer 9.0.1** bởi Thành viên 3 (Nguyễn Hữu Linh). Bảng đối chiếu kết quả chi tiết xem tại [`docs/qa/TEST_MATRIX_NHOM8.md`](TEST_MATRIX_NHOM8.md).

---

## PHẦN A. BỘ ẢNH NGHIỆM THU ĐỢT 2 — `NETWORK_NHOM8_FINAL.pkt` (13/13 PASS — 14/12/2026)

### A.1. Chặn di chuyển ngang HR ↔ Finance & Finance → IT (T02, T03, T04 — PASS)
![T02 HR ping Finance bị chặn 100%](evidence_v2/V2_01_T02_HR_to_Finance_Blocked.png)
![T03 & T04 Finance ping HR và IT bị chặn 100%](evidence_v2/V2_02_T03_T04_Finance_Blocked.png)

### A.2. Dịch vụ nội bộ DNS, FTP và Cổng thông tin Web Nhóm 8 (T05 — PASS)
![T05 nslookup portal.nhom8.internal và đăng nhập FTP](evidence_v2/V2_03_T05_DNS_Lookup_FTP.png)
![T05 Truy cập Web Browser http://portal.nhom8.internal hiển thị trang Nhóm 8](evidence_v2/V2_04_T05_HTTP_Portal_Nhom8.png)

### A.3. Cô lập VLAN 99 Attacker hai chiều & chặn ra Internet (T06, T07, T11 — PASS)
![T06 & T11 Attacker bị chặn 100% tới Server và Internet 8.8.8.8](evidence_v2/V2_05_T06_T11_Attacker_Blocked_All.png)
![T07 Chiều ngược IT-PC1 ping Attacker bị chặn 100%](evidence_v2/V2_06_T07_Internal_to_Attacker_Blocked.png)

### A.4. Hồi quy SSHv2, Internet, Bộ đếm ACL (`matches`) & Hostname AccessSW (T08, T10 — PASS)
![T08 & T10 IT-PC1 ping 8.8.8.8 và SSHv2 vào CoreSW-Nhom8#](evidence_v2/V2_07_T08_T10_IT_SSH_Internet.png)
![Bộ đếm matches trên toàn bộ 5 ACL của CoreSW-Nhom8](evidence_v2/V2_08_CoreSW_ACL_Matches.png)
![Đồng bộ hostname AccessSW1-Nhom8 và AccessSW2-Nhom8](evidence_v2/V2_09_AccessSW_Hostnames.png)

### A.5. Simulation Mode — Gói tin PDU bị hủy (dấu X đỏ) tại `CoreSW-Nhom8` (T12 — PASS)
![T12 Simulation Mode HR-PC1 gửi PDU sang FIN-PC1 bị dấu X đỏ tại CoreSW](evidence_v2/V2_10_T12_Simulation_HR_Fin_RedX.png)
![T12 PDU Information Layer 3 chứng minh HR-ACL deny và drop gói tin](evidence_v2/V2_11_T12_Simulation_PDU_Layer3_Drop.png)
![T12 Simulation Mode ATTACKER-PC gửi PDU sang WEB-Server bị dấu X đỏ tại CoreSW](evidence_v2/V2_12_T12_Simulation_Attacker_RedX.png)

### A.6. Kiểm chứng bật/tắt ACL 3 trạng thái (T13 — PASS)
![T13 Kiểm chứng tắt 1 chiều, tắt 2 chiều thông 4/4 và bật lại chặn 100%](evidence_v2/V2_13_T13_ACL_Toggle_Proof.png)

---

## PHẦN B. BỘ ẢNH AUDIT ĐỢT 1 — `NETWORK_NHOM8_v1_Core.pkt` (BASELINES & PHÁT HIỆN LỖI — 30/11/2026)

### B.1. Topology tổng thể & Baseline hạ tầng Core (VLAN, Trunk, Route, NAT/PAT, SSH)
![Topology tổng thể Nhóm 8](evidence/Hinh4.01_Topology_TongThe.png)
![Bảng VLAN trên CoreSW-Nhom8](evidence/Hinh4.02_CoreSW_VLAN.png)
![Cổng Trunk 802.1Q trên CoreSW-Nhom8](evidence/Hinh4.02a_CoreSW_Trunk.png)
![Trạng thái giao diện trên CoreSW-Nhom8](evidence/Hinh4.02_CoreSW_Interface_Baseline.png)
![Bảng định tuyến trên CoreSW-Nhom8](evidence/Hinh4.02b_CoreSW_Route.png)
![T01 Ping cùng VLAN HR thành công 4/4](evidence/Hinh4.04_T01_Ping_CungVLAN.png)
![T08 SSH hợp lệ từ MGMT-PC1](evidence/Hinh4.11b_T08_SSH_Mgmt_Allowed.png)
![T09 Finance bị từ chối SSH và Telnet](evidence/Hinh4.12a_T09_SSH_Telnet_Finance_Denied.png)
![T09 Attacker bị từ chối SSH](evidence/Hinh4.12b_T09_SSH_Attacker_Denied.png)
![T10 Thống kê NAT Hits 4 trên EdgeRouter-Nhom8](evidence/Hinh4.13_T10_NAT_Translations_Statistics.png)
![T10 Bảng dịch địa chỉ NAT active trên EdgeRouter-Nhom8](evidence/Hinh4.13b_T10_NAT_Active_Translations.png)

### B.2. Bằng chứng lỗi phát hiện ở đợt 1 (đã được sửa ở đợt 2)
![SVI trên bản v1 chưa gắn ip access-group](evidence/Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png)
![Đợt 1: HR ping Finance bị lọt trước khi gắn ACL](evidence/Hinh4.05_T02_HR_to_Finance_Blocked.png)
![Đợt 1: DNS trên máy chủ đang OFF](evidence/Hinh4.08a_T05_DNS_Service_Settings.png)
![Đợt 1: Attacker ping Server bị lọt trước khi gắn ACL](evidence/Hinh4.09_T06_Attacker_to_Internal_Blocked.png)
