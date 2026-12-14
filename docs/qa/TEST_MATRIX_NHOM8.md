# MA TRẬN KIỂM THỬ HỆ THỐNG MẠNG — NHÓM 8 (ĐỢT 1: AUDIT BẢN `v1`)

* **Phiên bản kiểm thử:** `NETWORK_NHOM8_v1_Core.pkt` (commit cơ sở `0d5ad27`)
* **Công cụ mô phỏng:** Cisco Packet Tracer `9.0.1.858` (64-bit)
* **Ngày kiểm thử:** 30/11/2026
* **Người thực hiện:** Thành viên 3 (QA, Testing & Docs Lead)
* **Nguyên tắc ghi nhận:** Mọi kết quả dưới đây đều được đo trực tiếp trên Cisco Packet Tracer 9.0.1 và có ảnh minh chứng lưu tại [`docs/qa/evidence/`](evidence/). Trạng thái `PASS` / `FAIL` được chấm **theo đúng chính sách bảo mật mục tiêu của đồ án**, không tự ý sửa thành `PASS` khi phát hiện lỗ hổng cấu hình.

---

## 1. Bảng địa chỉ IP thực tế đã xác minh trong `NETWORK_NHOM8_v1_Core.pkt`

| Thiết bị | VLAN | Địa chỉ IPv4 thực tế | Subnet Mask | Default Gateway | Ghi chú xác minh |
|---|:---:|---|---|---|---|
| `CoreSW-Nhom8` (SVI) | 10, 20, 30, 40, 50, 99 | `192.168.{10,20,30,40,50,99}.1` | `255.255.255.0` | — | Routed port `Fa0/24`: `10.0.0.2/30` |
| `EdgeRouter-Nhom8` | — | `Gi0/0: 10.0.0.1` / `Gi0/1: 203.0.113.2` | `255.255.255.252` | `203.0.113.1` | NAT inside (`Gi0/0`), NAT outside (`Gi0/1`) |
| `ISP-Internet` | — | `Gi0/0: 203.0.113.1` / `Lo0: 8.8.8.8` | `/30` và `/24` | — | Giả lập máy chủ Internet `8.8.8.8` |
| `HR-PC1` | 10 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` | Ảnh `Hinh4.02_HR-PC1_IPConfig.png` |
| `HR-PC2` | 10 | `192.168.10.20` | `255.255.255.0` | `192.168.10.1` | Ảnh `Hinh4.02_HR-PC2_IPConfig.png` |
| `FIN-PC1` | 20 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` | Kiểm chứng qua ICMP/SSH |
| `IT-PC1` | 30 | `192.168.30.10` | `255.255.255.0` | `192.168.30.1` | Ảnh `Hinh4.02_IT-PC1_IPConfig.png` |
| `MGMT-PC1` | 40 | `192.168.40.x` | `255.255.255.0` | `192.168.40.1` | Kiểm chứng SSH thành công tới `.40.1` |
| `WEB-Server` | 50 | `192.168.50.12` | `255.255.255.0` | `192.168.50.1` | DNS trỏ `192.168.50.11`; HTTP ON, FTP ON, DNS OFF |
| `ATTACKER-PC` | 99 | `192.168.99.10` | `255.255.255.0` | `192.168.99.1` | Ảnh `Hinh4.09_T06_Attacker_to_Internal_Blocked.png` |

---

## 2. Bảng tổng hợp kết quả kiểm thử (T01–T13)

| ID | Hạng mục kiểm thử | Nguồn → Đích | Lệnh / Thao tác thực hiện | Kết quả kỳ vọng (Chính sách) | Kết quả thực đo trên bản `v1` | Trạng thái | Ảnh minh chứng |
|:---:|---|---|---|---|---|:---:|---|
| **T01** | Kết nối nội bộ cùng VLAN | `HR-PC1` (`192.168.10.10`) → `HR-PC2` (`192.168.10.20`) | `ping 192.168.10.20` | Thành công (Reply 100%) | Nhận **4/4 reply**, 0% loss (`TTL=128`) | **PASS** | `Hinh4.04_T01_Ping_CungVLAN.png` |
| **T02** | Chặn di chuyển ngang HR → Finance | `HR-PC1` (`192.168.10.10`) → `FIN-PC1` (`192.168.20.10`) | `ping 192.168.20.10` | Bị chặn 100% bởi `HR-ACL` | Nhận **3/4 reply** (gói đầu timeout do ARP). Lỗi: `HR-ACL` chưa gắn vào `interface Vlan10` | **FAIL** | `Hinh4.05_T02_HR_to_Finance_Blocked.png`, `Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png` |
| **T03** | Chặn di chuyển ngang Finance → HR | `FIN-PC1` (`192.168.20.10`) → `HR-PC1` (`192.168.10.10`) | `ping 192.168.10.10` | Bị chặn 100% bởi `FIN-ACL` | Nhận **4/4 reply**, 0% loss. Lỗi: `FIN-ACL` chưa gắn vào `interface Vlan20` | **FAIL** | `Hinh4.06_T03_Finance_to_HR_Blocked.png`, `Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png` |
| **T04** | Kiểm soát truy cập Finance → IT | `FIN-PC1` (`192.168.20.10`) → `IT-PC1` (`192.168.30.10`) | `ping 192.168.30.10` | Bị chặn theo đề cương Nhóm 8 | Nhận **3/4 reply**. Lỗi: `FIN-ACL` chưa có rule chặn `192.168.30.0/24` và chưa gắn SVI | **FAIL** | `Hinh4.07_T04_Finance_to_IT_Check.png`, `Hinh4.03_CoreSW_ACL.png` |
| **T05** | Dịch vụ máy chủ nội bộ (HTTP, FTP, DNS) | `IT-PC1` (`192.168.30.10`) → `WEB-Server` (`192.168.50.12`) | `ping`, Web Browser `http://192.168.50.12`, `ftp 192.168.50.12`, kiểm tra DNS | HTTP, FTP hoạt động; DNS phân giải tên miền nội bộ | Ping 3/4 OK, HTTP tải trang mặc định Cisco OK, FTP đăng nhập `cisco/cisco` OK; **DNS đang OFF**, chưa có tên miền nội bộ & trang web Nhóm 8 | **FAIL** *(HTTP/FTP đạt, thiếu DNS)* | `Hinh4.08_T05_HTTP_Service_Settings.png`, `Hinh4.08a`–`Hinh4.08g_T05_HTTP_Browser.png` |
| **T06** | Cô lập Attacker → Nội bộ & Server | `ATTACKER-PC` (`192.168.99.10`) → `WEB-Server` (`192.168.50.12`) | `ping 192.168.50.12` | Bị chặn 100% bởi `BLOCK-ATTACKER` | Nhận **4/4 reply**, 0% loss. Lỗi: `BLOCK-ATTACKER` chưa gắn vào `interface Vlan99` | **FAIL** | `Hinh4.09_T06_Attacker_to_Internal_Blocked.png`, `Hinh4.03b_CoreSW_SVI_No_ACL_Bound.png` |
| **T07** | Cô lập chiều ngược: Nội bộ → Attacker | `IT-PC1` (`192.168.30.10`) → `ATTACKER-PC` (`192.168.99.10`) | `ping 192.168.99.10` | Bị chặn 100% (cô lập hai chiều) | Nhận **4/4 reply**, 0% loss. Lỗi: chưa có ACL chặn lưu lượng đi vào VLAN 99 (`out` trên `Vlan99` hoặc `in` ở SVI nguồn) | **FAIL** | `Hinh4.10_T07_Internal_to_Attacker_Check.png` |
| **T08** | Quản trị SSH hợp lệ từ IT & Management | `IT-PC1` → `192.168.30.1`; `MGMT-PC1` → `192.168.40.1` | `ssh -l ITADMIN 192.168.30.1` & `192.168.40.1` | Đăng nhập thành công vào CLI `CoreSW-Nhom8#` | Cả `IT-PC1` và `MGMT-PC1` đều đăng nhập thành công vào `CoreSW-Nhom8#` | **PASS** *(lưu ý đổi domain/user Nhóm 8)* | `Hinh4.11a_T08_SSH_IT_Allowed.png`, `Hinh4.11b_T08_SSH_Mgmt_Allowed.png` |
| **T09** | Từ chối SSH & Telnet từ VLAN trái phép | `FIN-PC1` → `192.168.20.1`; `ATTACKER-PC` → `192.168.99.1` | `ssh -l ITADMIN ...` và `telnet 192.168.20.1` | Bị từ chối (`Connection refused`) | Cả `FIN-PC1` (SSH + Telnet) và `ATTACKER-PC` (SSH) đều báo `% Connection refused by remote host` | **PASS** | `Hinh4.12a_T09_SSH_Telnet_Finance_Denied.png`, `Hinh4.12b_T09_SSH_Attacker_Denied.png` |
| **T10** | Truy cập Internet & biên dịch NAT/PAT | `IT-PC1` (`192.168.30.10`) → `8.8.8.8` (`ISP-Internet`) | `ping 8.8.8.8`, `ping -t 8.8.8.8`, `show ip nat translations` & `statistics` | Ping thành công; bảng NAT dịch sang `203.0.113.2` | Ping 4/4 (và 88/88) thành công; `show ip nat translations` hiện rõ `192.168.30.10:17..19 -> 203.0.113.2:17..19`; `Hits: 4` | **PASS** | `Hinh4.13_T10_Internet_Ping_IT.png`, `Hinh4.13_T10_NAT_Translations_Statistics.png`, `Hinh4.13b_T10_NAT_Active_Translations.png` |
| **T11** | Chặn Attacker truy cập ra Internet | `ATTACKER-PC` (`192.168.99.10`) → `8.8.8.8` | `ping 8.8.8.8` | Bị chặn 100% | Mất **4/4 gói** (`100% loss`, Request timed out) do VLAN 99 bị loại khỏi NAT `access-list 1` và không có return route | **PASS** | `Hinh4.14_T11_Attacker_to_Internet_Blocked.png` |
| **T12** | Simulation Mode — bắt gói PDU bị ACL drop | `HR-PC1` → `FIN-PC1` và `ATTACKER-PC` → `WEB-Server` | Simulation Mode (`Shift+S`), lọc `ICMP`, gửi PDU | Xuất hiện dấu **X đỏ** tại `CoreSW-Nhom8`, Layer 3 báo ACL deny | **Tạm hoãn chờ bản `v2`** vì bản `v1` chưa gắn ACL vào SVI nên gói tin chưa bị drop tại CoreSW | **BLOCKED (Chờ `v2`)** | *(Bổ sung sau khi TV2 bàn giao `v2`)* |
| **T13** | Kiểm chứng bật/tắt ACL | `HR-PC1` → `FIN-PC1` (gỡ và gắn lại `HR-ACL`) | Gỡ tạm `HR-ACL` → ping thông → gắn lại → ping chặn | Thấy rõ sự thay đổi quyền truy cập | **Tạm hoãn chờ bản `v2`** (thực hiện khi hoàn thiện bộ ACL chuẩn) | **BLOCKED (Chờ `v2`)** | *(Bổ sung sau khi TV2 bàn giao `v2`)* |

---

## 3. Tóm tắt tỷ lệ đạt đợt 1 (Audit `v1`)

* **Tổng số ca đã chạy thực đo (T01–T11):** 11 ca
  * **PASS:** **5 / 11** (`T01`, `T08`, `T09`, `T10`, `T11`) — Xác nhận hạ tầng tầng Core (VLAN, Trunk, Inter-VLAN Routing, SSH VTY ACL, EdgeRouter NAT/PAT và chặn Attacker ra Internet) của TV1 hoạt động đúng.
  * **FAIL:** **6 / 11** (`T02`, `T03`, `T04`, `T05`, `T06`, `T07`) — Toàn bộ thuộc hạng mục bảo mật ACL trên SVI và dịch vụ máy chủ (phạm vi hoàn thiện bản `v2` của TV2).
* **Số ca đang bị chặn chờ bản `v2` (T12–T13):** 2 ca (Simulation Mode dấu X đỏ & kiểm chứng bật/tắt ACL).

> **Kết luận QA đợt 1:** File `NETWORK_NHOM8_v1_Core.pkt` **đạt yêu cầu bàn giao tầng hạ tầng Core & NAT/PAT**, nhưng **chưa đạt điều kiện bảo mật để chốt nộp đồ án**. Chi tiết lỗi và câu lệnh sửa chuẩn đã được tổng hợp tại [`docs/qa/QA_ISSUES_FOR_TV1_TV2.md`](QA_ISSUES_FOR_TV1_TV2.md).
