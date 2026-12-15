# MA TRẬN KIỂM THỬ NGHIỆM THU HỆ THỐNG MẠNG — NHÓM 8 (FINAL: 13/13 PASS)

* **Phiên bản nghiệm thu cuối:** `NETWORK_NHOM8_FINAL.pkt` (chốt từ `NETWORK_NHOM8_v2_Security.pkt`, commit cơ sở `9bcb1b2`)
* **Công cụ mô phỏng:** Cisco Packet Tracer `9.0.1.858` (64-bit)
* **Thời điểm kiểm thử:** Đợt 1 (Audit `v1`: 30/11/2026) → Đợt 2 (Nghiệm thu `v2` / `FINAL`: 14/12/2026)
* **Người thực hiện:** Thành viên 3 — Nguyễn Hữu Linh (MSSV: 20237455)
* **Lưu ý kỹ thuật khi mở tệp `.pkt`:** Cisco Packet Tracer 8.x/9.0 có lỗi không ghi nhận dòng `ip access-group` trên giao diện SVI của Switch Catalyst 3560 (`IOS 12.2(37)SE1`) vào NVRAM khi reload tệp `.pkt`. Trước khi chạy kiểm thử hoặc Live Demo trên `NETWORK_NHOM8_FINAL.pkt`, cần dán 10 dòng nạp lại SVI ACL tại [`Configs/APPLY-SVI-ACL-ON-OPEN.txt`](../../Configs/APPLY-SVI-ACL-ON-OPEN.txt) vào CLI của `CoreSW-Nhom8`.

---

## 1. Bảng địa chỉ IP & Dịch vụ thực tế đã xác minh trên bản `FINAL`

| Thiết bị | VLAN | Địa chỉ IPv4 thực tế | Gateway / DNS | Dịch vụ / Vai trò xác minh |
|---|:---:|---|---|---|
| `CoreSW-Nhom8` (SVI) | 10, 20, 30, 40, 50, 99 | `192.168.{10,20,30,40,50,99}.1/24` | `Fa0/24: 10.0.0.2/30` | SVI Routing, Extended ACL (`HR-ACL`, `FIN-ACL`, `BLOCK-ATTACKER`, `BLOCK-TO-ATTACKER`), SSHv2 (`nhom8.internal`, `ITADMIN`) |
| `EdgeRouter-Nhom8` | — | `Gi0/0: 10.0.0.1/30` / `Gi0/1: 203.0.113.2/30` | Default `203.0.113.1` | Static Return Routes + PAT Overload (VLAN 10–50, loại trừ VLAN 99) |
| `ISP-Internet` | — | `Gi0/0: 203.0.113.1/30` / `Lo0: 8.8.8.8/24` | — | Máy chủ Internet mô phỏng `8.8.8.8` |
| `AccessSW1-Nhom8` / `AccessSW2-Nhom8` | 10, 20 / 30, 40, 50, 99 | Layer 2 Switch | Trunk 802.1Q | Đã đồng bộ hostname `AccessSW1-Nhom8`, `AccessSW2-Nhom8` (`V2_09`) |
| `HR-PC1` / `HR-PC2` | 10 | `192.168.10.10` / `.10.20` | GW `.10.1` / DNS `.50.11` | Máy trạm Nhân sự |
| `FIN-PC1` | 20 | `192.168.20.10` | GW `.20.1` / DNS `.50.11` | Máy trạm Kế toán |
| `IT-PC1` | 30 | `192.168.30.10` | GW `.30.1` / DNS `.50.11` | Máy trạm Kỹ thuật IT (được SSH) |
| `MGMT-PC1` | 40 | `192.168.40.x` | GW `.40.1` / DNS `.50.11` | Máy trạm Ban Giám đốc (được SSH) |
| `DNS-Server` | 50 | `192.168.50.11` | GW `.50.1` | DNS `ON`: `portal.nhom8.internal` → `192.168.50.12` |
| `WEB-Server` | 50 | `192.168.50.12` | GW `.50.1` / DNS `.50.11` | HTTP `ON` (`HE THONG MANG NOI BO - NHOM 8`), FTP `ON` (`cisco`/`cisco`) |
| `ATTACKER-PC` | 99 | `192.168.99.10` | GW `.99.1` | Máy giả lập tấn công (cô lập 2 chiều & chặn Internet) |

---

## 2. Bảng tổng hợp kết quả kiểm thử đối chiếu Đợt 1 (`v1`) → Đợt 2 (`FINAL`)

| ID | Kịch bản kiểm thử | Nguồn → Đích | Đợt 1 (`v1`) | Kết quả thực đo Đợt 2 (`FINAL`) | Trạng thái cuối | Ảnh minh chứng Đợt 2 |
|:---:|---|---|:---:|---|:---:|---|
| **T01** | Kết nối nội bộ cùng VLAN HR | `HR-PC1` → `HR-PC2` (`192.168.10.20`) | PASS | Nhận **4/4 reply**, 0% loss (`TTL=128`) | **PASS** | `evidence/Hinh4.04_T01_Ping_CungVLAN.png` |
| **T02** | Chặn di chuyển ngang HR → Finance | `HR-PC1` → `FIN-PC1` (`192.168.20.10`) | FAIL | `Reply from 192.168.10.1: Destination host unreachable` (**4/4 mất, 100% bị chặn**; `HR-ACL` ghi nhận `4 match(es)`) | **PASS** | `evidence_v2/V2_01_T02_HR_to_Finance_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **T03** | Chặn di chuyển ngang Finance → HR | `FIN-PC1` → `HR-PC1` (`192.168.10.10`) | FAIL | `Reply from 192.168.20.1: Destination host unreachable` (**4/4 mất, 100% bị chặn**; `FIN-ACL` line 10 ghi nhận `4 match(es)`) | **PASS** | `evidence_v2/V2_02_T03_T04_Finance_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **T04** | Chặn truy cập Finance → IT | `FIN-PC1` → `IT-PC1` (`192.168.30.10`) | FAIL | `Reply from 192.168.20.1: Destination host unreachable` (**4/4 mất, 100% bị chặn**; `FIN-ACL` line 20 ghi nhận `4 match(es)`) | **PASS** | `evidence_v2/V2_02_T03_T04_Finance_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **T05** | Dịch vụ Server nội bộ (DNS, HTTP, FTP) | `IT-PC1` → `DNS` (`.50.11`) & `WEB/FTP` (`.50.12`) | FAIL *(DNS OFF)* | `nslookup portal.nhom8.internal` → `192.168.50.12`; Web Browser mở `http://portal.nhom8.internal` hiển thị **"HE THONG MANG NOI BO - NHOM 8"**; FTP đăng nhập `230- Logged in` | **PASS** | `evidence_v2/V2_03_T05_DNS_Lookup_FTP.png`, `V2_04_T05_HTTP_Portal_Nhom8.png` |
| **T06** | Cô lập Attacker → Nội bộ & Server | `ATTACKER-PC` → `WEB-Server` (`192.168.50.12`) | FAIL | `Reply from 192.168.99.1: Destination host unreachable` (**4/4 mất, 100% bị chặn**; `BLOCK-ATTACKER` ghi nhận `8 match(es)`) | **PASS** | `evidence_v2/V2_05_T06_T11_Attacker_Blocked_All.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **T07** | Cô lập chiều ngược: Nội bộ → Attacker | `IT-PC1` → `ATTACKER-PC` (`192.168.99.10`) | FAIL | `Reply from 192.168.30.1: Destination host unreachable` (**4/4 mất, 100% bị chặn**; `BLOCK-TO-ATTACKER` ghi nhận `4 match(es)`) | **PASS** | `evidence_v2/V2_06_T07_Internal_to_Attacker_Blocked.png`, `V2_08_CoreSW_ACL_Matches.png` |
| **T08** | Quản trị SSHv2 hợp lệ từ IT & Mgmt | `IT-PC1` → `.30.1`; `MGMT-PC1` → `.40.1` | PASS | Đăng nhập thành công vào `CoreSW-Nhom8#` (`SSH-MGMT` ghi nhận `4 match(es)`) | **PASS** | `evidence_v2/V2_07_T08_T10_IT_SSH_Internet.png`, `evidence/Hinh4.11b_T08_SSH_Mgmt_Allowed.png` |
| **T09** | Từ chối SSH & Telnet trái phép | `FIN-PC1` → `.20.1`; `ATTACKER-PC` → `.99.1` | PASS | `% Connection refused by remote host` cho cả SSH và Telnet | **PASS** | `evidence/Hinh4.12a_T09_SSH_Telnet_Finance_Denied.png`, `Hinh4.12b_T09_SSH_Attacker_Denied.png` |
| **T10** | Truy cập Internet & biên dịch NAT/PAT | `IT-PC1` → `8.8.8.8` (`ISP-Internet`) | PASS | Ping `8.8.8.8` nhận **4/4** (`TTL=253`); bảng PAT dịch `192.168.30.10 → 203.0.113.2` | **PASS** | `evidence_v2/V2_07_T08_T10_IT_SSH_Internet.png`, `evidence/Hinh4.13b_T10_NAT_Active_Translations.png` |
| **T11** | Chặn Attacker truy cập ra Internet | `ATTACKER-PC` → `8.8.8.8` | PASS | `Reply from 192.168.99.1: Destination host unreachable` (**4/4 mất, 100% bị chặn** bởi cả `BLOCK-ATTACKER` lẫn loại trừ NAT) | **PASS** | `evidence_v2/V2_05_T06_T11_Attacker_Blocked_All.png` |
| **T12** | Simulation Mode — PDU dấu X đỏ tại CoreSW | `HR-PC1` → `FIN-PC1` & `ATTACKER-PC` → `WEB-Server` | Chờ `v2` | Xuất hiện **dấu X đỏ** tại `CoreSW-Nhom8` cho cả 2 luồng; hộp thoại Layer 3 ghi rõ: *"matches deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255. The packet is denied and dropped."* | **PASS** | `evidence_v2/V2_10_T12_Simulation_HR_Fin_RedX.png`, `V2_11_T12_Simulation_PDU_Layer3_Drop.png`, `V2_12_T12_Simulation_Attacker_RedX.png` |
| **T13** | Kiểm chứng bật/tắt ACL (3 trạng thái) | `HR-PC1` → `FIN-PC1` (tắt 1 chiều → tắt 2 chiều → bật lại) | Chờ `v2` | (1) Tắt riêng `HR-ACL`: `Request timed out` (chiều về vẫn bị `FIN-ACL` chặn); (2) Tắt cả 2 ACL: **4/4 Reply (`TTL=127`)**; (3) Bật lại cả 2 ACL: `Destination host unreachable` (**4/4 bị chặn**) | **PASS** | `evidence_v2/V2_13_T13_ACL_Toggle_Proof.png` |

---

## 3. Kết luận nghiệm thu cuối kỳ

* **Tỷ lệ đạt cuối cùng:** **13 / 13 kịch bản PASS (100%)** (tăng từ 5/11 ở Audit đợt 1 lên 13/13 ở Nghiệm thu đợt 2).
* **Tất cả 5 lỗi kỹ thuật (`BUG-01..BUG-05`)** từ đợt 1 đã được TV2 khắc phục và TV3 kiểm chứng bằng bằng chứng thực tế.
* Đã chốt bản mô phỏng cuối cùng tại [`NETWORK_NHOM8_FINAL.pkt`](../../NETWORK_NHOM8_FINAL.pkt) kèm script nạp nhanh SVI ACL [`Configs/APPLY-SVI-ACL-ON-OPEN.txt`](../../Configs/APPLY-SVI-ACL-ON-OPEN.txt) phục vụ kiểm thử và bảo vệ đồ án.
