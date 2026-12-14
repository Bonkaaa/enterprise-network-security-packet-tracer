# BẢN THẢO BÁO CÁO KỸ THUẬT: CHƯƠNG 1 & CHƯƠNG 2
## ĐỀ TÀI: THIẾT KẾ VÀ MÔ PHỎNG HỆ THỐNG MẠNG DOANH NGHIỆP AN TOÀN SỬ DỤNG VLAN, INTER-VLAN ROUTING VÀ ACL TRÊN CISCO PACKET TRACER
**Học phần:** Thiết kế, Cài đặt và Quản trị Mạng  
**Đơn vị thực hiện:** Nhóm 8  
**Tác giả phần này:** Thành viên 1: Nguyễn Hữu Kiên (MSSV: 20237451 - Trưởng nhóm — Kỹ sư Thiết kế Mạng & Định tuyến Core)  
**Tài liệu tham chiếu:** [`docs/plans/PROJECT_PLAN.md`](../plans/PROJECT_PLAN.md) | File Packet Tracer: [`NETWORK_NHOM8_v1_Core.pkt`](../../NETWORK_NHOM8_v1_Core.pkt)

---

# CHƯƠNG 1: TỔNG QUAN ĐỀ TÀI VÀ PHÂN TÍCH YÊU CẦU HỆ THỐNG

## 1.1. ĐẶT VẤN ĐỀ VÀ BỐI CẢNH DOANH NGHIỆP

### 1.1.1. Bối cảnh hoạt động của doanh nghiệp
Trong kỷ nguyên số hóa và điện toán đám mây, mạng cục bộ doanh nghiệp (LAN - Local Area Network) đóng vai trò là xương sống kết nối toàn bộ hoạt động giao tiếp, chia sẻ tài nguyên và xử lý nghiệp vụ hàng ngày. Đề tài hướng tới mô hình một doanh nghiệp công nghệ quy mô vừa với số lượng nhân sự dao động từ **100 đến 200 nhân viên**, bao gồm 4 khối phòng ban chức năng chính và 1 trung tâm máy chủ ứng dụng nội bộ (Server Room):
1. **Phòng Nhân sự (Human Resources - HR):** Chịu trách nhiệm quản lý toàn bộ hồ sơ nhân sự, dữ liệu bảo hiểm xã hội, hợp đồng lao động và thông tin tuyển dụng. Đây là nhóm thông tin cá nhân cần bảo vệ quyền riêng tư nghiêm ngặt.
2. **Phòng Kế toán - Tài chính (Finance):** Vận hành hệ thống phần mềm kế toán, thông tin tài khoản ngân hàng, báo cáo thuế, doanh thu và bảng chi trả lương định kỳ của doanh nghiệp. Đây là khu vực lưu trữ dữ liệu tài chính cốt lõi, luôn là mục tiêu hàng đầu của các cuộc tấn công đánh cắp dữ liệu tống tiền (Ransomware) [1].
3. **Phòng Công nghệ thông tin (IT Support & Operations):** Đội ngũ kỹ sư trực tiếp quản trị, vận hành hệ thống máy tính, máy chủ và các thiết bị mạng lõi (Core Switch, Router, Firewall). Phòng IT nắm giữ tài khoản đặc quyền (Privileged Accounts) có thể truy cập cấu hình toàn mạng.
4. **Ban Giám đốc (Management):** Lãnh đạo cấp cao cần truy cập liên tục vào các hệ thống báo cáo quản trị tổng hợp, dữ liệu kinh doanh chiến lược và chỉ đạo điều hành.
5. **Khu vực máy chủ ứng dụng (Server Room):** Trung tâm dữ liệu thu nhỏ của doanh nghiệp, cung cấp các dịch vụ nội bộ thiết yếu gồm Cổng thông tin nội bộ (Web Portal - HTTP), Hệ thống phân giải tên miền (DNS) và Máy chủ lưu trữ/trao đổi tập tin (FTP).

### 1.1.2. Những nguy cơ và hạn chế của mô hình mạng phẳng truyền thống (Flat Network)
Trong các doanh nghiệp vừa và nhỏ (SMEs), mô hình mạng phẳng (Flat Network — toàn bộ các máy tính, máy chủ cùng cắm chung vào các Switch Layer 2 và dùng chung một dải địa chỉ IP, một miền quảng bá Broadcast Domain duy nhất) vẫn còn được áp dụng phổ biến do tính chất triển khai nhanh và chi phí ban đầu thấp. Tuy nhiên, theo các nghiên cứu về an ninh mạng doanh nghiệp của Cisco [2] và Viện Tiêu chuẩn & Công nghệ Quốc gia Hoa Kỳ (NIST) [3], mô hình này bộc lộ những rủi ro an ninh và tắc nghẽn vận hành vô cùng nghiêm trọng:

* **Nguy cơ bão quảng bá (Broadcast Storm):**
  Trong một Broadcast Domain có từ 100–200 thiết bị, lưu lượng quảng bá từ các giao thức ARP, DHCP Discover, NetBIOS liên tục được Switch gửi tràn (flood) ra tất cả các cổng. Khi số lượng máy trạm tăng cao hoặc xảy ra vòng lặp lặp gói (switching loop), hiện tượng bão quảng bá sẽ làm tê liệt toàn bộ băng thông mạng nội bộ, đẩy mức sử dụng CPU của Switch lên ngưỡng 100% [2].

> 📷 **GỢI Ý HÌNH ẢNH ĐẠI DIỆN: Hình 1.1 - Mô hình mạng phẳng (Flat Network) và nguy cơ bão quảng bá**  
> * **Mục đích:** Hình ảnh đại diện trực quan cho thấy khi một máy gửi bản tin Broadcast (ARP/DHCP), bản tin bị tràn ra toàn bộ Switch và ảnh hưởng tới tất cả các phòng ban trong mạng phẳng.  
> * **Gợi ý tìm kiếm trên Google Image / Pinterest:** `"flat network vs segmented network broadcast storm diagram"` hoặc `"broadcast domain flat network switch diagram"`.

* **Nguy cơ rò rỉ dữ liệu và truy cập trái phép giữa các phòng ban:**
  Do không có ranh giới phân tách lớp mạng, bất kỳ một máy tính nào ở phòng Nhân sự (HR) cũng có thể trực tiếp gửi gói tin ping, quét cổng dịch vụ (port scan bằng Nmap, Angry IP) tới máy tính của kế toán trưởng ở phòng Finance để tìm kiếm các thư mục chia sẻ (SMB share) không đặt mật khẩu, dẫn tới nguy cơ lộ lọt bảng lương và số liệu tài chính tuyệt mật.

* **Nguy cơ lây lan mã độc theo chiều ngang (Lateral Movement):**
  Theo Báo cáo Điều tra Vi phạm Dữ liệu hàng năm của Verizon (Verizon DBIR) [1], hơn 70% các vụ rò rỉ dữ liệu doanh nghiệp bắt nguồn từ việc một thiết bị của người dùng cuối bị lây nhiễm mã độc (qua email phishing hoặc cắm USB lạ). Trong mạng phẳng, sau khi xâm nhập thành công một máy trạm, tin tặc dễ dàng thực hiện kỹ thuật di chuyển ngang (*Lateral Movement* — định danh kỹ thuật **T1021** và **T1046** trong Khung an ninh mạng MITRE ATT&CK [4]), từ đó nhanh chóng kiểm soát toàn bộ máy chủ dữ liệu trong mạng LAN chỉ trong thời gian ngắn mà không gặp bất kỳ rào cản ngăn chặn nào.

> 📷 **GỢI Ý HÌNH ẢNH ĐẠI DIỆN: Hình 1.2 - Minh họa hành vi di chuyển ngang (Lateral Movement) theo khung MITRE ATT&CK**  
> * **Mục đích:** Hình ảnh đại diện cho thấy tin tặc sau khi chiếm quyền điều khiển 1 máy trạm sẽ quét mạng và lây lan sang các máy trạm kế bên và máy chủ nội bộ.  
> * **Gợi ý tìm kiếm trên Google Image:** `"lateral movement cyber attack enterprise network diagram"` hoặc `"MITRE ATT&CK lateral movement diagram"`.

* **Nguy cơ từ các thiết bị nội bộ bị chiếm quyền (Insider Threat / Compromised Host):**
  Một nhân viên bất mãn hoặc một máy trạm bị cài mã độc nội bộ (Attacker PC) có thể thực hiện các cuộc tấn công đầu độc bảng phân giải địa chỉ (ARP Poisoning/Spoofing), đóng giả làm Default Gateway để bắt trộm toàn bộ gói tin nhạy cảm của ban giám đốc (Man-in-the-Middle attack) hoặc phát tán tấn công từ chối dịch vụ (DoS) làm sập hệ thống máy chủ nội bộ.

* **Rủi ro nghe lén trên mặt phẳng quản trị thiết bị (Management Plane Insecurity):**
  Các thiết bị mạng thế hệ cũ thường kích hoạt giao thức quản trị Telnet hoặc HTTP thông thường. Theo khuyến cáo của chuẩn RFC 4251 [5], giao thức Telnet truyền toàn bộ thông tin đăng nhập bao gồm Username và Password ở dạng văn bản thô (Clear-text). Bất kỳ ai dùng công cụ bắt gói tin như Wireshark trong cùng mạng LAN phẳng đều có thể trích xuất được mật khẩu quản trị của Core Switch và Router.

Từ những dẫn chứng và phân tích thực tiễn trên, việc **thiết kế một hệ thống mạng doanh nghiệp an toàn** ứng dụng giải pháp phân vùng mạng ảo (VLAN), định tuyến kiểm soát tại tầng Lõi (Inter-VLAN SVI) kết hợp các danh sách kiểm soát truy cập (Extended ACL) và mã hóa quản trị SSHv2 là yêu cầu bắt buộc đối với một doanh nghiệp hiện đại.

---

## 1.2. MỤC TIÊU VÀ PHẠM VI DỰ ÁN

### 1.2.1. Mục tiêu của dự án
1. **Ứng dụng kiến trúc mạng phân cấp 3 tầng (Hierarchical 3-Tier Network Design):** Tuân thủ tài liệu hướng dẫn thiết kế mạng doanh nghiệp chuẩn của Cisco (Cisco Validated Design - Enterprise Campus 3.0 Architecture) [6] nhằm tách biệt ba tầng chức năng: Tầng Biên (Edge Layer), Tầng Lõi (Core Layer) và Tầng Truy cập (Access Layer), mang lại khả năng mở rộng linh hoạt, cô lập sự cố và dễ dàng quản lý.
2. **Phân vùng mạng logic bằng công nghệ VLAN (IEEE 802.1Q):** Phân chia toàn bộ doanh nghiệp thành 6 phân vùng VLAN logic riêng biệt nhằm thu nhỏ miền quảng bá và phân định ranh giới an ninh độc lập [7].
3. **Triển khai định tuyến Inter-VLAN hiệu năng cao qua SVI:** Tận dụng năng lực chuyển mạch phần cứng ASIC của Switch Layer 3 (Cisco Catalyst 3560) để định tuyến gói tin giữa các phòng ban với tốc độ dây cáp (wire-speed), loại bỏ hoàn toàn hiện tượng nghẽn cổ chai của mô hình Router-on-a-Stick truyền thống [2].
4. **Kiểm soát truy cập toàn diện bằng Extended ACL:** Áp dụng mô hình đặc quyền tối thiểu (Principle of Least Privilege) theo khuyến cáo an ninh mạng của NIST SP 800-41 Rev. 1 [3], thiết lập các bộ lọc Extended ACL theo chiều Inbound tại từng cổng SVI để chặn đứng hành vi di chuyển ngang và cô lập 100% thiết bị tấn công (Attacker).
5. **Bảo mật mặt phẳng quản trị thiết bị (Management Plane Hardening):** Triển khai giao thức SSHv2 (RFC 4253) [8] với cặp khóa mã hóa RSA 1024-bit, kết hợp Standard ACL trên các đường ảo VTY để giới hạn quyền đăng nhập quản trị chỉ dành riêng cho các địa chỉ IP thuộc VLAN IT và Management.
6. **Mở rộng kết nối Internet biên và dịch địa chỉ mạng (NAT/PAT):** Bổ sung Router biên doanh nghiệp (`EdgeRouter-Nhom8`) thực hiện cơ chế PAT (Port Address Translation / NAT Overload - RFC 3022) [9] cho phép các phòng ban hợp lệ truy cập Internet ra ngoài nhà mạng ISP (`8.8.8.8`), đồng thời chặn không cấp quyền NAT cho phân vùng Attacker.
7. **Kiểm thử và đánh giá bảo mật đa chiều:** Thực hiện kiểm thử toàn diện 10 kịch bản bằng cả chế độ thời gian thực (Realtime Mode) và chế độ bắt gói tin mô phỏng (Simulation Mode) trên Cisco Packet Tracer nhằm minh chứng tính hiệu quả của các chính sách an toàn thông tin đã đề ra.

### 1.2.2. Phạm vi triển khai của đề tài
* **Đối tượng mô phỏng:** Hệ thống mạng mô phỏng quy mô một trụ sở doanh nghiệp gồm 18 thiết bị đầu cuối và máy chủ (14 PC/Laptop đại diện cho các phòng ban, 3 Server Web/DNS/FTP và 1 Attacker PC), 1 Core Switch Layer 3 (Catalyst 3560-24PS), 2 Access Switch Layer 2 (Catalyst 2960-24TT), 1 Router biên doanh nghiệp (Cisco 2911) và 1 Router nhà mạng ISP (Cisco 2911).
* **Công cụ mô phỏng:** Phần mềm Cisco Packet Tracer (phiên bản 8.2 trở lên, nhóm triển khai trên bản 9.0) [10].
* **Công cụ xây dựng sơ đồ:** Nền tảng thiết kế sơ đồ kỹ thuật `draw.io` (Diagrams.net) sử dụng bộ thư viện biểu tượng chuẩn của Cisco Systems.

---

## 1.3. PHÂN TÍCH YÊU CẦU KỸ THUẬT VÀ MA TRẬN PHÂN QUYỀN TRUY CẬP (ACCESS CONTROL MATRIX)

### 1.3.1. Phân tích yêu cầu chức năng (Functional Requirements)
* **FR1 (Truyền thông nội bộ phòng ban):** Các máy trạm trong cùng một VLAN phải liên lạc với nhau thông suốt với độ trễ tối thiểu (RTT < 1ms) thông qua chuyển mạch Layer 2 cục bộ.
* **FR2 (Truy cập máy chủ ứng dụng):** Toàn bộ nhân viên hợp lệ thuộc các phòng ban HR, Finance, IT và Management đều phải truy cập được các dịch vụ máy chủ nội bộ (Cổng thông tin Web HTTP cổng 80, Dịch vụ phân giải tên miền DNS cổng 53, Dịch vụ truyền nhận tập tin FTP cổng 20/21) tại Server Room.
* **FR3 (Truy cập tài nguyên Internet):** Các máy trạm phòng ban hợp lệ phải truy cập được ra ngoài mạng Internet mô phỏng (địa chỉ máy chủ DNS công cộng `8.8.8.8`) thông qua cơ chế dịch địa chỉ mạng NAT/PAT.
* **FR4 (Quản trị thiết bị an toàn):** Kỹ sư IT và Ban Giám đốc phải mở được phiên làm việc dòng lệnh an toàn SSHv2 vào địa chỉ IP của Core Switch để quản trị hệ thống từ xa.

### 1.3.2. Phân tích yêu cầu bảo mật (Security Requirements)
* **SR1 (Cách ly phòng Kế toán và Nhân sự):** Phòng Kế toán (Finance) chứa dữ liệu tài chính tối mật, do đó các máy trạm phòng Nhân sự (HR) tuyệt đối không được phép gửi bất kỳ gói tin nào sang dải mạng Finance và ngược lại.
* **SR2 (Chặn phòng Kế toán truy cập mạng IT):** Phòng Kế toán chỉ phục vụ tác vụ văn phòng tài chính, tuyệt đối không được phép truy cập vào dải mạng quản trị IT nhằm hạn chế tối đa nguy cơ tài khoản kế toán bị xâm nhập làm bàn đạp thăm dò mạng.
* **SR3 (Cô lập hoàn toàn thiết bị tấn công - Attacker Isolation):** Thiết bị thuộc phân vùng VLAN 99 (máy trạm bị nhiễm mã độc hoặc thiết bị lạ cắm lậu) bị từ chối 100% việc gửi và nhận dữ liệu tới tất cả các phòng ban nội bộ, cụm máy chủ Server Room và không được cấp phép biên dịch NAT để đi ra ngoài Internet.
* **SR4 (Bảo vệ đường quản trị VTY):** Cấm toàn bộ các địa chỉ IP không thuộc dải mạng IT (VLAN 30) và Management (VLAN 40) gửi yêu cầu kết nối SSH tới các thiết bị Switch và Router. Mọi nỗ lực truy cập Telnet đều phải bị vô hiệu hóa hoàn toàn trên toàn bộ hệ thống.

### 1.3.3. Quy định kiểm soát quyền truy cập dữ liệu

Dựa trên phân tích yêu cầu nghiệp vụ và an toàn thông tin, chính sách phân quyền truy cập giữa các phân vùng mạng được quy định cụ thể như sau:

* **Phân vùng Nhân sự (HR — VLAN 10):**
  * Truyền thông nội bộ trong cùng VLAN 10 và truy cập Internet thông qua cơ chế NAT.
  * Truy cập các dịch vụ ứng dụng tại Server Room (VLAN 50) gồm Web, DNS và FTP.
  * Trao đổi dữ liệu với phòng CNTT (VLAN 30) và Ban Giám đốc (VLAN 40).
  * Bị chặn hoàn toàn chiều gửi gói tin sang phân vùng Kế toán (VLAN 20) và phân vùng Attacker (VLAN 99); không được phép kết nối SSH quản trị Core Switch.

* **Phân vùng Kế toán (Finance — VLAN 20):**
  * Truyền thông nội bộ trong cùng VLAN 20 và truy cập Internet bình thường.
  * Truy cập tài nguyên máy chủ tại Server Room (VLAN 50) và giao tiếp với Ban Giám đốc (VLAN 40).
  * Bị chặn kết nối sang phân vùng Nhân sự (VLAN 10) để bảo vệ dữ liệu tài chính; bị chặn kết nối sang phân vùng IT (VLAN 30); không được phép kết nối SSH quản trị.

* **Phân vùng Kỹ thuật & Quản trị (IT — VLAN 30 và Management — VLAN 40):**
  * Có toàn quyền định tuyến tới tất cả các dải mạng phòng ban (VLAN 10, 20, 30, 40), cụm máy chủ (VLAN 50) và mạng Internet.
  * Là hai phân vùng duy nhất được cấp quyền thiết lập phiên làm việc SSHv2 an toàn vào địa chỉ quản trị của Core Switch.

* **Phân vùng Máy chủ Dịch vụ (Server Room — VLAN 50):**
  * Tiếp nhận và xử lý các yêu cầu dịch vụ mạng hợp lệ (HTTP, DNS, FTP) từ các máy trạm nội bộ thuộc VLAN 10, 20, 30 và 40.
  * Chỉ gửi gói tin phản hồi về máy trạm khởi tạo phiên; không tự phát sinh phiên kết nối mới và không có quyền truy cập Internet hay SSH.

* **Phân vùng Thiết bị Tấn công (Attacker — VLAN 99):**
  * Bị cô lập hoàn toàn tại tầng Lõi: không thể gửi hoặc nhận dữ liệu với bất kỳ phân vùng nội bộ nào trong doanh nghiệp.
  * Không được cấu hình định tuyến hoàn hồi và bị loại khỏi danh sách cấp phép NAT ra Internet.

---

## 1.4. LỰA CHỌN CÔNG NGHỆ VÀ TIÊU CHUẨN KỸ THUẬT ÁP DỤNG

Để hiện thực hóa các yêu cầu trên, đề tài đã lựa chọn và áp dụng các tiêu chuẩn kỹ thuật quốc tế và thiết bị mạng chuyên dụng sau:

1. **Phần mềm mô phỏng mạng Cisco Packet Tracer (Version 9.0) [10]:**
   * Là nền tảng phần mềm mô phỏng hệ thống mạng do Học viện Mạng Cisco (Cisco Networking Academy) phát triển.
   * Giả lập chân thực hoạt động của hệ điều hành Cisco IOS (phiên bản 15.x), hỗ trợ đầy đủ tập lệnh cấu hình thiết bị L2/L3, định tuyến tĩnh, ACL và NAT/PAT.
   * Cung cấp chế độ mô phỏng trực quan **Simulation Mode** cho phép bóc tách cấu trúc từng gói tin PDU tại 7 tầng của mô hình OSI, giúp kiểm chứng trực quan lý do gói tin bị hủy (Drop) tại các dòng lệnh ACL Deny.

> 📷 **GỢI Ý HÌNH ẢNH ĐẠI DIỆN: Hình 1.3 - Giao diện không gian làm việc của phần mềm Cisco Packet Tracer**  
> * **Mục đích:** Hình ảnh minh họa giao diện phần mềm Cisco Packet Tracer với sơ đồ mạng thực tế của Nhóm 8 trên màn hình làm việc Logical.  
> * **Cách lấy ảnh chuẩn nhất:** Mở file `NETWORK_NHOM8_v1_Core.pkt` trên Packet Tracer của bạn, dùng phím tắt `Windows + Shift + S` chụp toàn màn hình hoặc chụp cửa sổ làm việc của phần mềm.

2. **Tiêu chuẩn mạng ảo hóa VLAN IEEE 802.1Q [7]:**
   * Tiêu chuẩn quốc tế do tổ chức IEEE ban hành quy định về việc đóng gói thêm một trường nhãn nhận diện mạng ảo (VLAN Tag) có kích thước 4-byte vào tiêu đề khung tin Ethernet chuẩn (Ethernet Frame).
   * Trong nhãn 4-byte này, trường quan trọng nhất là **VLAN ID** (kích thước 12-bit), cho phép hệ thống phân biệt tối đa 4.096 mạng ảo khác nhau khi lưu thông qua cùng một đường truyền thân (Trunk Link) giữa Switch Access và Core Switch.

> 📷 **GỢI Ý HÌNH ẢNH ĐẠI DIỆN: Hình 1.4 - Cấu trúc khung tin Ethernet gắn nhãn IEEE 802.1Q (VLAN Tag 4-byte)**  
> * **Mục đích:** Hình ảnh đại diện cho chuẩn 802.1Q, thể hiện khung Ethernet tiêu chuẩn và đoạn chèn thêm 4 byte Tag (gồm TPID và TCI chứa VLAN ID 12-bit).  
> * **Gợi ý tìm kiếm trên Google Image:** `"IEEE 802.1Q frame format diagram"` hoặc `"VLAN tagging 802.1Q header structure"`.

3. **Switch Layer 3 Cisco Catalyst 3560-24PS (Tầng Lõi - Core Layer) [2]:**
   * Thiết bị chuyển mạch đa tầng hiệu năng cao đóng vai trò hạt nhân của hệ thống mạng.
   * Thay vì sử dụng mô hình Router-on-a-Stick truyền thống vốn định tuyến bằng CPU phần mềm của Router ngoài, Catalyst 3560 sử dụng các giao diện ảo **SVI (Switch Virtual Interface)** để thực hiện định tuyến Inter-VLAN trực tiếp trong phần cứng bằng chip chuyên dụng **ASIC (Application-Specific Integrated Circuit)**. Nhờ đó, tốc độ định tuyến đạt mức ngang tốc độ truyền dẫn vật lý của cáp (wire-speed), triệt tiêu hoàn toàn độ trễ và hiện tượng nghẽn cổ chai.

4. **Switch Layer 2 Cisco Catalyst 2960-24TT (Tầng Truy cập - Access Layer):**
   * Thiết bị chuyển mạch mật độ cổng cao kết nối trực tiếp đến các thiết bị người dùng.
   * Cấu hình gán cổng truy cập tĩnh (`switchport mode access`) cho từng phòng ban, hỗ trợ đường truyền thân 802.1Q Trunking và kích hoạt tính năng `spanning-tree portfast` trên các cổng kết nối PC nhằm bỏ qua các trạng thái trễ 30 giây của giao thức STP (Listening/Learning), giúp người dùng nhận diện kết nối tức thì.

5. **Router Cisco 2911 (Tầng Biên - Edge Router & Nhà mạng ISP) [2], [9]:**
   * Dòng thiết bị định tuyến tích hợp đa dịch vụ (ISR) của Cisco, trang bị 3 cổng GigabitEthernet.
   * Đóng vai trò ranh giới bảo mật phân tách giữa vùng mạng riêng nội bộ (Private IP RFC 1918) [11] và vùng mạng công cộng bên ngoài (Public IP RFC 5737) [12].
   * Đảm nhiệm việc thực thi dịch địa chỉ mạng PAT Overload (RFC 3022) [9] và định tuyến mặc định ra Internet.

6. **Extended Access Control List (Danh sách kiểm soát truy cập mở rộng) [3]:**
   * Bộ lọc gói tin tại Tầng 3 (IP) và Tầng 4 (Transport: TCP, UDP, ICMP, Port Number).
   * Áp dụng nguyên tắc đặt bộ lọc Extended ACL **càng gần nguồn phát càng tốt** (chiều Inbound tại giao diện SVI của Core Switch) để loại bỏ ngay lập tức các gói tin vi phạm chính sách trước khi chúng tiêu tốn tài nguyên chuyển tiếp của hệ thống mạng.

7. **Giao thức quản trị từ xa an toàn SSHv2 (RFC 4253) [8]:**
   * Chuẩn giao thức bảo mật thay thế hoàn toàn Telnet cổ điển.
   * Mã hóa toàn bộ phiên truyền thông quản trị bằng thuật toán khóa bất đối xứng RSA 1024-bit và mã hóa dòng đối xứng AES, ngăn chặn 100% nguy cơ nghe lén (sniffing) và tấn công giả mạo phiên (session hijacking).

---

# CHƯƠNG 2: THIẾT KẾ HỆ THỐNG MẠNG VÀ TRIỂN KHAI HẠ TẦNG CORE

## 2.1. THIẾT KẾ MÔ HÌNH MẠNG PHÂN CẤP (CORE – ACCESS – EDGE)

### 2.1.1. Kiến trúc phân cấp 3 tầng chuẩn Cisco
Mô hình mạng doanh nghiệp của Nhóm 8 được thiết kế theo đúng nguyên lý phân tầng kinh điển trong kiến trúc mạng doanh nghiệp của Cisco (Cisco Enterprise Campus 3.0 Architecture) [6]:

> 📷 **HÌNH ẢNH CÓ SẴN TRONG DỰ ÁN: Hình 2.1 - Sơ đồ kiến trúc mạng doanh nghiệp phân cấp 3 tầng của Nhóm 8**  
> * **Mục đích:** Thể hiện trực quan tổng thể kiến trúc 3 tầng (Tầng Biên Edge/ISP $\rightarrow$ Tầng Lõi Core Layer $\rightarrow$ Tầng Truy cập Access Layer) với các cổng giao tiếp và các dải mạng phòng ban.  
> * **Cách xuất ảnh nét chuẩn:** Bạn đã vẽ sẵn file [`docs/diagrams/SoDo_1_Topology_TongThe.drawio`](../diagrams/SoDo_1_Topology_TongThe.drawio). Mở file trên [app.diagrams.net](https://app.diagrams.net/), bấm **File > Export as > PNG** (chọn độ phân giải 300 DPI hoặc Zoom 200%, nền trắng) là có ngay file ảnh chất lượng cao để chèn vào báo cáo.

```
               +-------------------------------------------------------+
               |                  MẠNG NGOÀI (ISP / INTERNET)           |
               |             Router: ISP-Internet (Cisco 2911)         |
               |                Loopback0: 8.8.8.8/24                  |
               +-------------------------------------------------------+
                                          |
                                          | WAN Link: 203.0.113.0/30 (Cáp chéo)
                                          | Gi0/1: 203.0.113.2 <---> Gi0/0: 203.0.113.1
                                          v
               +-------------------------------------------------------+
               |                  TẦNG BIÊN (EDGE LAYER)               |
               |           Router: EdgeRouter-Nhom8 (Cisco 2911)       |
               |          Chức năng: Biên dịch NAT/PAT & Định tuyến    |
               +-------------------------------------------------------+
                                          |
                                          | Uplink L3: 10.0.0.0/30 (Cáp thẳng)
                                          | Gi0/0: 10.0.0.1 <---> Fa0/24: 10.0.0.2 (no switchport)
                                          v
               +-------------------------------------------------------+
               |                  TẦNG LÕI (CORE LAYER)                |
               |        Switch Layer 3: CoreSW-Nhom8 (Catalyst 3560)   |
               |       Chức năng: Inter-VLAN SVI Routing & Bộ lọc ACL  |
               +-------------------------------------------------------+
                         /                                   \
      Trunk 802.1Q      /                                     \      Trunk 802.1Q
      Gi0/1 <-> Gi0/1  /                                       \     Gi0/2 <-> Gi0/1
                      v                                         v
   +------------------------------------+     +------------------------------------+
   |   TẦNG TRUY CẬP 1 (ACCESS LAYER)   |     |   TẦNG TRUY CẬP 2 (ACCESS LAYER)   |
   |   Switch: AccessSW1-Nhom8 (2960)   |     |   Switch: AccessSW2-Nhom8 (2960)   |
   +------------------------------------+     +------------------------------------+
        |                          |               |            |           |         |
        v                          v               v            v           v         v
     VLAN 10                    VLAN 20         VLAN 30      VLAN 40     VLAN 50   VLAN 99
      (HR)                     (Finance)          (IT)        (Mgmt)    (Servers) (Attacker)
```

### 2.1.2. Phân tích chức năng từng thiết bị trong mô hình
1. **`ISP-Internet` (Cisco 2911):**
   * Đóng vai trò thiết bị biên của Nhà cung cấp dịch vụ Internet (ISP).
   * Cổng `GigabitEthernet0/0` mang địa chỉ IP Public `203.0.113.1/30` kết nối trực tiếp với Router công ty.
   * Cổng logic `Loopback0` mang IP `8.8.8.8/24` đóng vai trò máy chủ dịch vụ đích để mọi máy tính trong mạng thử nghiệm tính năng Ping duyệt web ra ngoài Internet.
2. **`EdgeRouter-Nhom8` (Cisco 2911):**
   * Là "người gác cổng" của toàn bộ doanh nghiệp.
   * Giao diện `GigabitEthernet0/0` (`10.0.0.1/30`) là cổng `ip nat inside`, kết nối xuống tầng Core.
   * Giao diện `GigabitEthernet0/1` (`203.0.113.2/30`) là cổng `ip nat outside`, kết nối lên ISP.
   * Nắm giữ tuyến đường mặc định (Default Route `0.0.0.0/0`) đẩy mọi lưu lượng ra ISP, đồng thời duy trì 5 tuyến đường tĩnh (Static Return Routes) trỏ ngược về các dải mạng VLAN nội bộ thông qua Core Switch.
3. **`CoreSW-Nhom8` (Cisco Catalyst 3560-24PS):**
   * Là trung tâm điều phối lưu lượng của mạng nội bộ LAN.
   * Chứa 6 giao diện SVI (`interface Vlan10`, `Vlan20`, `Vlan30`, `Vlan40`, `Vlan50`, `Vlan99`) tương ứng với 6 Default Gateway `.1` của các phòng ban.
   * Cổng `FastEthernet0/24` được cấu hình `no switchport` gán IP `10.0.0.2/30` làm đường trục L3 kết nối Point-to-Point lên Router biên.
   * Nắm giữ các bộ lọc `HR-ACL`, `FIN-ACL`, `BLOCK-ATTACKER` và danh sách cấp phép SSH `SSH-MGMT`.
4. **`AccessSW1-Nhom8` (Cisco Catalyst 2960-24TT):**
   * Quản lý phân vùng các phòng ban hành chính: gán cổng `Fa0/1 - Fa0/4` vào VLAN 10 (HR) và `Fa0/5 - Fa0/8` vào VLAN 20 (Finance).
   * Cổng `Gi0/1` cấu hình Trunking chỉ cho phép VLAN 10 và VLAN 20 đi qua (`switchport trunk allowed vlan 10,20`).
5. **`AccessSW2-Nhom8` (Cisco Catalyst 2960-24TT):**
   * Quản lý phân vùng kỹ thuật, máy chủ và kiểm thử: gán cổng `Fa0/1 - Fa0/4` vào VLAN 30 (IT), `Fa0/5 - Fa0/6` vào VLAN 40 (Management), `Fa0/7 - Fa0/9` vào VLAN 50 (Server Farm) và `Fa0/10` vào VLAN 99 (Attacker PC).
   * Cổng `Gi0/1` cấu hình Trunking cho phép các VLAN 30, 40, 50 và 99 đi qua.

---

## 2.2. QUY HOẠCH VLAN, ĐỊA CHỈ IP VÀ SUB-NETTING

### 2.2.1. Nguyên tắc quy hoạch địa chỉ IP
* Sử dụng dải địa chỉ riêng tư (Private IP Address) theo tiêu chuẩn **RFC 1918**:
  * Dải Class C `192.168.0.0/16` được phân chia thành các mạng con `/24` đồng đều cho từng phòng ban.
  * Dải Class A `10.0.0.0/8` được trích xuất mạng con `/30` cho đường trục nội bộ Core ↔ Edge.
* Sử dụng dải địa chỉ công cộng theo tiêu chuẩn **RFC 5737** (dải dành cho tài liệu và thử nghiệm mạng TEST-NET-3): dải `203.0.113.0/30` phục vụ cho liên kết WAN ra ISP.
* Mỗi phòng ban được cấp một subnet `/24` (Subnet Mask: `255.255.255.0`). Với mỗi subnet `/24`, tổng số địa chỉ IP là 256, trừ đi 1 địa chỉ Network (`.0`), 1 địa chỉ Broadcast (`.255`) và 1 địa chỉ Default Gateway gán cho SVI của Core Switch (`.1`), doanh nghiệp còn **253 địa chỉ IP khả dụng** (`.2` đến `.254`). Con số này hoàn toàn đáp ứng nhu cầu mở rộng quy mô phòng ban lên tới 100–200 nhân viên trong tương lai mà không lo cạn kiệt IP.

### 2.2.2. Bảng quy hoạch chi tiết VLAN và Subnetting

| Tên phân vùng / VLAN | Mục đích sử dụng | Địa chỉ mạng (Network) | Subnet Mask | Wildcard Mask | Default Gateway | Dải IP khả dụng cho Host | Số lượng Host tối đa |
|---|---|---|---|---|---|---|:---:|
| **VLAN 10** | Nhân sự (HR) | `192.168.10.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.10.1` | `192.168.10.2` – `192.168.10.254` | 253 hosts |
| **VLAN 20** | Kế toán (Finance) | `192.168.20.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.20.1` | `192.168.20.2` – `192.168.20.254` | 253 hosts |
| **VLAN 30** | Kỹ thuật (IT Support) | `192.168.30.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.30.1` | `192.168.30.2` – `192.168.30.254` | 253 hosts |
| **VLAN 40** | Ban Giám đốc (Management) | `192.168.40.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.40.1` | `192.168.40.2` – `192.168.40.254` | 253 hosts |
| **VLAN 50** | Trung tâm máy chủ (Servers) | `192.168.50.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.50.1` | `192.168.50.2` – `192.168.50.254` | 253 hosts |
| **VLAN 99** | Thiết bị tấn công (Attacker) | `192.168.99.0/24` | `255.255.255.0` | `0.0.0.255` | `192.168.99.1` | `192.168.99.2` – `192.168.99.254` | 253 hosts |
| **Uplink L3** | Trục CoreSW ↔ EdgeRouter | `10.0.0.0/30` | `255.255.255.252` | `0.0.0.3` | — | `10.0.0.1` (Edge) & `10.0.0.2` (Core) | 2 hosts |
| **WAN Link** | Trục EdgeRouter ↔ ISP | `203.0.113.0/30` | `255.255.255.252` | `0.0.0.3` | — | `203.0.113.1` (ISP) & `.2` (Edge) | 2 hosts |
| **Internet** | Giả lập Google DNS Server | `8.8.8.0/24` | `255.255.255.0` | `0.0.0.255` | — | `8.8.8.8` (Loopback0 trên ISP) | 1 host |

### 2.2.3. Bảng phân định cổng vật lý (Port Mapping & Physical Cabling)

> **Điểm mấu chốt kỹ thuật:** Switch Cisco Catalyst 3560-24PS trong Packet Tracer chỉ tích hợp sẵn **2 cổng GigabitEthernet (`Gi0/1` và `Gi0/2`)**. Nhóm đã sử dụng hết 2 cổng này để làm đường Trunk 802.1Q xuống `AccessSW1-Nhom8` và `AccessSW2-Nhom8`. Do đó, đường kết nối định tuyến Layer 3 lên `EdgeRouter-Nhom8` được bố trí tại cổng **`FastEthernet0/24`** thông qua câu lệnh chuyển đổi chế độ `no switchport`.

| Thiết bị đầu A | Cổng A | Địa chỉ IP / Mode | Loại cáp Ethernet | Thiết bị đầu B | Cổng B | Địa chỉ IP / Mode | Chức năng đường truyền |
|---|---|---|---|---|---|---|---|
| `CoreSW-Nhom8` | `Gi0/1` | Trunk 802.1Q (VLAN 10, 20) | Cáp thẳng (Straight) | `AccessSW1-Nhom8` | `Gi0/1` | Trunk 802.1Q | Đường thân kết nối Access 1 |
| `CoreSW-Nhom8` | `Gi0/2` | Trunk 802.1Q (VLAN 30,40,50,99) | Cáp thẳng (Straight) | `AccessSW2-Nhom8` | `Gi0/1` | Trunk 802.1Q | Đường thân kết nối Access 2 |
| `CoreSW-Nhom8` | `Fa0/24` | `10.0.0.2/30` (`no switchport`) | Cáp thẳng (Straight) | `EdgeRouter-Nhom8` | `Gi0/0` | `10.0.0.1/30` (`ip nat inside`) | Đường trục Layer 3 Core ↔ Edge |
| `EdgeRouter-Nhom8`| `Gi0/1` | `203.0.113.2/30` (`nat outside`) | **Cáp chéo (Cross-Over)**| `ISP-Internet` | `Gi0/0` | `203.0.113.1/30` | Đường truyền WAN ra nhà mạng |
| `AccessSW1-Nhom8`| `Fa0/1-4` | Access VLAN 10 | Cáp thẳng (Straight) | `HR-PC1..PC3, Laptop` | `Fa0` | `192.168.10.x` | Kết nối máy trạm phòng Nhân sự |
| `AccessSW1-Nhom8`| `Fa0/5-8` | Access VLAN 20 | Cáp thẳng (Straight) | `FIN-PC1..PC3, Laptop`| `Fa0` | `192.168.20.x` | Kết nối máy trạm phòng Kế toán |
| `AccessSW2-Nhom8`| `Fa0/1-4` | Access VLAN 30 | Cáp thẳng (Straight) | `IT-PC1..PC3, Laptop` | `Fa0` | `192.168.30.x` | Kết nối máy trạm phòng IT |
| `AccessSW2-Nhom8`| `Fa0/5-6` | Access VLAN 40 | Cáp thẳng (Straight) | `MGMT-PC1..PC2` | `Fa0` | `192.168.40.x` | Kết nối máy trạm Ban Giám đốc |
| `AccessSW2-Nhom8`| `Fa0/7-9` | Access VLAN 50 | Cáp thẳng (Straight) | `Web, DNS, FTP Server`| `Fa0` | `192.168.50.x` | Kết nối cụm máy chủ nội bộ |
| `AccessSW2-Nhom8`| `Fa0/10` | Access VLAN 99 | Cáp thẳng (Straight) | `ATTACKER-PC` | `Fa0` | `192.168.99.x` | Kết nối thiết bị giả lập tấn công |

---

## 2.3. THIẾT KẾ ĐỊNH TUYẾN INTER-VLAN (SVI) VÀ KẾT NỐI INTERNET (NAT/PAT)

### 2.3.1. Phân tích giải pháp định tuyến Inter-VLAN: So sánh SVI và Router-on-a-Stick
Để chuyển tiếp gói tin giữa các VLAN khác nhau, có 2 giải pháp công nghệ chính:

1. **Phương pháp truyền thống — Router-on-a-Stick:**
   * Sử dụng một Router vật lý nối với Switch qua một đường cáp Trunk duy nhất.
   * Cổng Router được chia thành nhiều cổng con logic (Sub-interfaces: `Gi0/0.10`, `Gi0/0.20`...).
   * **Nhược điểm chí mạng:** Mọi gói tin giao tiếp giữa các VLAN nội bộ đều phải đi lên Router xử lý bằng CPU phần mềm rồi quay ngược lại đường cáp cũ. Điều này tạo ra hiện tượng **"nghẽn cổ chai" (bottleneck)** tại sợi cáp Uplink duy nhất, làm tăng độ trễ và suy giảm hiệu năng khi có hàng trăm máy trạm đồng thời truyền dữ liệu.
2. **Phương pháp hiện đại — Switch Virtual Interface (SVI) trên Switch Layer 3 (Lựa chọn của Nhóm 8):**
   * Sử dụng trực tiếp Switch đa tầng (Multi-layer Switch Catalyst 3560).
   * Tạo các giao diện ảo Layer 3 đại diện cho từng VLAN (`interface Vlan10`... `Vlan99`).
   * **Ưu điểm vượt trội:** Định tuyến được thực hiện trực tiếp bên trong Switch thông qua phần cứng chuyển mạch chuyên dụng **ASIC**. Tốc độ chuyển mạch đạt mức ngang tốc độ truyền dẫn vật lý của dây cáp (wire-speed), không phụ thuộc vào tải của CPU Router, loại bỏ hoàn toàn nguy cơ nghẽn cổ chai và cho phép tích hợp trực tiếp các bộ lọc ACL ngay tại Switch lõi.

### 2.3.2. Thiết kế định tuyến 2 chiều và Default Route
Để toàn bộ hệ thống trao đổi thông suốt với bên ngoài Internet mà không gặp tình trạng "gói tin đi được nhưng không về được", nhóm thiết lập cơ chế định tuyến tĩnh phối hợp 2 chiều:

> 📷 **HÌNH ẢNH CÓ SẴN TRONG DỰ ÁN: Hình 2.2 - Sơ đồ luồng định tuyến và các phân vùng kiểm soát an ninh của Nhóm 8**  
> * **Mục đích:** Thể hiện trực quan luồng gói tin đi từ các phòng ban qua Core Switch, được dịch địa chỉ PAT tại EdgeRouter sang IP Public để đi ra máy chủ `8.8.8.8` của ISP, đồng thời minh họa vị trí các ranh giới ACL chặn đứng gói tin trái phép của Attacker và giữa HR ↔ Finance.  
> * **Cách xuất ảnh nét chuẩn:** Bạn đã vẽ sẵn file [`docs/diagrams/SoDo_2_LuongDuLieu.drawio`](../diagrams/SoDo_2_LuongDuLieu.drawio). Mở file trên [app.diagrams.net](https://app.diagrams.net/), bấm **File > Export as > PNG** (chọn độ phân giải 300 DPI, nền trắng) để chèn vào báo cáo.

* **Chiều đi (Forward Path - LAN ra Internet):**
  * Máy trạm đẩy gói tin đến Default Gateway là địa chỉ SVI của Core Switch (ví dụ `192.168.10.1`).
  * `CoreSW-Nhom8` kiểm tra bảng định tuyến. Khi đích đến là IP ngoài mạng nội bộ (như `8.8.8.8`), nó khớp với Default Route `ip route 0.0.0.0 0.0.0.0 10.0.0.1` và đẩy gói tin qua cổng `Fa0/24` lên `EdgeRouter-Nhom8`.
  * `EdgeRouter-Nhom8` nhận gói tin tại `Gi0/0`, tiếp tục đối chiếu bảng định tuyến và khớp với Default Route của mình `ip route 0.0.0.0 0.0.0.0 203.0.113.1` để chuyển tiếp gói tin sang `ISP-Internet`.
* **Chiều về (Return Path - Internet về LAN):**
  * Khi `ISP-Internet` phản hồi gói tin về IP đích `203.0.113.2`, gói tin chạm vào giao diện `Gi0/1` của `EdgeRouter-Nhom8`.
  * Tại đây, bảng NAT của EdgeRouter sẽ giải phóng địa chỉ (De-NAT/Un-NAT) biến IP đích `203.0.113.2` trở lại thành IP riêng ban đầu của máy trạm (ví dụ `192.168.10.2`).
  * **Vấn đề cốt tử:** `EdgeRouter-Nhom8` không kết nối trực tiếp với mạng `192.168.10.0/24`. Nếu không có bảng chỉ đường, Router biên sẽ lập tức drop gói tin.
  * **Giải pháp:** Nhóm đã cấu hình **5 tuyến đường tĩnh hoàn trả (Static Return Routes)** trên `EdgeRouter-Nhom8` trỏ toàn bộ dải mạng của 5 VLAN hợp lệ (`192.168.10.0/24` đến `50.0/24`) về Next-hop `10.0.0.2` (`CoreSW-Nhom8`). Nhờ đó, Core Switch tiếp tục đưa gói tin về đúng cổng VLAN của máy trạm.
  * *Đặc biệt:* Nhóm cố tình **không cấu hình Static Route cho VLAN 99 Attacker** trên EdgeRouter, tạo thêm một lớp rào chắn an ninh vững chắc cô lập hoàn toàn kẻ tấn công.

### 2.3.3. Nguyên lý hoạt động của NAT/PAT (Port Address Translation / NAT Overload)
Địa chỉ mạng nội bộ `192.168.x.x` và `10.x.x.x` là các địa chỉ Private theo RFC 1918, không được phép định tuyến trên môi trường Internet toàn cầu. Để các máy tính nội bộ có thể duyệt web ngoài Internet, `EdgeRouter-Nhom8` áp dụng công nghệ **NAT Overload (PAT)**:
1. Giao diện `Gi0/0` được gán nhãn `ip nat inside` (vùng mạng nội bộ doanh nghiệp).
2. Giao diện `Gi0/1` được gán nhãn `ip nat outside` (vùng mạng ngoại vi / ISP).
3. Sử dụng Standard Access-list số hiệu `1` để lọc danh sách các nguồn được phép NAT:
   * Cho phép dải `10.0.0.0/30` (để chính bản thân Core Switch có thể ping ra ngoài đồng bộ giờ/kiểm thử).
   * Cho phép 5 VLAN hợp lệ: `192.168.10.0/24`, `20.0/24`, `30.0/24`, `40.0/24`, `50.0/24`.
   * Tuyệt đối không cho phép dải `192.168.99.0/24` (Attacker) xuất hiện trong Access-list 1.
4. Kích hoạt lệnh chuyển đổi:
   ```cisco
   ip nat inside source list 1 interface GigabitEthernet0/1 overload
   ```
   Khi một gói tin từ `192.168.20.2:49152` gửi đến `8.8.8.8:80`, `EdgeRouter-Nhom8` sẽ thay thế Source IP thành `203.0.113.2` và gán một Source Port ngẫu nhiên (ví dụ `203.0.113.2:1025`) rồi lưu vào bảng `NAT Translation Table`. Khi có gói tin phản hồi về `203.0.113.2:1025`, Router biên sẽ tra cứu bảng và chuyển đổi ngược về `192.168.20.2:49152`.

---

## 2.4. CHI TIẾT CẤU HÌNH THIẾT BỊ CORE VÀ ROUTER BIÊN (KÈM CHÚ THÍCH CLI)

Dưới đây là toàn bộ kịch bản lệnh cấu hình thực tế đã được nạp thành công vào các thiết bị mạng trong bản mô phỏng [`NETWORK_NHOM8_v1_Core.pkt`](../../NETWORK_NHOM8_v1_Core.pkt), kèm theo bảng giải thích chi tiết ý nghĩa kỹ thuật của từng câu lệnh:

### 2.4.1. Cấu hình Switch Layer 3 Core (`CoreSW-Nhom8`)

#### Đoạn lệnh CLI chính:
```cisco
hostname CoreSW-Nhom8
ip routing

! 1. Khai báo danh mục VLAN
vlan 10
 name HR
vlan 20
 name Finance
vlan 30
 name IT
vlan 40
 name Management
vlan 50
 name Servers
vlan 99
 name Attacker

! 2. Khởi tạo các giao diện ảo SVI đóng vai trò Default Gateway
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
!
interface Vlan20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
!
interface Vlan30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
!
interface Vlan40
 ip address 192.168.40.1 255.255.255.0
 no shutdown
!
interface Vlan50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
!
interface Vlan99
 ip address 192.168.99.1 255.255.255.0
 no shutdown

! 3. Cấu hình cổng Trunk xuống các Access Switch
interface GigabitEthernet0/1
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown
!
interface GigabitEthernet0/2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 no shutdown

! 4. Cấu hình cổng Uplink Layer 3 kết nối EdgeRouter-Nhom8
interface FastEthernet0/24
 description Uplink to EdgeRouter-Nhom8
 no switchport
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit

! 5. Cấu hình tuyến đường mặc định ra Internet
ip route 0.0.0.0 0.0.0.0 10.0.0.1
end
write memory
```

#### Bảng giải thích chi tiết câu lệnh `CoreSW-Nhom8`:
| Câu lệnh | Chức năng kỹ thuật chi tiết |
|---|---|
| `hostname CoreSW-Nhom8` | Đặt tên định danh thiết bị hiển thị trên dấu nhắc dòng lệnh CLI. |
| `ip routing` | **Lệnh bắt buộc:** Bật tính năng định tuyến gói tin IP ở Layer 3 trên Switch Catalyst 3560 (mặc định Switch chỉ hoạt động ở Layer 2). |
| `vlan 10` ... `name HR` | Khởi tạo cơ sở dữ liệu VLAN và gán nhãn tên gợi nhớ cho phòng ban. |
| `interface Vlan10` ... `ip address 192.168.10.1` | Khởi tạo cổng ảo SVI và gán địa chỉ IP đóng vai trò Default Gateway cho phân vùng VLAN 10. |
| `switchport trunk encapsulation dot1q` | Chỉ định chuẩn đóng gói đường truyền thân là chuẩn mở quốc tế IEEE 802.1Q (Switch 3560 yêu cầu lệnh này trước khi bật mode trunk). |
| `switchport mode trunk` | Đặt cổng ở chế độ Trunking, cho phép truyền tải nhiều VLAN qua cùng một sợi cáp vật lý. |
| `interface FastEthernet0/24` | Truy cập vào cổng vật lý số 24 của Switch. |
| **`no switchport`** | **Lệnh mấu chốt:** Tắt chế độ chuyển mạch Layer 2, biến cổng vật lý thành **Routed Port (cổng định tuyến L3)** tương đương một cổng của Router. |
| `ip address 10.0.0.2 255.255.255.252` | Gán địa chỉ IP Point-to-Point `/30` cho cổng định tuyến vừa tạo. |
| `ip route 0.0.0.0 0.0.0.0 10.0.0.1` | Cấu hình Default Route: Mọi gói tin có địa chỉ mạng đích không nằm trong bảng định tuyến cục bộ sẽ được đẩy về Next-hop `10.0.0.1` (`EdgeRouter-Nhom8`). |
| `write memory` | Ghi đè toàn bộ cấu hình đang chạy trên RAM (`running-config`) vào bộ nhớ bất biến NVRAM (`startup-config`), đảm bảo không bị mất cấu hình khi khởi động lại. |

---

### 2.4.2. Cấu hình Router biên doanh nghiệp (`EdgeRouter-Nhom8`)

#### Đoạn lệnh CLI chính:
```cisco
enable
configure terminal
hostname EdgeRouter-Nhom8

! 1. Cấu hình cổng Inside kết nối Core Switch
interface GigabitEthernet0/0
 description Link to CoreSW-Nhom8 (Fa0/24)
 ip address 10.0.0.1 255.255.255.252
 ip nat inside
 no shutdown
 exit

! 2. Cấu hình cổng Outside kết nối ISP Internet
interface GigabitEthernet0/1
 description Link to ISP-Internet (Gi0/0)
 ip address 203.0.113.2 255.255.255.252
 ip nat outside
 no shutdown
 exit

! 3. Cấu hình Default Route ra nhà mạng ISP
ip route 0.0.0.0 0.0.0.0 203.0.113.1

! 4. Cấu hình các Static Return Routes trỏ về mạng nội bộ
ip route 192.168.10.0 255.255.255.0 10.0.0.2
ip route 192.168.20.0 255.255.255.0 10.0.0.2
ip route 192.168.30.0 255.255.255.0 10.0.0.2
ip route 192.168.40.0 255.255.255.0 10.0.0.2
ip route 192.168.50.0 255.255.255.0 10.0.0.2

! 5. Cấu hình danh sách kiểm soát NAT Overload (PAT)
access-list 1 permit 10.0.0.0 0.0.0.3
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255
access-list 1 permit 192.168.30.0 0.0.0.255
access-list 1 permit 192.168.40.0 0.0.0.255
access-list 1 permit 192.168.50.0 0.0.0.255
ip nat inside source list 1 interface GigabitEthernet0/1 overload

end
write memory
```

#### Bảng giải thích chi tiết câu lệnh `EdgeRouter-Nhom8`:
| Câu lệnh | Chức năng kỹ thuật chi tiết |
|---|---|
| `ip nat inside` | Khai báo cổng `Gi0/0` là giao diện nội mạng chịu sự tác động của dịch vụ NAT từ phía bên trong. |
| `ip nat outside` | Khai báo cổng `Gi0/1` là giao diện ngoại vi hướng ra Internet công cộng. |
| `ip route 0.0.0.0 0.0.0.0 203.0.113.1` | Tuyến đường mặc định đẩy toàn bộ gói tin ra cổng nhà mạng ISP. |
| `ip route 192.168.x.0 255.255.255.0 10.0.0.2` | Định tuyến tĩnh chỉ đường cho gói tin phản hồi từ Internet sau khi giải mã NAT biết đường quay trở lại Core Switch qua cổng `10.0.0.2`. |
| `access-list 1 permit 10.0.0.0 0.0.0.3` | Cho phép dải IP kết nối trục Core Switch được phép dịch địa chỉ NAT ra Internet. |
| `access-list 1 permit 192.168.x.0 0.0.0.255` | Cấp quyền cho 5 dải mạng hợp lệ (HR, Finance, IT, Mgmt, Servers) tham gia quá trình biên dịch địa chỉ. |
| `ip nat inside source list 1 interface Gi0/1 overload` | **Lệnh kích hoạt PAT:** Mọi địa chỉ IP nguồn khớp với `access-list 1` khi đi qua cổng `Gi0/1` đều được dịch sang địa chỉ IP của cổng `Gi0/1` (`203.0.113.2`) kèm theo số hiệu cổng ngẫu nhiên. |

---

### 2.4.3. Cấu hình Router nhà mạng Internet (`ISP-Internet`)

#### Đoạn lệnh CLI chính:
```cisco
enable
configure terminal
hostname ISP-Internet

! 1. Cổng kết nối với EdgeRouter của doanh nghiệp
interface GigabitEthernet0/0
 description Link to EdgeRouter-Nhom8 (Gi0/1)
 ip address 203.0.113.1 255.255.255.252
 no shutdown
 exit

! 2. Giao diện ảo giả lập máy chủ DNS Internet Google
interface Loopback0
 description Simulated Internet Server (Google DNS 8.8.8.8)
 ip address 8.8.8.8 255.255.255.0
 no shutdown
 exit

end
write memory
```

#### Bảng giải thích chi tiết câu lệnh `ISP-Internet`:
| Câu lệnh | Chức năng kỹ thuật chi tiết |
|---|---|
| `interface GigabitEthernet0/0` | Truy cập cổng giao tiếp WAN nối sang doanh nghiệp. |
| `ip address 203.0.113.1 255.255.255.252` | Gán địa chỉ IP đầu cổng nhà mạng thuộc dải mạng con `/30`. |
| `interface Loopback0` | Tạo giao diện ảo trong phần mềm Router. Cổng này luôn ở trạng thái `up/up` mà không cần cắm dây cáp vật lý. |
| `ip address 8.8.8.8 255.255.255.0` | Gán địa chỉ IP `8.8.8.8` đóng vai trò máy chủ dịch vụ DNS ngoài Internet phục vụ kiểm tra Ping từ các máy trạm trong công ty. |

---

## 2.5. TỰ KIỂM CHỨNG TẦNG CORE VÀ KẾT QUẢ ĐO LƯỜNG BAN ĐẦU

Sau khi hoàn tất cấu hình, Thành viên 1 đã tiến hành chuỗi kiểm tra độc lập tại tầng mạng Lõi và ghi nhận kết quả như sau:
1. **Kiểm tra trạng thái cổng giao tiếp (`show ip interface brief`):**
   * Tất cả các giao diện ảo SVI (`Vlan10`, `Vlan20`, `Vlan30`, `Vlan40`, `Vlan50`, `Vlan99`) đều ở trạng thái `Status: up / Protocol: up`.
   * Cổng Routed Port `FastEthernet0/24` (`10.0.0.2`) và cổng `GigabitEthernet0/0` (`10.0.0.1`) đạt trạng thái `up / up`, đèn tín hiệu hiển thị **xanh lục toàn tuyến**.
2. **Kiểm tra định tuyến và kết nối Internet (`ping 8.8.8.8`):**
   * Kiểm tra từ `CoreSW-Nhom8`: Tỷ lệ thành công đạt **100%** (`!!!!!`).
   * Kiểm tra từ `EdgeRouter-Nhom8`: Tỷ lệ thành công đạt **100%** (`!!!!!`).
   * Kiểm tra từ máy trạm hợp lệ (`FIN-PC1` - `192.168.20.2`): Nhận phản hồi `Reply from 8.8.8.8: bytes=32 time<1ms TTL=253`.
3. **Kiểm tra cơ chế dịch địa chỉ NAT (`show ip nat translations` trên EdgeRouter):**
   * Bảng NAT ghi nhận phiên dịch chuyển đổi chính xác từ Inside Local `192.168.20.2` sang Inside Global `203.0.113.2` kết nối tới Outside Global `8.8.8.8`.
4. **Kiểm tra cách ly kẻ tấn công (`ATTACKER-PC`):**
   * Lệnh `ping 8.8.8.8` từ `ATTACKER-PC` (`192.168.99.2`) nhận kết quả `Destination host unreachable` do không được cấp phép trong danh sách NAT của Router biên.

Hạ tầng tầng Lõi và kết nối Internet đã được kiểm chứng hoạt động ổn định và sẵn sàng bàn giao cho Thành viên 2 tiếp tục triển khai các chính sách bảo mật chi tiết và dịch vụ máy chủ nội bộ.

---

# TÀI LIỆU THAM KHẢO (REFERENCES)

Danh mục tài liệu tham khảo và trích dẫn chuẩn học thuật (đã sẵn sàng tương thích với các lệnh `\cite{...}` khi chuyển sang LaTeX):

* **[1]** Verizon, *"Data Breach Investigations Report (DBIR),"* Verizon Enterprise Solutions, New York, NY, USA, Tech. Rep., 2024. [Online]. Available: `https://www.verizon.com/business/resources/reports/dbir/` *(Trích dẫn tại Mục 1.1.1 & Mục 1.1.2 về rủi ro tấn công Ransomware và lây lan dữ liệu qua người dùng cuối)*.
* **[2]** Cisco Systems, *"Cisco Networking Academy: Switching, Routing, and Wireless Essentials (SRWE) Companion Guide,"* Cisco Press, Indianapolis, IN, USA, 2021. *(Trích dẫn tại Mục 1.1.2, Mục 1.2.1, Mục 1.4.3 & Mục 2.3.1 về bão quảng bá, chuyển mạch SVI ASIC trên Catalyst 3560 và hoạt động Switch Layer 2/3)*.
* **[3]** K. Scarfone, P. Hoffman, and S. Quinn, *"Guidelines on Firewalls and Firewall Policy,"* National Institute of Standards and Technology (NIST), Gaithersburg, MD, USA, Special Publication (SP) 800-41 Rev. 1, Sep. 2009. [Online]. Available: `https://doi.org/10.6028/NIST.SP.800-41r1` *(Trích dẫn tại Mục 1.1.2, Mục 1.2.1 & Mục 1.4.6 về nguyên lý đặt Access Control List và phòng thủ chiều sâu Inbound/Outbound)*.
* **[4]** The MITRE Corporation, *"MITRE ATT&CK Framework: Technique T1021 (Remote Services) & T1046 (Network Service Discovery),"* MITRE ATT&CK Matrix for Enterprise, 2023. [Online]. Available: `https://attack.mitre.org/` *(Trích dẫn tại Mục 1.1.2 về kỹ thuật di chuyển ngang Lateral Movement và rủi ro Insider Threat)*.
* **[5]** T. Ylonen and C. Lonvick, *"The Secure Shell (SSH) Protocol Architecture,"* Internet Engineering Task Force (IETF), RFC 4251, Jan. 2006. [Online]. Available: `https://datatracker.ietf.org/doc/html/rfc4251` *(Trích dẫn tại Mục 1.1.2 về rủi ro của Telnet truyền bản rõ Clear-text so với SSH)*.
* **[6]** Cisco Systems, *"Enterprise Campus 3.0 Architecture: Overview and Framework,"* Cisco Validated Design (CVD), Cisco Systems Inc., San Jose, CA, USA, Design Guide, 2020. [Online]. Available: `https://www.cisco.com/c/en/us/td/docs/solutions/Enterprise/Campus/camp30.html` *(Trích dẫn tại Mục 1.2.1 & Mục 2.1.1 về kiến trúc phân cấp 3 tầng Core - Access - Edge)*.
* **[7]** IEEE Computer Society, *"IEEE Standard for Local and Metropolitan Area Networks—Bridges and Bridged Networks (IEEE 802.1Q-2018),"* IEEE, New York, NY, USA, Standard, 2018. [Online]. Available: `https://standards.ieee.org/standard/802_1Q-2018.html` *(Trích dẫn tại Mục 1.2.1 & Mục 1.4.2 về chuẩn gắn thẻ VLAN Tag 4-byte)*.
* **[8]** T. Ylonen and C. Lonvick, *"The Secure Shell (SSH) Transport Layer Protocol,"* Internet Engineering Task Force (IETF), RFC 4253, Jan. 2006. [Online]. Available: `https://datatracker.ietf.org/doc/html/rfc4253` *(Trích dẫn tại Mục 1.2.1 & Mục 1.4.7 về thuật toán mã hóa khóa RSA 1024-bit và SSHv2)*.
* **[9]** P. Srisuresh and K. Egevang, *"Traditional IP Network Address Translator (Traditional NAT / NAPT),"* Internet Engineering Task Force (IETF), RFC 3022, Jan. 2001. [Online]. Available: `https://datatracker.ietf.org/doc/html/rfc3022` *(Trích dẫn tại Mục 1.2.1, Mục 1.4.5 & Mục 2.3.3 về cơ chế Port Address Translation / NAT Overload)*.
* **[10]** Cisco Networking Academy, *"Cisco Packet Tracer Software Architecture and Simulation Capabilities,"* Cisco Systems Inc., 2024. [Online]. Available: `https://skillsforall.com/` *(Trích dẫn tại Mục 1.2.2 & Mục 1.4.1 về công cụ mô phỏng mạng)*.
* **[11]** Y. Rekhter, B. Moskowitz, D. Karrenberg, G. J. de Groot, and E. Lear, *"Address Allocation for Private Internets,"* Internet Engineering Task Force (IETF), BCP 5, RFC 1918, Feb. 1996. [Online]. Available: `https://datatracker.ietf.org/doc/html/rfc1918` *(Trích dẫn tại Mục 1.4.5 & Mục 2.2.1 về dải địa chỉ IPv4 Private Class A 10.0.0.0/8 và Class C 192.168.0.0/16)*.
* **[12]** M. Cotton, L. Vegoda, and D. Meyer, *"IPv4 Address Blocks Reserved for Documentation,"* Internet Engineering Task Force (IETF), BCP 153, RFC 5737, Jan. 2010. [Online]. Available: `https://datatracker.ietf.org/doc/html/rfc5737` *(Trích dẫn tại Mục 1.4.5 & Mục 2.2.1 về dải địa chỉ IP Public thử nghiệm TEST-NET-3 203.0.113.0/30)*.

