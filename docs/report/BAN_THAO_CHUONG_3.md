# BẢN THẢO BÁO CÁO KỸ THUẬT: CHƯƠNG 3
## ĐỀ TÀI: THIẾT KẾ VÀ MÔ PHỎNG HỆ THỐNG MẠNG DOANH NGHIỆP AN TOÀN SỬ DỤNG VLAN, INTER-VLAN ROUTING VÀ ACL TRÊN CISCO PACKET TRACER
**Học phần:** Thiết kế, Cài đặt và Quản trị Mạng  
**Đơn vị thực hiện:** Nhóm 8  
**Tác giả phần này:** Thành viên 2: Trần Trung Đức (MSSV: 20237427)

---

# CHƯƠNG 3: TRIỂN KHAI CHÍNH SÁCH AN TOÀN MẠNG VÀ DỊCH VỤ MÁY CHỦ

## 3.1. Cấu hình chuyển mạch tầng Access và đường truyền Trunk

Hai Switch Layer 2 Cisco Catalyst 2960-24TT tại tầng truy cập (`AccessSW1-Nhom8` và `AccessSW2-Nhom8`) kết nối trực tiếp đến máy trạm người dùng, cụm máy chủ và thiết bị giả lập tấn công. Trên mỗi Switch Access, nhóm chỉ khai báo đúng các VLAN có thiết bị cắm vào nó để thu gọn bảng VLAN cục bộ và hạn chế lưu lượng quảng bá đi xuống nhánh mạng không liên quan.

### 3.1.1. Phân chia cổng Access, PortFast và đường Trunk 802.1Q

Mỗi cổng nối tới máy trạm hoặc máy chủ được đặt cố định ở chế độ `switchport mode access` và gán vào một VLAN duy nhất. Cách cấu hình này tắt quá trình tự động thương lượng giao thức DTP (Dynamic Trunking Protocol), tránh trường hợp một thiết bị đầu cuối giả mạo gói tin DTP để nâng cấp cổng thành đường Trunk và nghe lén lưu lượng của các VLAN khác.

Trên các cổng Access, tính năng `spanning-tree portfast` giúp cổng chuyển thẳng từ trạng thái chặn sang trạng thái chuyển tiếp (`Forwarding`) ngay khi máy tính khởi động hoặc cắm dây mạng, bỏ qua khoảng 30 giây chờ ở hai trạng thái Listening và Learning của giao thức Spanning Tree (STP). Đường nối từ `Gi0/1` trên hai Switch Access lên `CoreSW-Nhom8` dùng chế độ `switchport mode trunk` theo chuẩn IEEE 802.1Q kết hợp lệnh `switchport trunk allowed vlan` để lọc bớt các VLAN không tồn tại trên Switch nhánh đó.

| Thiết bị | Cổng vật lý | Chế độ hoạt động | VLAN cho phép | Thiết bị đầu cuối kết nối |
|---|---|---|---|---|
| `AccessSW1-Nhom8` | `Fa0/1 - 4` | Access (PortFast) | VLAN 10 (HR) | 4 máy phòng Nhân sự |
| `AccessSW1-Nhom8` | `Fa0/5 - 8` | Access (PortFast) | VLAN 20 (Finance) | 4 máy phòng Kế toán |
| `AccessSW1-Nhom8` | `Gi0/1` | Trunk 802.1Q | 10, 20 | Uplink lên `CoreSW-Nhom8` (`Gi0/1`) |
| `AccessSW2-Nhom8` | `Fa0/1 - 4` | Access (PortFast) | VLAN 30 (IT) | 4 máy phòng Kỹ thuật IT |
| `AccessSW2-Nhom8` | `Fa0/5 - 6` | Access (PortFast) | VLAN 40 (Management) | 2 máy Ban Giám đốc |
| `AccessSW2-Nhom8` | `Fa0/7 - 9` | Access (PortFast) | VLAN 50 (Servers) | `DNS-Server`, `WEB-Server`, máy chủ phụ |
| `AccessSW2-Nhom8` | `Fa0/10` | Access (PortFast) | VLAN 99 (Attacker) | `ATTACKER-PC` |
| `AccessSW2-Nhom8` | `Gi0/1` | Trunk 802.1Q | 30, 40, 50, 99 | Uplink lên `CoreSW-Nhom8` (`Gi0/2`) |

### 3.1.2. Cấu hình chi tiết trên `AccessSW1-Nhom8` và `AccessSW2-Nhom8`

Kịch bản cấu hình cho `AccessSW1-Nhom8` (tệp `Configs/Access-SW1-Nhom8.txt`):

```cisco
hostname AccessSW1-Nhom8

! 1. Khoi tao VLAN tren Access Switch 1
vlan 10
 name HR
vlan 20
 name Finance
exit

! 2. Gan cong Access cho phong Nhan su (HR - VLAN 10)
interface range FastEthernet0/1 - 4
 description Access Ports - VLAN 10 (HR)
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 no shutdown
exit

! 3. Gan cong Access cho phong Ke toan (Finance - VLAN 20)
interface range FastEthernet0/5 - 8
 description Access Ports - VLAN 20 (Finance)
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 no shutdown
exit

! 4. Cong Trunk 802.1Q noi len CoreSW-Nhom8 (Gi0/1)
interface GigabitEthernet0/1
 description Trunk Uplink to CoreSW-Nhom8 (Gi0/1)
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 no shutdown
exit

end
write memory
```

Kịch bản cấu hình cho `AccessSW2-Nhom8` (tệp `Configs/Access-SW2-Nhom8.txt`):

```cisco
hostname AccessSW2-Nhom8

! 1. Khoi tao VLAN tren Access Switch 2
vlan 30
 name IT
vlan 40
 name Management
vlan 50
 name Servers
vlan 99
 name Attacker
exit

! 2. Gan cong Access cho phong Ky thuat (IT - VLAN 30)
interface range FastEthernet0/1 - 4
 description Access Ports - VLAN 30 (IT)
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast
 no shutdown
exit

! 3. Gan cong Access cho Ban Giam doc (Management - VLAN 40)
interface range FastEthernet0/5 - 6
 description Access Ports - VLAN 40 (Management)
 switchport mode access
 switchport access vlan 40
 spanning-tree portfast
 no shutdown
exit

! 4. Gan cong Access cho cum May chu (Servers - VLAN 50)
interface range FastEthernet0/7 - 9
 description Access Ports - VLAN 50 (Servers)
 switchport mode access
 switchport access vlan 50
 spanning-tree portfast
 no shutdown
exit

! 5. Gan cong co lap cho thiet bi tan cong (Attacker - VLAN 99)
interface FastEthernet0/10
 description Isolated Port - VLAN 99 (Attacker)
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 no shutdown
exit

! 6. Cong Trunk 802.1Q noi len CoreSW-Nhom8 (Gi0/2)
interface GigabitEthernet0/1
 description Trunk Uplink to CoreSW-Nhom8 (Gi0/2)
 switchport mode trunk
 switchport trunk allowed vlan 30,40,50,99
 no shutdown
exit

end
write memory
```

| Câu lệnh CLI | Tác dụng trên thiết bị |
|---|---|
| `hostname AccessSW1-Nhom8` | Đặt tên định danh Switch đồng bộ trên toàn hệ thống. |
| `switchport mode access` | Khóa cổng ở chế độ truy cập cho thiết bị đầu cuối, tắt thương lượng Trunk. |
| `switchport access vlan <id>` | Gán cổng vật lý thuộc về VLAN chỉ định. |
| `spanning-tree portfast` | Cho phép cổng vào thẳng trạng thái chuyển tiếp gói tin, tránh chờ 30 giây của STP. |
| `switchport mode trunk` | Bật đường trung kế mang nhiều VLAN trên cùng một cáp uplink. |
| `switchport trunk allowed vlan 10,20` | Chỉ cho phép lưu lượng thuộc danh sách VLAN liệt kê đi qua đường Trunk. |

---

## 3.2. Thiết kế và triển khai chính sách kiểm soát truy cập (ACL)

Sau khi bật định tuyến `ip routing` trên `CoreSW-Nhom8`, tất cả các VLAN mặc định có thể giao tiếp tự do với nhau qua các giao diện ảo SVI. Để thực thi phân quyền giữa các phòng ban và cô lập vùng nghi nhiễm, nhóm sử dụng Access Control List (ACL) ngay tại tầng Core.

### 3.2.1. So sánh Standard ACL và Extended ACL, nguyên tắc áp dụng

Cisco IOS hỗ trợ hai loại ACL chính gồm Standard ACL (số hiệu `1-99` hoặc đặt tên) và Extended ACL (số hiệu `100-199` hoặc đặt tên). Standard ACL chỉ đọc địa chỉ IP nguồn trong phần đầu gói tin IP, phù hợp cho các tình huống lọc đơn giản như giới hạn dải IP được phép đăng nhập quản trị từ xa qua VTY. Extended ACL kiểm tra đồng thời IP nguồn, IP đích, giao thức lớp 3/4 (`ip`, `tcp`, `udp`, `icmp`) và số hiệu cổng dịch vụ (như TCP port `22` của SSH), nên đáp ứng được yêu cầu kiểm soát lưu lượng theo từng cặp phòng ban.

Cisco IOS duyệt các dòng lệnh trong ACL từ trên xuống dưới và dừng ngay tại dòng đầu tiên khớp với gói tin (nguyên tắc first match). Ở cuối mỗi ACL luôn tồn tại ngầm một luật chặn tất cả (`deny ip any any`, gọi là implicit deny). Nếu một danh sách chỉ viết các dòng `deny` mà quên thêm dòng `permit ip any any` ở cuối, toàn bộ lưu lượng hợp lệ khác như truy cập máy chủ Web/DNS hoặc ra Internet cũng sẽ bị hủy theo.

Về vị trí đặt, Extended ACL nên gắn theo chiều vào (`in`) tại giao diện SVI gần nguồn phát sinh gói tin nhất. Khi một máy phòng HR gửi gói tin sang phòng Finance, gói tin vừa đi vào `Vlan10` đã bị `HR-ACL` kiểm tra và loại bỏ trước khi Core Switch tra bảng định tuyến.

### 3.2.2. Ma trận chính sách và cấu hình Extended ACL trên `CoreSW-Nhom8`

Trong giai đoạn rà soát bản `v1`, kết quả kiểm thử thực tế ghi nhận ba thiếu sót ở lớp lọc gói tin: các ACL đã tạo nhưng chưa gắn lệnh `ip access-group` lên SVI (`BUG-01`), danh sách `FIN-ACL` chưa chặn chiều Finance sang IT (`BUG-02`), và việc gắn một ACL theo chiều `in` trên `Vlan99` vẫn cho phép máy nội bộ ping vào địa chỉ `192.168.99.10` (`BUG-03`). Để cô lập hoàn toàn phân vùng VLAN 99 theo cả hai chiều gửi và nhận, nhóm tách luật thành hai danh sách đặt trên `interface Vlan99`: `BLOCK-ATTACKER` lọc chiều `in` (từ Attacker đi ra) và `BLOCK-TO-ATTACKER` lọc chiều `out` (từ các VLAN khác đi vào VLAN 99).

| Tên ACL | SVI áp dụng | Chiều lọc | Hành động lọc chi tiết |
|---|---|---|---|
| `HR-ACL` | `Vlan10` | `in` | Chặn `192.168.10.0/24` gửi sang `192.168.20.0/24` (Finance); cho phép các đích hợp lệ khác. |
| `FIN-ACL` | `Vlan20` | `in` | Chặn `192.168.20.0/24` gửi sang `192.168.10.0/24` (HR) và `192.168.30.0/24` (IT); chặn TCP port `22` (SSH) sang `192.168.50.0/24`; cho phép dịch vụ Web, DNS, FTP và Internet. |
| `BLOCK-ATTACKER` | `Vlan99` | `in` | Chặn toàn bộ gói tin xuất phát từ `192.168.99.0/24` đi tới bất kỳ mạng nào (`any`). |
| `BLOCK-TO-ATTACKER` | `Vlan99` | `out` | Chặn toàn bộ gói tin từ mạng nội bộ định tuyến đi vào `192.168.99.0/24`. |

Đoạn lệnh cấu hình ACL thực tế trên `CoreSW-Nhom8` (trích từ `Configs/CORE-SW-Nhom8.txt`):

```cisco
! 1. HR ACL - Chan HR -> Finance (gan chieu Inbound tren SVI Vlan10)
ip access-list extended HR-ACL
 deny ip 192.168.10.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
exit
!
interface Vlan10
 ip access-group HR-ACL in
exit

! 2. Finance ACL - Chan Finance -> HR, Finance -> IT va SSH -> Server
ip access-list extended FIN-ACL
 deny ip 192.168.20.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.20.0 0.0.0.255 192.168.30.0 0.0.0.255
 deny tcp 192.168.20.0 0.0.0.255 192.168.50.0 0.0.0.255 eq 22
 permit ip any any
exit
!
interface Vlan20
 ip access-group FIN-ACL in
exit

! 3. Attacker ACLs - Co lap VLAN 99 hoan toan 2 chieu
ip access-list extended BLOCK-ATTACKER
 deny ip 192.168.99.0 0.0.0.255 any
 permit ip any any
exit
!
ip access-list extended BLOCK-TO-ATTACKER
 deny ip any 192.168.99.0 0.0.0.255
 permit ip any any
exit
!
interface Vlan99
 ip access-group BLOCK-ATTACKER in
 ip access-group BLOCK-TO-ATTACKER out
exit
```

Trong quá trình triển khai trên phần mềm mô phỏng Cisco Packet Tracer với dòng Switch Catalyst 3560 (IOS `12.2(37)SE1`), lệnh `show running-config` và `show ip interface VlanX` có thể không in ra dòng `ip access-group` trên SVI dù câu lệnh đã được nạp thành công. Khi kiểm tra thực tế bằng lệnh `ping` giữa các máy trạm hoặc chạy chế độ Simulation Mode, gói tin bị chặn đúng chính sách (`Destination host unreachable`) và bộ đếm `matches` trong lệnh `show ip access-lists` vẫn tăng lên tương ứng với số gói bị hủy.

---

## 3.3. Bảo mật mặt phẳng quản trị bằng SSHv2

Giao thức Telnet truyền toàn bộ dữ liệu phiên làm việc, bao gồm tên đăng nhập, mật khẩu và câu lệnh cấu hình, dưới dạng văn bản rõ (clear-text) theo chuẩn RFC 4251. Nếu một thiết bị trong mạng nội bộ thực hiện nghe lén lưu lượng trên đường truyền, thông tin tài khoản quản trị Switch sẽ bị lộ trực tiếp. Để khắc phục, nhóm tắt hoàn toàn Telnet trên `CoreSW-Nhom8` và thay thế bằng giao thức SSH phiên bản 2 (RFC 4253).

Quá trình thiết lập SSHv2 gồm bốn bước kỹ thuật: khai báo tên miền cục bộ (`ip domain-name nhom8.internal`), tạo tài khoản quản trị cấp cao nhất (`privilege 15`) dùng hàm băm mật khẩu `secret` thay cho `password`, sinh cặp khóa bất đối xứng RSA độ dài `1024` bit để mã hóa phiên kết nối, và ép hệ thống chỉ chạy phiên bản SSHv2 (`ip ssh version 2`). Trên dòng Switch Catalyst 3560 trong Packet Tracer, lệnh `crypto key generate rsa` không nhận tham số `modulus 1024` trên cùng một dòng mà yêu cầu nhập số bit `1024` theo dạng hỏi đáp tương tác ngay trên CLI.

Song song với mã hóa đường truyền, nhóm tạo một Standard ACL tên `SSH-MGMT` chỉ cho phép dải mạng của phòng Kỹ thuật IT (`192.168.30.0/24`) và Ban Giám đốc (`192.168.40.0/24`) mở phiên quản trị từ xa, rồi gắn vào các cổng đầu cuối ảo `line vty 0 15` bằng lệnh `access-class SSH-MGMT in`. Các máy thuộc HR, Finance hoặc VLAN 99 khi cố mở phiên SSH hay Telnet vào địa chỉ SVI đều bị Switch từ chối ngay ở bước bắt tay (`Connection refused`).

```cisco
ip domain-name nhom8.internal
username ITADMIN privilege 15 secret Cisco@123
crypto key generate rsa
! (Nhap modulus 1024 bit khi he thong hoi tuong tac)
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3

ip access-list standard SSH-MGMT
 permit 192.168.30.0 0.0.0.255
 permit 192.168.40.0 0.0.0.255
 deny any
exit

line vty 0 15
 transport input ssh
 login local
 access-class SSH-MGMT in
exit
```

| Câu lệnh CLI | Tác dụng bảo mật |
|---|---|
| `username ITADMIN privilege 15 secret Cisco@123` | Tạo tài khoản đặc quyền mức 15 và lưu mật khẩu ở dạng chuỗi băm một chiều. |
| `crypto key generate rsa` | Tạo khóa RSA 1024-bit làm nền tảng trao đổi khóa cho SSH. |
| `ip ssh version 2` | Vô hiệu hóa SSHv1 cũ có lỗ hổng bảo mật, chỉ dùng SSHv2. |
| `ip ssh time-out 60` / `authentication-retries 3` | Giới hạn thời gian chờ phiên nhập liệu còn 60 giây và tối đa 3 lần nhập sai mật khẩu. |
| `transport input ssh` | Chặn hoàn toàn kết nối Telnet trên các đường VTY `0-15`. |
| `login local` | Bắt buộc xác thực theo tài khoản cục bộ đã khai báo trên Switch. |
| `access-class SSH-MGMT in` | Giới hạn chỉ máy thuộc VLAN 30 và VLAN 40 được phép truy cập vào cổng VTY. |

---

## 3.4. Triển khai cụm máy chủ dịch vụ nội bộ tại VLAN 50

Các máy chủ cung cấp dịch vụ dùng chung được đặt tách biệt trong `VLAN 50` (`192.168.50.0/24`, Default Gateway `192.168.50.1`) và gắn vào cổng `Fa0/7 - 9` trên `AccessSW2-Nhom8`. Toàn bộ các phòng ban hợp lệ (VLAN 10, 20, 30, 40) đều có quyền truy cập dịch vụ Web, DNS và FTP tại vùng này, ngoại trừ chiều SSH quản trị từ phòng Finance bị chặn bởi `FIN-ACL` và mọi lưu lượng từ VLAN 99 bị chặn bởi `BLOCK-ATTACKER`.

| Máy chủ | Địa chỉ IP | Subnet Mask | Default Gateway | Dịch vụ cấu hình |
|---|---|---|---|---|
| `DNS-Server` | `192.168.50.11` | `255.255.255.0` | `192.168.50.1` | DNS Service (`ON`): `portal.nhom8.internal` $\rightarrow$ `192.168.50.12`, `ftp.nhom8.internal` $\rightarrow$ `192.168.50.12` |
| `WEB-Server` | `192.168.50.12` | `255.255.255.0` | `192.168.50.1` | HTTP & HTTPS (`ON`) với trang `index.html` cổng thông tin Nhóm 8; FTP (`ON`) với tài khoản `cisco` |

Trên thực tế trong bản `v1`, dịch vụ DNS đang bị tắt và các máy trạm trỏ ô DNS Server về `8.8.8.8`. Địa chỉ `8.8.8.8` trên router `ISP-Internet` chỉ là một giao diện `Loopback0` dùng để kiểm chứng lệnh `ping` ra ngoài Internet, không chạy dịch vụ phân giải tên miền. Do đó, ở bước triển khai dịch vụ, nhóm bật DNS trên `DNS-Server` (`192.168.50.11`), thêm bản ghi `A Record` cho tên miền `portal.nhom8.internal` trỏ về `192.168.50.12`, đồng thời cập nhật trường **DNS Server** trên các máy trạm hợp lệ về `192.168.50.11`. Khi nhân viên mở trình duyệt và nhập địa chỉ `http://portal.nhom8.internal`, máy trạm gửi gói tin truy vấn DNS (UDP cổng 53) qua Core Switch tới `192.168.50.11` để nhận địa chỉ IP `192.168.50.12`, sau đó thiết lập phiên TCP cổng 80 tới `WEB-Server` để tải trang cổng thông tin nội bộ của Nhóm 8.
