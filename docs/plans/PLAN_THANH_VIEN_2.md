# KẾ HOẠCH CHI TIẾT CHO THÀNH VIÊN 2 (BẢO MẬT & DỊCH VỤ MẠNG)
## Vai trò: Kỹ sư An ninh Mạng & Dịch vụ (Security & Services Engineer)
**Thành viên thực hiện:** Trần Trung Đức (MSSV: 20237427)  
**Đề tài:** Thiết kế và mô phỏng hệ thống mạng doanh nghiệp an toàn sử dụng VLAN, Inter-VLAN Routing và ACL trên Cisco Packet Tracer  
**Tài liệu tham chiếu:** [`PROJECT_PLAN.md`](PROJECT_PLAN.md) | [`PLAN_THANH_VIEN_1.md`](PLAN_THANH_VIEN_1.md) | [`PLAN_THANH_VIEN_3.md`](PLAN_THANH_VIEN_3.md) | [`QA_ISSUES_FOR_TV1_TV2.md`](../qa/QA_ISSUES_FOR_TV1_TV2.md) | [`TEST_MATRIX_NHOM8.md`](../qa/TEST_MATRIX_NHOM8.md)  
**File đầu vào:** [`NETWORK_NHOM8_v1_Core.pkt`](../../NETWORK_NHOM8_v1_Core.pkt) $\rightarrow$ **File đầu ra:** [`NETWORK_NHOM8_v2_Security.pkt`](../../NETWORK_NHOM8_v2_Security.pkt)

---

## TỔNG QUAN TRÁCH NHIỆM CỦA THÀNH VIÊN 2

Là **Thành viên 2**, bạn đảm nhiệm **Giai đoạn 2 trong dây chuyền triển khai**: tiếp nhận hạ tầng lõi và kết nối Internet từ Thành viên 1 (`NETWORK_NHOM8_v1_Core.pkt`), kết hợp với kết quả **QA Audit đợt 1** của Thành viên 3 ([`QA_ISSUES_FOR_TV1_TV2.md`](../qa/QA_ISSUES_FOR_TV1_TV2.md)) để hoàn thiện toàn bộ lớp **bảo mật Access/Core**, **quản trị an toàn SSHv2** và **cụm máy chủ dịch vụ nội bộ (VLAN 50)**, tạo ra bản **`NETWORK_NHOM8_v2_Security.pkt`** hoàn chỉnh về mặt an ninh trước khi chuyển cho Thành viên 3 nghiệm thu bản `FINAL`.

Công việc của bạn gồm **7 Giai đoạn** theo đúng trình tự thực hiện:
1. **Giai đoạn 0:** Chuẩn bị môi trường làm việc, đồng bộ Git/tài liệu và đọc hiểu các lỗi `BUG-01` $\rightarrow$ `BUG-05` từ QA Audit đợt 1.
2. **Giai đoạn 1:** Chuẩn hóa cấu hình tầng Access (`AccessSW1-Nhom8`, `AccessSW2-Nhom8`), đồng bộ hostname, port VLAN, Trunk 802.1Q và PortFast.
3. **Giai đoạn 2:** Hoàn thiện & vá toàn bộ chính sách **Extended ACL** trên `CoreSW-Nhom8` (gắn ACL vào SVI, bổ sung chặn `Finance → IT`, cô lập 2 chiều `VLAN 99`) và rà soát **SSHv2**.
4. **Giai đoạn 3:** Cấu hình cụm máy chủ dịch vụ **VLAN 50** (`DNS-Server`, `WEB-Server`, `FTP`) và kiểm tra trỏ DNS trên các máy trạm.
5. **Giai đoạn 4:** Tự kiểm thử (Smoke Test `T01`–`T12`) trên `NETWORK_NHOM8_v2_Security.pkt`, lưu NVRAM (`write memory`), đồng bộ `Configs/*.txt` và bàn giao cho Thành viên 3.
6. **Giai đoạn 5:** Biên soạn hoàn chỉnh **Chương 3** của Báo cáo kỹ thuật ([`docs/report/BAN_THAO_CHUONG_3.md`](../report/BAN_THAO_CHUONG_3.md) + đồng bộ nội dung cho Báo cáo Word / LaTeX [`thesis/main.tex`](../../thesis/main.tex)).
7. **Giai đoạn 6:** Phối hợp tổng duyệt, luyện **Bước 3 Live Demo** và ôn tập bộ câu hỏi vấn đáp chuyên sâu về Bảo mật & Dịch vụ.

---

## BẢNG ĐỐI CHIẾU HIỆN TRẠNG TỪ QA AUDIT ĐỢT 1 (`v1` $\rightarrow$ `v2`)

Theo kết quả đo thực tế của TV3 tại [`TEST_MATRIX_NHOM8.md`](../qa/TEST_MATRIX_NHOM8.md) và [`QA_ISSUES_FOR_TV1_TV2.md`](../qa/QA_ISSUES_FOR_TV1_TV2.md), bản `v1` hiện mới đạt **5/11 ca (`T01`, `T08`, `T09`, `T10`, `T11`)** và còn **6 ca FAIL (`T02`–`T07`) + 2 ca bị chặn (`T12`–`T13`)**. Nhiệm vụ trọng tâm của TV2 ở bản `v2` là xử lý triệt để 5 vấn đề sau:

| Mã lỗi | Mức độ | Đối tượng | Nguyên nhân trên `v1` | Cách TV2 khắc phục ở `v2` | Ca test liên quan |
|:---:|:---:|---|---|---|:---:|
| **BUG-01** | **Nghiêm trọng (Blocker)** | `CoreSW-Nhom8` (`Vlan10`, `Vlan20`, `Vlan99`) | Đã tạo `HR-ACL`, `FIN-ACL`, `BLOCK-ATTACKER` nhưng **chưa gắn `ip access-group ... in` vào SVI**. | Gắn đầy đủ `ip access-group ... in` vào `Vlan10`, `Vlan20`, `Vlan99`. | `T02`, `T03`, `T06`, `T12`, `T13` |
| **BUG-02** | **Cao** | `CoreSW-Nhom8` (`FIN-ACL`) | `FIN-ACL` thiếu rule chặn `Finance (192.168.20.0/24)` $\rightarrow$ `IT (192.168.30.0/24)`. | Chèn rule `deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255` vào `FIN-ACL` trước dòng `permit ip any any`. | `T04` |
| **BUG-03** | **Cao** | `CoreSW-Nhom8` (`Vlan99`) | `BLOCK-ATTACKER` gắn `in` trên `Vlan99` chỉ chặn chiều từ Attacker đi ra; nội bộ (`IT-PC1`) vẫn ping vào `192.168.99.10` được. | Tạo `BLOCK-TO-ATTACKER` (`deny ip any 192.168.99.0 0.0.0.255`, `permit ip any any`) gắn chiều **`out`** trên `Vlan99` (cô lập 2 chiều). | `T06`, `T07` |
| **BUG-04** | **Trung bình** | `DNS-Server` (`192.168.50.11`) & `WEB-Server` (`192.168.50.12`) | DNS đang **OFF**, chưa có tên miền `portal.nhom8.internal`; trang `index.html` trên `WEB-Server` vẫn là mặc định của Cisco. | Bật DNS (`ON`), thêm A Record `portal.nhom8.internal` $\rightarrow$ `192.168.50.12`; sửa `index.html` mang tiêu đề Nhóm 8; xác nhận FTP hoạt động & kiểm tra DNS IP trên PC. | `T05` |
| **BUG-05** | **Thấp (Chuẩn hóa)** | `AccessSW1/2` & `CoreSW-Nhom8` | File config Access Switch vẫn để `hostname Access-SW1` / `Access-SW2`; `CoreSW-Nhom8` đang dùng `domain-name enterprise.lab` và `username ITADMIN`. | Đổi `hostname AccessSW1-Nhom8` & `AccessSW2-Nhom8` đồng bộ trong CLI và `Configs/`; thống nhất `domain-name` / `username` với TV1 & TV3. | Chuẩn hóa đồng bộ |

---

## GIAI ĐOẠN 0: CHUẨN BỊ MÔI TRƯỜNG & ĐỌC HIỂU TÀI LIỆU (NGÀY 1)

### Bước 0.1: Kiểm tra công cụ & đồng bộ phiên bản
* [x] Cài đặt **Cisco Packet Tracer `9.0.1`** (64-bit) — bắt buộc cùng phiên bản `9.0+` với TV1 và TV3 để mở không lỗi file `NETWORK_NHOM8_v1_Core.pkt`.
* [x] Cài đặt **VS Code** (nên bật extension *Cisco IOS Syntax*) để chỉnh sửa chuẩn các file kịch bản trong [`Configs/`](../../Configs/).
* [ ] Kiểm tra nhánh Git làm việc riêng cho TV2 (ví dụ: `git checkout -b feat/tv2-security-services`) hoặc thư mục đồng bộ Google Drive chung của Nhóm 8.

### Bước 0.2: Rà soát cấu hình hiện có trước khi chỉnh sửa
* [x] Mở đọc 3 file cấu hình liên quan trực tiếp đến phần việc của TV2:
  * [`Configs/CORE-SW-Nhom8.txt`](../../Configs/CORE-SW-Nhom8.txt)
  * [`Configs/Access-SW1-Nhom8.txt`](../../Configs/Access-SW1-Nhom8.txt)
  * [`Configs/Access-SW2-Nhom8.txt`](../../Configs/Access-SW2-Nhom8.txt)
* [x] Mở file [`NETWORK_NHOM8_v1_Core.pkt`](../../NETWORK_NHOM8_v1_Core.pkt) trong Cisco Packet Tracer, chọn **File > Save As...** lưu ngay thành **`NETWORK_NHOM8_v2_Security.pkt`** để làm việc an toàn, không ghi đè bản `v1`.

---

## GIAI ĐOẠN 1: CHUẨN HÓA CẤU HÌNH TẦNG ACCESS (`AccessSW1-Nhom8` & `AccessSW2-Nhom8`)

> **Lưu ý sơ đồ cổng thực tế:** Khác với ví dụ minh họa sơ bộ trong `PROJECT_PLAN.md`, hệ thống thực tế của Nhóm 8 quy hoạch cổng theo [`Configs/Access-SW1-Nhom8.txt`](../../Configs/Access-SW1-Nhom8.txt), [`Configs/Access-SW2-Nhom8.txt`](../../Configs/Access-SW2-Nhom8.txt) và Bảng 2.2 trong [`thesis/main.tex`](../../thesis/main.tex). Không tự ý đổi dải cổng khi các dây PC trong `.pkt` đã cắm đúng!

### Bước 1.1: Kiểm tra Port Mapping & Chuẩn hóa `AccessSW1-Nhom8`
* [x] Mở CLI của `AccessSW1-Nhom8` trên Packet Tracer, chạy `show vlan brief`, `show interfaces trunk`, `show running-config` để đối chiếu các cổng đang cắm dây:
  * `FastEthernet0/1 - 4`: `switchport mode access`, `switchport access vlan 10` (`HR`), `spanning-tree portfast`.
  * `FastEthernet0/5 - 8`: `switchport mode access`, `switchport access vlan 20` (`Finance`), `spanning-tree portfast`.
  * `GigabitEthernet0/1`: `switchport mode trunk`, `switchport trunk allowed vlan 10,20` (nối lên `CoreSW-Nhom8 Gi0/1`).
* [x] Chạy lệnh chuẩn hóa hostname & bảo vệ cổng (khắc phục một phần `BUG-05`):
  ```cisco
  enable
  configure terminal
  hostname AccessSW1-Nhom8
  !
  ! Dam bao khai bao du VLAN & port mapping
  vlan 10
   name HR
  vlan 20
   name Finance
  exit
  !
  interface range FastEthernet0/1 - 4
   description Access Ports - VLAN 10 (HR)
   switchport mode access
   switchport access vlan 10
   spanning-tree portfast
   no shutdown
  exit
  !
  interface range FastEthernet0/5 - 8
   description Access Ports - VLAN 20 (Finance)
   switchport mode access
   switchport access vlan 20
   spanning-tree portfast
   no shutdown
  exit
  !
  interface GigabitEthernet0/1
   description Trunk Uplink to CoreSW-Nhom8 (Gi0/1)
   switchport mode trunk
   switchport trunk allowed vlan 10,20
   no shutdown
  exit
  !
  ! (Khuyen nghi hardening Layer 2: tat cac cong chua su dung)
  interface range FastEthernet0/9 - 24
   description Unused Ports - Shutdown
   shutdown
  exit
  interface GigabitEthernet0/2
   description Unused Uplink - Shutdown
   shutdown
  exit
  !
  end
  write memory
  ```
* [x] Cập nhật đồng bộ file [`Configs/Access-SW1-Nhom8.txt`](../../Configs/Access-SW1-Nhom8.txt) trong VS Code (kèm chú thích tiếng Việt rõ ràng).

### Bước 1.2: Kiểm tra Port Mapping & Chuẩn hóa `AccessSW2-Nhom8`
* [x] Mở CLI của `AccessSW2-Nhom8` trên Packet Tracer, chạy `show vlan brief` và `show interfaces trunk` để xác minh dây nối thực tế:
  * `FastEthernet0/1 - 4`: VLAN 30 (`IT`).
  * `FastEthernet0/5 - 6`: VLAN 40 (`Management`).
  * `FastEthernet0/7 - 9`: VLAN 50 (`Servers`: DNS, Web, FTP).
  * `FastEthernet0/10`: VLAN 99 (`Attacker`).
  * `GigabitEthernet0/1`: Trunk `allowed vlan 30,40,50,99` (nối lên `CoreSW-Nhom8 Gi0/2`).
* [x] Chạy lệnh chuẩn hóa trên CLI của `AccessSW2-Nhom8`:
  ```cisco
  enable
  configure terminal
  hostname AccessSW2-Nhom8
  !
  vlan 30
   name IT
  vlan 40
   name Management
  vlan 50
   name Servers
  vlan 99
   name Attacker
  exit
  !
  interface range FastEthernet0/1 - 4
   description Access Ports - VLAN 30 (IT)
   switchport mode access
   switchport access vlan 30
   spanning-tree portfast
   no shutdown
  exit
  !
  interface range FastEthernet0/5 - 6
   description Access Ports - VLAN 40 (Management)
   switchport mode access
   switchport access vlan 40
   spanning-tree portfast
   no shutdown
  exit
  !
  interface range FastEthernet0/7 - 9
   description Access Ports - VLAN 50 (Servers)
   switchport mode access
   switchport access vlan 50
   spanning-tree portfast
   no shutdown
  exit
  !
  interface FastEthernet0/10
   description Isolated Port - VLAN 99 (Attacker)
   switchport mode access
   switchport access vlan 99
   spanning-tree portfast
   no shutdown
  exit
  !
  interface GigabitEthernet0/1
   description Trunk Uplink to CoreSW-Nhom8 (Gi0/2)
   switchport mode trunk
   switchport trunk allowed vlan 30,40,50,99
   no shutdown
  exit
  !
  ! Tat cac cong chua su dung de chong cam thiet bi la (Port Hardening)
  interface range FastEthernet0/11 - 24
   description Unused Ports - Shutdown
   shutdown
  exit
  interface GigabitEthernet0/2
   description Unused Uplink - Shutdown
   shutdown
  exit
  !
  end
  write memory
  ```
* [x] Kiểm tra lại trên Packet Tracer xem có thiết bị nào bị đỏ đèn do cắm nhầm vào dải `Fa0/11-24` hay `Fa0/9-24` không (`show cdp neighbors` / quan sát topology); nếu có cổng đang cắm dây thì mở lại cổng đó và cập nhật đúng mapping.
* [x] Cập nhật đồng bộ file [`Configs/Access-SW2-Nhom8.txt`](../../Configs/Access-SW2-Nhom8.txt) trong VS Code.

---

## GIAI ĐOẠN 2: TRIỂN KHAI & SỬA LỖI EXTENDED ACL + SSHv2 TRÊN `CoreSW-Nhom8`

### Bước 2.1: Khảo sát ACL & SVI hiện trạng trên `CoreSW-Nhom8`
* [ ] Mở CLI của `CoreSW-Nhom8` trong `NETWORK_NHOM8_v2_Security.pkt`, chạy:
  ```cisco
  show ip access-lists
  show running-config | section interface Vlan
  show running-config | section line vty
  show ip ssh
  ```
* [ ] Ghi nhận đúng nội dung ACL đang tồn tại trong bản `v1` (tránh trường hợp dòng lệnh trong file `.pkt` hơi khác file `.txt` mẫu, ví dụ `FIN-ACL` có thêm rule chặn SSH sang VLAN 50 như ghi chú ở `BUG-02`).

### Bước 2.2: Cập nhật ma trận luật Extended ACL & Gắn lên SVI (Fix `BUG-01`, `BUG-02`, `BUG-03`)
* [ ] Thiết lập ma trận kiểm soát lưu lượng chuẩn mục tiêu cho Nhóm 8:
  1. **`HR-ACL` (Gắn `in` trên `interface Vlan10`):**
     * Chặn toàn bộ lưu lượng từ HR (`192.168.10.0/24`) sang Finance (`192.168.20.0/24`).
     * Cho phép các lưu lượng hợp lệ còn lại (nội bộ, IT, Mgmt, Server Room VLAN 50, Internet) — lưu ý việc chặn chiều vào VLAN 99 đã được `BLOCK-TO-ATTACKER` xử lý tập trung tại `Vlan99 out`.
  2. **`FIN-ACL` (Gắn `in` trên `interface Vlan20`):**
     * Chặn toàn bộ lưu lượng từ Finance (`192.168.20.0/24`) sang HR (`192.168.10.0/24`).
     * Chặn toàn bộ lưu lượng từ Finance (`192.168.20.0/24`) sang IT (`192.168.30.0/24`) *(khắc phục `BUG-02` / `T04`)*.
     * *(Nếu giữ rule bảo mật tăng cường từ `v1`)*: Chặn Finance SSH (`tcp eq 22`) tới cụm Server (`192.168.50.0/24`).
     * Cho phép lưu lượng hợp lệ còn lại (HTTP/DNS/FTP tới VLAN 50, Management, Internet).
  3. **`BLOCK-ATTACKER` (Gắn `in` trên `interface Vlan99`) & `BLOCK-TO-ATTACKER` (Gắn `out` trên `interface Vlan99`):**
     * `BLOCK-ATTACKER` (`in` trên `Vlan99`): Chặn mọi gói tin xuất phát từ `192.168.99.0/24` đi ra khỏi VLAN 99 (`T06`, `T11`).
     * `BLOCK-TO-ATTACKER` (`out` trên `Vlan99`): Chặn mọi gói tin từ bất kỳ nguồn nào định tuyến đi vào `192.168.99.0/24` (`T07`), đảm bảo **cô lập hai chiều tuyệt đối**.

* [ ] Áp dụng bộ lệnh chuẩn hóa trên CLI của `CoreSW-Nhom8`:
  ```cisco
  enable
  configure terminal
  !
  ! === 1. Cap nhat HR-ACL ===
  no ip access-list extended HR-ACL
  ip access-list extended HR-ACL
   deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
   permit ip any any
  exit
  !
  ! === 2. Cap nhat FIN-ACL (Chan Finance -> HR, Finance -> IT, chan SSH -> Server) ===
  no ip access-list extended FIN-ACL
  ip access-list extended FIN-ACL
   deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
   deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
   deny tcp 192.168.20.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 22
   permit ip any any
  exit
  !
  ! === 3. Co lap VLAN 99 Attacker 2 chieu ===
  no ip access-list extended BLOCK-ATTACKER
  ip access-list extended BLOCK-ATTACKER
   deny ip 192.168.99.0 0.0.0.255 any
   permit ip any any
  exit
  !
  no ip access-list extended BLOCK-TO-ATTACKER
  ip access-list extended BLOCK-TO-ATTACKER
   deny ip any 192.168.99.0 0.0.0.255
   permit ip any any
  exit
  !
  ! === 4. Gan ACL vao cac cong SVI (Fix BUG-01 & BUG-03) ===
  interface Vlan10
   ip access-group HR-ACL in
  exit
  !
  interface Vlan20
   ip access-group FIN-ACL in
  exit
  !
  interface Vlan99
   ip access-group BLOCK-ATTACKER in
   ip access-group BLOCK-TO-ATTACKER out
  exit
  !
  end
  write memory
  ```
* [ ] Chạy `show ip access-lists` và `show ip interface Vlan10`, `Vlan20`, `Vlan99` để xác nhận dòng `Inbound access list is ...` và `Outgoing access list is BLOCK-TO-ATTACKER` đã hiển thị đầy đủ.

### Bước 2.3: Rà soát & thống nhất cấu hình SSHv2 quản trị an toàn (Fix `BUG-05`)
* [ ] Kiểm tra cấu hình SSHv2 hiện tại trên `CoreSW-Nhom8`:
  * `ip ssh version 2`, `ip ssh time-out 60`, `ip ssh authentication-retries 3`.
  * Standard ACL `SSH-MGMT`: chỉ `permit 192.168.30.0 0.0.0.255` (IT) và `permit 192.168.40.0 0.0.0.255` (Management), cuối cùng `deny any`.
  * `line vty 0 15`: `transport input ssh`, `login local`, `access-class SSH-MGMT in`.
* [ ] **Điểm cần chốt dứt khoát với TV1 & TV3 (theo `BUG-05`):**
  * Hiện tại bản `v1`, ma trận [`TEST_MATRIX_NHOM8.md`](../qa/TEST_MATRIX_NHOM8.md) và kịch bản demo [`KICH_BAN_DEMO_VA_QA.md`](../report/KICH_BAN_DEMO_VA_QA.md) đều dùng `username ITADMIN privilege 15 secret Cisco@123`.
  * **Khuyến nghị thống nhất:**
    * Đổi `ip domain-name nhom8.internal` (tạo lại RSA 1024-bit nếu đổi domain: `crypto key generate rsa modulus 1024`).
    * **Giữ nguyên** `username ITADMIN privilege 15 secret Cisco@123` (hoặc nếu đổi sang `itadmin` / `Cisco@Nhom8` thì phải cập nhật đồng bộ lại [`KICH_BAN_DEMO_VA_QA.md`](../report/KICH_BAN_DEMO_VA_QA.md) và thông báo TV3 chụp lại ảnh `T08`/`T09`).
* [ ] *(Tùy chọn tăng cường nếu được nhóm đồng thuận)*: Cấu hình SSHv2 tương tự trên `AccessSW1-Nhom8`, `AccessSW2-Nhom8` và `EdgeRouter-Nhom8` (chỉ thêm khi có SVI quản trị trên Access Switch; nếu Access Switch không có IP quản trị thì ghi rõ trong Chương 3 lý do quản trị tập trung tại `CoreSW-Nhom8` qua console/SSH).
* [x] Cập nhật đồng bộ toàn bộ cấu hình cuối vào file [`Configs/CORE-SW-Nhom8.txt`](../../Configs/CORE-SW-Nhom8.txt) trong VS Code (sử dụng `show running-config` từ Packet Tracer để đối chiếu 100% không sai khác).

---

## GIAI ĐOẠN 3: CẤU HÌNH CỤM MÁY CHỦ DỊCH VỤ (VLAN 50 - FIX `BUG-04`)

### Bước 3.1: Cấu hình `DNS-Server` (`192.168.50.11`)
* [ ] Mở thiết bị **`DNS-Server`** trong `NETWORK_NHOM8_v2_Security.pkt`:
  * Kiểm tra tab **Desktop > IP Configuration**:
    * IPv4 Address: `192.168.50.11`
    * Subnet Mask: `255.255.255.0`
    * Default Gateway: `192.168.50.1`
    * DNS Server: `192.168.50.11`
  * Chuyển sang tab **Services > DNS**:
    * Chọn **DNS Service: `ON`**.
    * Thêm các bản ghi **A Record**:
      * Name: `portal.nhom8.internal` | Type: `A Record` | Address: `192.168.50.12` $\rightarrow$ Bấm **Add**.
      * *(Tùy chọn bổ sung)* Name: `www.nhom8.internal` | Type: `A Record` | Address: `192.168.50.12` $\rightarrow$ Bấm **Add**.
      * *(Tùy chọn bổ sung)* Name: `ftp.nhom8.internal` | Type: `A Record` | Address: `192.168.50.12` *(hoặc IP thực tế của FTP Server nếu tách máy chủ)* $\rightarrow$ Bấm **Add**.

### Bước 3.2: Cấu hình `WEB-Server` (`192.168.50.12`) & dịch vụ FTP
* [ ] Mở thiết bị **`WEB-Server`** trong `NETWORK_NHOM8_v2_Security.pkt`:
  * Kiểm tra tab **Desktop > IP Configuration**: IP `192.168.50.12`, Mask `255.255.255.0`, Gateway `192.168.50.1`, DNS `192.168.50.11`.
  * Chuyển sang tab **Services > HTTP**:
    * Đảm bảo **HTTP** và **HTTPS** ở trạng thái **`ON`**.
    * Tìm file `index.html`, bấm **edit**, cập nhật nội dung rõ ràng mang dấu ấn Nhóm 8:
      ```html
      <html>
      <head><title>HE THONG MANG NOI BO - NHOM 8</title></head>
      <body style="font-family: Arial, sans-serif; text-align: center; margin-top: 40px;">
        <h1 style="color: #004080;">HE THONG MANG NOI BO - NHOM 8</h1>
        <p>Cong thong tin doanh nghiep - VLAN 50 (Server Farm)</p>
        <p>Ten mien noi bo: <b>portal.nhom8.internal</b> (192.168.50.12)</p>
      </body>
      </html>
      ```
    * Bấm **Save** (xác nhận ghi đè `index.html`).
  * Chuyển sang tab **Services > FTP**:
    * Đảm bảo **FTP Service: `ON`**, giữ/kiểm tra tài khoản `cisco` / `cisco` (hoặc bổ sung tài khoản riêng của nhóm nhưng vẫn giữ `cisco` để không hỏng test `T05` của TV3) với đủ quyền `Read`, `Write`, `Delete`, `Rename`, `List`.
  * Kiểm tra xem các máy chủ khác trong VLAN 50 (nếu có máy thứ 3 như `FTP-Server` hoặc `TFTP-Server` nối vào `Fa0/9`) có đúng IP `.50.x` và Gateway `192.168.50.1` không.

### Bước 3.3: Kiểm tra cấu hình DNS trên các PC trạm
* [ ] Kiểm tra nhanh tab **Desktop > IP Configuration** trên các máy đại diện (`HR-PC1`, `HR-PC2`, `FIN-PC1`, `IT-PC1`, `MGMT-PC1`):
  * Đảm bảo ô **DNS Server** đã điền **`192.168.50.11`** (tránh trường hợp để trống `0.0.0.0` khiến trình duyệt không phân giải được `http://portal.nhom8.internal`).

---

## GIAI ĐOẠN 4: TỰ KIỂM THỬ (SMOKE TEST) & BÀN GIAO BẢN `v2` CHO TV3

Trước khi gửi `NETWORK_NHOM8_v2_Security.pkt` cho TV3 chạy nghiệm thu chính thức (`T01`–`T13`), bạn **bắt buộc phải tự chạy kiểm tra nhanh** để chắc chắn 100% không còn ca nào FAIL:

* [ ] **Kiểm tra `T01` (Cùng VLAN):** `HR-PC1` (`192.168.10.10`) `ping 192.168.10.20` $\rightarrow$ **Thành công**.
* [ ] **Kiểm tra `T02` (Chặn HR $\rightarrow$ Finance):** `HR-PC1` `ping 192.168.20.10` $\rightarrow$ **`Destination host unreachable`** (100% bị chặn).
* [ ] **Kiểm tra `T03` (Chặn Finance $\rightarrow$ HR):** `FIN-PC1` `ping 192.168.10.10` $\rightarrow$ **`Destination host unreachable`** (100% bị chặn).
* [ ] **Kiểm tra `T04` (Chặn Finance $\rightarrow$ IT):** `FIN-PC1` `ping 192.168.30.10` $\rightarrow$ **`Destination host unreachable`** (100% bị chặn).
* [ ] **Kiểm tra `T05` (HTTP/DNS/FTP):**
  * Trên `IT-PC1` mở **Command Prompt**: `nslookup portal.nhom8.internal` $\rightarrow$ trả về `192.168.50.12`.
  * Trên `IT-PC1` và `HR-PC1` mở **Web Browser**: truy cập **`http://portal.nhom8.internal`** $\rightarrow$ hiển thị trang `"HE THONG MANG NOI BO - NHOM 8"`.
  * Trên `IT-PC1` chạy `ftp 192.168.50.12` $\rightarrow$ đăng nhập thành công.
* [ ] **Kiểm tra `T06` & `T07` (Cô lập 2 chiều VLAN 99):**
  * `ATTACKER-PC` (`192.168.99.10`) `ping 192.168.50.12` và `ping 8.8.8.8` $\rightarrow$ **Bị chặn 100%**.
  * `IT-PC1` (`192.168.30.10`) `ping 192.168.99.10` $\rightarrow$ **Bị chặn 100%**.
* [ ] **Kiểm tra `T08` & `T09` (SSHv2):**
  * `IT-PC1` (`ssh -l ITADMIN 192.168.30.1`) và `MGMT-PC1` (`ssh -l ITADMIN 192.168.40.1`) $\rightarrow$ vào được `CoreSW-Nhom8#`.
  * `FIN-PC1` và `ATTACKER-PC` SSH/Telnet $\rightarrow$ `% Connection refused by remote host`.
* [ ] **Kiểm tra `T10` (Internet & NAT):** `IT-PC1` `ping 8.8.8.8` $\rightarrow$ **Thành công**, `show ip nat translations` trên `EdgeRouter-Nhom8` có bản dịch.
* [ ] **Kiểm tra `T12` (Simulation Mode sơ bộ):** Thả gói PDU từ `HR-PC1` sang `FIN-PC1` $\rightarrow$ thấy dấu **X đỏ** tại `CoreSW-Nhom8` và thông báo ACL drop ở Layer 3.
* [ ] **Lưu bền vững cấu hình (BẮT BUỘC):**
  * Chạy `write memory` trên `CoreSW-Nhom8`, `AccessSW1-Nhom8`, `AccessSW2-Nhom8`, `EdgeRouter-Nhom8`, `ISP-Internet`.
  * Bấm **Save** trên Packet Tracer cho file **`NETWORK_NHOM8_v2_Security.pkt`**.
  * Đóng Packet Tracer rồi mở lại `NETWORK_NHOM8_v2_Security.pkt`, chạy `show ip access-lists` và `show ip interface Vlan10` để chắc chắn cấu hình không bị mất khi reload.
* [ ] **Bàn giao cho Thành viên 3:** Đẩy `NETWORK_NHOM8_v2_Security.pkt` và 3 file cập nhật trong [`Configs/`](../../Configs/) lên GitHub / Google Drive và nhắn TV3 chạy nghiệm thu đợt 2 để chốt `NETWORK_NHOM8_FINAL.pkt`.

---

## GIAI ĐOẠN 5: VIẾT CHƯƠNG 3 BÁO CÁO KỸ THUẬT (`BAN_THAO_CHUONG_3.md` & GHÉP BÁO CÁO)

> **Đồng bộ định dạng với nhóm:** Hiện nhóm đã có bản thảo Markdown [`docs/report/BAN_THAO_CHUONG_1_CHUONG_2.md`](../report/BAN_THAO_CHUONG_1_CHUONG_2.md), file LaTeX [`thesis/main.tex`](../../thesis/main.tex) và báo cáo Word [`docs/report/BaoCao_KyThuat_Nhom8_TV3.docx`](../report/BaoCao_KyThuat_Nhom8_TV3.docx). TV2 cần soạn bản thảo chi tiết Chương 3 tại [`docs/report/BAN_THAO_CHUONG_3.md`](../report/BAN_THAO_CHUONG_3.md) (và điền vào mục `\section{Chương 3: ...}` trong [`thesis/main.tex`](../../thesis/main.tex) nếu nhóm xuất PDF từ LaTeX, đồng thời gửi TV3 ghép vào file Word).

* [ ] **3.1. Triển khai chuyển mạch tầng Access và đường truyền Trunk (Access Layer Switching):**
  * Giải thích vai trò của `AccessSW1-Nhom8` và `AccessSW2-Nhom8` trong mô hình 3 tầng.
  * Giải thích cơ chế **Access Port** vs **Trunk Port (IEEE 802.1Q)**, vai trò của `switchport trunk allowed vlan` (hạn chế broadcast không cần thiết đi xuống Access Switch không chứa VLAN đó) và tính năng **`spanning-tree portfast`** (bỏ qua 30 giây trạng thái Listening/Learning để máy trạm kết nối ngay lập tức).
  * Trình bày bảng Port Mapping và trích dẫn CLI của `Configs/Access-SW1-Nhom8.txt` & `Configs/Access-SW2-Nhom8.txt` kèm bảng giải thích từng câu lệnh.

* [ ] **3.2. Thiết kế và triển khai chính sách kiểm soát truy cập (Extended ACL):**
  * Phân biệt lý thuyết **Standard ACL (1–99)** và **Extended ACL (100–199 / Named)**: tiêu chí lọc, vị trí đặt tối ưu (Standard gần đích / VTY; Extended đặt chiều **`in` gần nguồn nhất** trên SVI để drop gói tin trước khi định tuyến).
  * Phân tích nguyên tắc xử lý **Top-down (First Match)** và **Implicit Deny (`deny ip any any`)** ở cuối mỗi ACL.
  * Trình bày **Ma trận luật lọc Extended ACL của Nhóm 8**:
    * `HR-ACL` trên `Vlan10 in` (chặn `HR → Finance`).
    * `FIN-ACL` trên `Vlan20 in` (chặn `Finance → HR`, `Finance → IT`, chặn SSH tới VLAN 50).
    * Cô lập 2 chiều VLAN 99 bằng `BLOCK-ATTACKER` (`Vlan99 in`) và `BLOCK-TO-ATTACKER` (`Vlan99 out`).
  * Giải thích bài học kỹ thuật từ Audit đợt 1 (`BUG-01` quên gắn SVI, `BUG-03` thiếu chiều `out` trên `Vlan99`).

* [ ] **3.3. Tăng cường bảo mật quản trị thiết bị bằng SSHv2 (Management Plane Hardening):**
  * Phân tích lỗ hổng của Telnet (truyền plaintext, nguy cơ sniffing/MITM) so với SSHv2 (RFC 4253, mã hóa khóa bất đối xứng RSA 1024-bit + mã hóa phiên đối xứng AES).
  * Giải thích quy trình cấu hình từng bước: `ip domain-name`, `username ... privilege 15 secret` (lưu ý `secret` băm mật khẩu mạnh hơn `password`), `crypto key generate rsa modulus 1024`, `ip ssh version 2`, `transport input ssh`, `login local`.
  * Phân tích cách kết hợp **Standard ACL `SSH-MGMT`** (`permit` VLAN 30 & VLAN 40, `deny any`) gắn qua `access-class SSH-MGMT in` trên `line vty 0 15`.

* [ ] **3.4. Triển khai cụm máy chủ dịch vụ nội bộ (Server Farm - VLAN 50):**
  * Kiến trúc VLAN 50 (`192.168.50.0/24`): phân tách vùng máy chủ khỏi vùng người dùng cuối.
  * Cơ chế hoạt động và cấu hình thực tế của **`DNS-Server` (`192.168.50.11`)** với bản ghi A Record `portal.nhom8.internal`, **`WEB-Server` (`192.168.50.12`)** với HTTP/HTTPS + `index.html` nội bộ, và dịch vụ **FTP**.
  * Mô tả luồng gói tin thực tế khi một nhân viên HR/IT mở trình duyệt gõ `http://portal.nhom8.internal` (DNS Query qua SVI sang `192.168.50.11` $\rightarrow$ nhận IP `192.168.50.12` $\rightarrow$ HTTP GET tới `WEB-Server`).

---

## GIAI ĐOẠN 6: HOÀN THIỆN BẢO VỆ, LIVE DEMO & CÂU HỎI VẤN ĐÁP (TUẦN 4)

### Bước 6.1: Tải bản chốt `NETWORK_NHOM8_FINAL.pkt` & luyện thao tác CLI
* [ ] Sau khi TV3 chốt `NETWORK_NHOM8_FINAL.pkt`, tải về lưu sẵn trên laptop cá nhân (bắt buộc theo quy định bảo vệ của [`PROJECT_PLAN.md`](PROJECT_PLAN.md)).
* [ ] Luyện nhuần nhuyễn **Bước 3 trong [`KICH_BAN_DEMO_VA_QA.md`](../report/KICH_BAN_DEMO_VA_QA.md)** (thời lượng 60 giây):
  1. Trên `CoreSW-Nhom8` gõ `show ip access-lists` và giải thích từng dòng rule + bộ đếm `matches`.
  2. Gõ `show running-config | section line vty` (hoặc `show ip ssh`) để chỉ ra `transport input ssh` và `access-class SSH-MGMT in`.
  3. Mở `IT-PC1` gõ `ssh -l ITADMIN 192.168.30.1` $\rightarrow$ vào được `CoreSW-Nhom8#`.
  4. Mở `FIN-PC1` gõ `ssh -l ITADMIN 192.168.20.1` $\rightarrow$ chứng minh bị từ chối `% Connection refused by remote host`.
* [ ] Luyện phần thuyết trình **Slide 7 – 10** (~2.5 phút) trong [`Slide_BaoVe_Nhom8.pptx`](../report/Slide_BaoVe_Nhom8.pptx).

### Bước 6.2: Bộ câu hỏi vấn đáp trọng tâm phần Thành viên 2
1. **Tại sao nên gắn Extended ACL (`HR-ACL`, `FIN-ACL`) theo chiều `in` trên SVI thay vì chiều `out`?**
   > *Trả lời:* Extended ACL lọc được cả IP nguồn, IP đích, giao thức và port, nên nguyên tắc vàng là đặt **càng gần nguồn càng tốt** (chiều `in` trên SVI nguồn). Như vậy gói tin vi phạm bị hủy ngay khi bước vào Core Switch trước khi tốn tài nguyên tra bảng định tuyến.
2. **Tại sao `BLOCK-ATTACKER` gắn chiều `in` trên `Vlan99` vẫn chưa đủ để cô lập Attacker?**
   > *Trả lời:* Chiều `in` trên `Vlan99` chỉ kiểm tra gói tin đi **từ** `192.168.99.0/24` ra các VLAN khác. Các máy nội bộ vẫn có thể gửi gói tin (ví dụ Echo Request) **vào** `Vlan99` theo chiều `out`. Vì vậy phải gắn thêm `BLOCK-TO-ATTACKER` theo chiều `out` trên `interface Vlan99` để chặn cả hai chiều.
3. **Điều gì xảy ra nếu viết xong `deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255` mà quên dòng `permit ip any any` ở cuối?**
   > *Trả lời:* Do cơ chế **Implicit Deny** ẩn ở cuối mọi ACL, toàn bộ lưu lượng khác từ HR (đi Server VLAN 50, DNS, Internet...) đều bị chặn hết chứ không chỉ riêng Finance.
4. **Trong `FIN-ACL`, nếu đưa dòng `permit ip any any` lên trước dòng `deny`, kết quả sẽ ra sao?**
   > *Trả lời:* IOS xử lý ACL theo thứ tự **từ trên xuống dưới (top-down)** và dừng ngay ở dòng khớp đầu tiên (*first match*). Nếu `permit ip any any` nằm trên cùng thì mọi gói tin đều khớp và được cho qua, các dòng `deny` bên dưới sẽ bị vô hiệu hóa hoàn toàn.
5. **Tại sao dùng `access-class SSH-MGMT in` trên `line vty 0 15` mà không gắn trực tiếp vào cổng SVI, và dùng Standard ACL có hợp lý không?**
   > *Trả lời:* Cổng VTY là giao diện điều khiển truy cập quản trị từ xa vào thiết bị; lệnh `access-class` trên `line vty` chỉ kiểm soát phiên quản trị tới chính Switch mà không ảnh hưởng đến lưu lượng chuyển tiếp dữ liệu giữa các phòng ban. Dùng Standard ACL (`SSH-MGMT`) là hợp lý vì ở đây chỉ cần xác định **IP nguồn** được phép quản trị (`VLAN 30` và `VLAN 40`), rất gọn và chuẩn Cisco.
6. **Chức năng của `spanning-tree portfast` và `switchport trunk allowed vlan` trên Access Switch là gì?**
   > *Trả lời:* `portfast` giúp cổng nối PC chuyển thẳng sang trạng thái `Forwarding` thay vì chờ 30 giây (Listening + Learning) của STP, tránh lỗi timeout khi PC khởi động hoặc xin DHCP. `trunk allowed vlan` giới hạn chỉ những VLAN thực sự có trên Access Switch đó mới được đi qua đường Trunk, giảm lưu lượng broadcast thừa và tăng bảo mật Layer 2.
