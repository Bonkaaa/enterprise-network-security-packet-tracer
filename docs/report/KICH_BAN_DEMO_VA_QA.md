# KỊCH BẢN THUYẾT TRÌNH, LIVE DEMO & BỘ CÂU HỎI VẤN ĐÁP — NHÓM 8

**Đề tài:** Thiết kế và mô phỏng hệ thống mạng doanh nghiệp an toàn sử dụng VLAN, Inter-VLAN Routing và ACL trên Cisco Packet Tracer  
**Tổng thời lượng dự kiến:** 12–15 phút (Thuyết trình slide: 7–8 phút | Live Demo Packet Tracer: 5 phút | Vấn đáp Q&A: tùy giảng viên)

---

## 1. PHÂN CÔNG THUYẾT TRÌNH SLIDE (7–8 PHÚT)

| Thứ tự | Phụ trách | Slide phụ trách | Thời lượng | Nội dung trọng tâm cần nói |
|:---:|---|:---:|:---:|---|
| **1** | **Thành viên 1 (Trưởng nhóm)** | Slide 1 – 6 | ~3 phút | Giới thiệu Nhóm 8 & bối cảnh doanh nghiệp 100–200 nhân viên; mục tiêu đề tài; kiến trúc phân cấp 3 tầng (Edge–Core–Access); bảng quy hoạch 6 VLAN + 2 link `/30`; lý do chọn SVI Layer 3 trên Catalyst 3560 và thiết kế NAT/PAT ra ISP `8.8.8.8`. |
| **2** | **Thành viên 2 (Bảo mật & Dịch vụ)** | Slide 7 – 10 | ~2.5 phút | Cơ chế Access Port + Trunk 802.1Q + PortFast trên AccessSW1/2; ma trận quyền & chính sách Extended ACL (`HR-ACL`, `FIN-ACL`, cô lập 2 chiều VLAN 99); quản trị an toàn SSHv2 + RSA 1024 + `access-class SSH-MGMT in` trên VTY; triển khai máy chủ HTTP/DNS/FTP tại VLAN 50. |
| **3** | **Thành viên 3 (QA & Báo cáo)** | Slide 11 – 17 | ~2.5 phút | Phương pháp kiểm thử 2 pha (Realtime Mode + Simulation Mode); quy trình kiểm thử thực tế phát hiện và khắc phục lỗi từ bản `v1` lên bản hoàn thiện; trình bày các ảnh minh chứng nổi bật (NAT/PAT, SSH phân quyền, ACL chặn gói tin); tổng kết hạn chế thực tế và hướng phát triển hệ thống. |

---

## 2. KỊCH BẢN LIVE DEMO TRỰC TIẾP TRÊN PACKET TRACER (5 PHÚT)

> **Chuẩn bị bắt buộc trước giờ bảo vệ (CỰC KỲ QUAN TRỌNG):**
> 1. Cả 3 thành viên đều mở sẵn **`NETWORK_NHOM8_FINAL.pkt`** bằng **Cisco Packet Tracer 9.0.1**, chờ toàn bộ đèn chuyển xanh (`Alt+D` Fast Forward Time).
> 2. **BẮT BUỘC nạp lại 4 dòng gắn ACL trên SVI của `CoreSW-Nhom8`** bằng cách copy-paste 10 dòng trong file **`Configs/APPLY-SVI-ACL-ON-OPEN.txt`** vào tab CLI của `CoreSW-Nhom8` (mất 3 giây — do bug của Cisco Packet Tracer 8.x/9.0 không lưu `ip access-group` trên SVI của Catalyst 3560 khi đóng/mở lại `.pkt`).
> 3. Mở sẵn 4 cửa sổ: `CoreSW-Nhom8` (CLI), `EdgeRouter-Nhom8` (CLI), `HR-PC1` (CMD), `IT-PC1` (CMD + Web Browser `http://portal.nhom8.internal`).

| Bước | Người thao tác | Thao tác trực tiếp trên Packet Tracer | Kết quả cần chỉ cho giảng viên thấy |
|:---:|---|---|---|
| **1** *(45s)* | **TV1** | Trên `CoreSW-Nhom8` gõ `show vlan brief`, `show interfaces trunk`, `show ip route`. | Đủ 6 VLAN (10, 20, 30, 40, 50, 99), 2 đường Trunk `Gi0/1` & `Gi0/2`, đủ 6 SVI `C` và default route `S* 0.0.0.0/0 via 10.0.0.1`. |
| **2** *(60s)* | **TV1** | Trên `IT-PC1` chạy `ping -t 8.8.8.8`; chuyển ngay sang `EdgeRouter-Nhom8` gõ `show ip nat translations` (rồi `Ctrl+C` trên `IT-PC1`). | Ping `8.8.8.8` thông; bảng NAT hiện rõ `Inside local 192.168.30.10` được dịch thành `Inside global 203.0.113.2` kèm port PAT. |
| **3** *(60s)* | **TV2** | Trên `CoreSW-Nhom8` gõ `show ip access-lists` và `show running-config \| section line vty`. Sau đó thử SSH từ `IT-PC1` (`ssh -l ITADMIN 192.168.30.1`) và từ `FIN-PC1` (`ssh -l ITADMIN 192.168.20.1`). | `IT-PC1` vào được `CoreSW-Nhom8#`; `FIN-PC1` bị `% Connection refused by remote host`. |
| **4** *(60s)* | **TV3** | Trên `HR-PC1` chạy `ping 192.168.10.20` (cùng VLAN HR) → **Thông**; chạy `ping 192.168.20.10` (Finance) → **Bị chặn**. Trên `ATTACKER-PC` chạy `ping 192.168.50.12` và `ping 8.8.8.8` → **Bị chặn 100%**. | Chứng minh kết nối hợp lệ hoạt động, truy cập trái chính sách bị chặn hoàn toàn; gõ lại `show ip access-lists` thấy bộ đếm `matches` tăng. |
| **5** *(75s)* | **TV3** | Bấm **Simulation** (`Shift+S`), lọc `ICMP`, thả PDU (`P`) từ `HR-PC1` sang `FIN-PC1` (hoặc `ATTACKER-PC` sang `WEB-Server`), bấm **Capture/Forward** từng bước. | Chỉ rõ gói tin đi qua AccessSW lên `CoreSW-Nhom8`, xuất hiện dấu **X đỏ**; bấm vào hộp PDU mở **OSI Model / Layer 3** cho giảng viên xem dòng ACL drop gói tin. |

---

## 3. BỘ 12 CÂU HỎI VẤN ĐÁP THƯỜNG GẶP & GỢI Ý TRẢ LỜI CHUẨN KỸ THUẬT

1. **Tại sao phải chia VLAN mà không đặt cả 100–200 máy trong 1 mạng LAN phẳng?**
   * *Trả lời:* Chia VLAN thu hẹp **Broadcast domain** (giảm nghẽn băng thông do ARP/Broadcast), phân tách ranh giới bảo mật theo phòng ban (ngăn mã độc hoặc người dùng trái phép quét ngang sang dữ liệu kế toán/server) và giúp quản trị địa chỉ IP có cấu trúc.

2. **Chuẩn IEEE 802.1Q hoạt động ở tầng nào và làm việc ra sao trên đường Trunk?**
   * *Trả lời:* Hoạt động ở **Layer 2 (Data Link)**. Khi Ethernet frame đi qua cổng Trunk giữa Access Switch và Core Switch, 802.1Q chèn thêm một thẻ **Tag 4-byte** (trong đó có trường **VLAN ID 12-bit**) vào tiêu đề frame để thiết bị đầu kia biết frame thuộc VLAN nào; các khung thuộc Native VLAN mặc định không gắn tag.

3. **Tại sao chọn định tuyến Inter-VLAN bằng SVI trên Switch Layer 3 (3560) thay vì Router-on-a-Stick?**
   * *Trả lời:* SVI (Switch Virtual Interface) định tuyến bằng phần cứng **ASIC (CEF)** ngay bên trong Core Switch với tốc độ chuyển mạch dây (*wire-speed*). Router-on-a-Stick đẩy toàn bộ lưu lượng giữa các VLAN lên xuống qua một sợi cáp vật lý duy nhất nối với Router nên dễ nghẽn cổ chai và có độ trễ cao hơn khi mở rộng lên 100–200 nhân viên.

4. **Tại sao trên `CoreSW-Nhom8` lại dùng cổng `FastEthernet0/24` kèm lệnh `no switchport` để nối lên `EdgeRouter-Nhom8`?**
   * *Trả lời:* Cisco Catalyst 3560-24PS trong Packet Tracer chỉ có 2 cổng GigabitEthernet (`Gi0/1`, `Gi0/2`) đã dùng làm đường Trunk nối xuống `AccessSW1` và `AccessSW2`. Lệnh `no switchport` chuyển `Fa0/24` từ cổng Switch Layer 2 thành **Routed Port (Layer 3)** để gán trực tiếp IP Point-to-Point `10.0.0.2/30` giao tiếp định tuyến với `EdgeRouter-Nhom8` (`10.0.0.1/30`).

5. **Phân biệt Standard ACL và Extended ACL? Vì sao nhóm đặt Extended ACL ở chiều `in` trên SVI?**
   * *Trả lời:* **Standard ACL** chỉ lọc theo địa chỉ IP nguồn (nên thường đặt gần đích, hoặc dùng gắn vào `line vty` như `SSH-MGMT`). **Extended ACL** lọc chi tiết theo IP nguồn, IP đích, giao thức (IP/TCP/UDP/ICMP) và cổng dịch vụ (như TCP/22, 80). Đặt Extended ACL ở **chiều `in` gần nguồn nhất** (SVI nguồn) giúp loại bỏ gói tin trái phép ngay trước khi Core Switch tra bảng định tuyến, tránh lãng phí tài nguyên định tuyến và băng thông.

6. **Nếu chỉ gắn `ip access-group BLOCK-ATTACKER in` trên `Vlan99`, máy từ mạng nội bộ ping sang Attacker thì chuyện gì xảy ra?**
   * *Trả lời:* Chiều `in` trên `Vlan99` chỉ kiểm soát gói đi **từ** VLAN 99 ra. Gói Echo Request từ nội bộ vẫn đi **vào** được máy Attacker (qua chiều `out` của `Vlan99`), chỉ có gói Echo Reply quay ra mới bị chặn. Để **cô lập hai chiều triệt để**, cần gắn thêm ACL chiều **`out`** trên `interface Vlan99` (hoặc chặn đích `192.168.99.0/24` ở các SVI nguồn).

7. **Thứ tự dòng trong ACL có quan trọng không? Implicit Deny là gì?**
   * *Trả lời:* Rất quan trọng — IOS xử lý ACL theo nguyên tắc **từ trên xuống dưới (top-down)** và dừng ngay ở dòng khớp đầu tiên (*first match*). Cuối mọi ACL luôn tồn tại một dòng ẩn **`deny ip any any` (Implicit Deny)**; vì vậy sau các dòng `deny` cụ thể (như chặn HR → Finance), phải thêm dòng `permit` rõ ràng nếu không mọi lưu lượng hợp lệ khác (như ra Server/Internet) sẽ bị chặn hết.

8. **Tại sao dùng SSHv2 thay cho Telnet và làm sao chỉ cho IT + Management đăng nhập vào Core Switch?**
   * *Trả lời:* Telnet truyền toàn bộ phiên làm việc (kể cả username/password) ở dạng bản rõ (*plaintext*), dễ bị nghe lén. SSHv2 mã hóa phiên kết nối bằng khóa RSA 1024-bit. Nhóm chặn hoàn toàn Telnet bằng `transport input ssh`, bật xác thực tài khoản cục bộ `login local`, và gắn Standard ACL `SSH-MGMT` (chỉ `permit` `192.168.30.0/24` và `192.168.40.0/24`) vào `line vty 0 15` bằng lệnh `access-class SSH-MGMT in`.

9. **Tại sao trên `CoreSW-Nhom8` đã có `ip route 0.0.0.0 0.0.0.0 10.0.0.1` mà trên `EdgeRouter-Nhom8` vẫn phải cấu hình 5 dòng static route trỏ ngược về `10.0.0.2`?**
   * *Trả lời:* Default route trên Core Switch chỉ dẫn gói tin **chiều đi** ra EdgeRouter. Khi gói phản hồi từ `8.8.8.8` quay về EdgeRouter và được giải NAT (*un-NAT*) trở lại địa chỉ IP private `192.168.x.x`, EdgeRouter không trực tiếp kết nối với các VLAN nội bộ nên **bắt buộc phải có return static route** trỏ qua `10.0.0.2` thì gói trả lời mới về được máy trạm.

10. **NAT/PAT Overload hoạt động thế nào trong mô hình và làm sao kiểm chứng bằng lệnh?**
    * *Trả lời:* Các địa chỉ nội bộ `192.168.x.x` là IP Private không định tuyến được trên Internet. `EdgeRouter-Nhom8` dùng `ip nat inside source list 1 interface Gi0/1 overload` để ánh xạ nhiều IP Private (từ VLAN 10–50) ra chung 1 IP Public `203.0.113.2` phân biệt bằng số cổng nguồn (PAT). Kiểm chứng bằng cách ping `8.8.8.8` từ máy trạm và chạy `show ip nat translations` trên EdgeRouter (thấy rõ cặp `Inside local 192.168.30.10:xx` ↔ `Inside global 203.0.113.2:xx`).

11. **Vì sao khi chạy kiểm thử `T02`, `T04`, `T05` đôi khi gói ping đầu tiên bị `Request timed out` rồi 3 gói sau mới `Reply`?**
    * *Trả lời:* Đó là hiện tượng **ARP resolution** bình thường ở lần đầu tiên truyền gói tin giữa các host/gateway khi bảng ARP chưa có ánh xạ IP–MAC. Gói ICMP đầu tiên hết thời gian chờ trong lúc thiết bị gửi ARP Request để học địa chỉ MAC; từ gói thứ 2 trở đi bảng ARP đã có mục tương ứng nên trả lời thành công (`TTL=127` vì đã qua 1 hop định tuyến tại CoreSW).

12. **Mô hình hiện tại có những hạn chế bảo mật nào nếu đem áp dụng ra doanh nghiệp thật?**
    * *Trả lời:* Có 4 hạn chế chính: (1) Extended ACL trên Switch là lọc gói **không trạng thái (stateless)**, không thay thế được tường lửa có trạng thái/NGFW (như Cisco ASA/FTD có IPS/IDS); (2) Chưa có phòng thủ Layer 2 trên Access Switch (Port Security, DHCP Snooping, Dynamic ARP Inspection); (3) Thiếu dự phòng thiết bị (Single Point of Failure tại CoreSW và EdgeRouter, chưa có HSRP/EtherChannel/Dual-ISP); (4) Số lượng PC trong Packet Tracer chỉ mang tính đại diện, không phản ánh hiệu năng tải thực tế của 100–200 người dùng.

13. **Vì sao khi kiểm chứng tắt riêng `HR-ACL` trên `Vlan10` mà `HR-PC1` ping sang `FIN-PC1` vẫn không thấy Reply (`Request timed out`)?**
    * *Trả lời:* Đây chính là bằng chứng bảo vệ hai chiều độc lập. Khi gỡ `HR-ACL`, gói **ICMP Echo Request** từ HR đã đi tới được `FIN-PC1`, nhưng gói **ICMP Echo Reply** từ `FIN-PC1` quay về lại đi vào `Vlan20` và bị **`FIN-ACL`** chặn đứng nên `HR-PC1` báo `Request timed out` thay vì `Destination host unreachable`. Chỉ khi tắt tạm cả `HR-ACL` lẫn `FIN-ACL` thì ping mới nhận `4/4 Reply`, và bật lại thì bị chặn ngay lập tức.

14. **Nhóm phát hiện hạn chế nào của phần mềm Cisco Packet Tracer 9.0 khi triển khai ACL trên Switch Catalyst 3560?**
    * *Trả lời:* Trên Catalyst 3560 (IOS `12.2(37)SE1`) trong Packet Tracer, lệnh `ip access-group` gắn trên SVI (`interface Vlan10/20/99`) hoạt động chính xác trên RAM nhưng có bug không được lưu xuống NVRAM khi reload tệp `.pkt`. Nhóm đã khắc phục bằng tệp kịch bản nạp nhanh `Configs/APPLY-SVI-ACL-ON-OPEN.txt` và xác minh đầy đủ qua cả Realtime Mode lẫn Simulation Mode (xuất hiện dấu X đỏ và dòng khớp luật `HR-ACL` ở Layer 3).
