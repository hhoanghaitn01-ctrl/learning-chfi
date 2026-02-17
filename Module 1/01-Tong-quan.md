\## Mục lục

1\. \[Module 01: Pháp y máy tính trong thế giới ngày nay](#module-01)

2\. \[Module 02: Quy trình điều tra pháp y máy tính](#module-02)

3\. \[Module 03: Hiểu về đĩa cứng và hệ thống tập tin](#module-03)

4\. \[Module 04: Thu thập và sao chép dữ liệu](#module-04)

5\. \[Module 05: Chống lại các kỹ thuật Anti-Forensics](#module-05)

6\. \[Module 06: Pháp y hệ điều hành Windows](#module-06)

7\. \[Các Module mở rộng (07-15)](#cac-module-mo-rong)



<a name="module-01"></a>

\## Module 01: Computer Forensics in Today’s World

\*\*Mục tiêu:\*\* Hiểu các nguyên tắc cơ bản, luật pháp và các loại chứng cứ số.



\*   \*\*Định nghĩa:\*\* Tập hợp các quy trình phương pháp luận để xác định, thu thập, bảo quản, phân tích và trình bày chứng cứ số sao cho được chấp nhận tại tòa án \[1].

\*   \*\*Các loại chứng cứ:\*\*

&nbsp;   \*   \*\*Dữ liệu dễ bay hơi (Volatile Data):\*\* Dữ liệu trong RAM, cache, trạng thái mạng, biến mất khi tắt máy \[2].

&nbsp;   \*   \*\*Dữ liệu không dễ bay hơi (Non-volatile Data):\*\* Dữ liệu lưu trên ổ cứng, USB, đĩa quang \[3].

\*   \*\*Quy tắc chứng cứ (Rules of Evidence):\*\*

&nbsp;   \*   \*\*Tính toàn vẹn (Integrity):\*\* Đảm bảo dữ liệu không bị thay đổi.

&nbsp;   \*   \*\*Tính xác thực (Authenticity):\*\* Chứng minh dữ liệu là thật và liên quan đến vụ án.

&nbsp;   \*   \*\*Quy tắc Bằng chứng tốt nhất (Best Evidence Rule):\*\* Tòa án ưu tiên bản gốc, nhưng bản sao (duplicate) được chấp nhận nếu được xác thực đúng cách \[4, 5].

\*   \*\*Tiêu chuẩn:\*\* Tuân thủ các tiêu chuẩn như ISO/IEC 27037 (thu thập và bảo quản chứng cứ số) \[6].



<a name="module-02"></a>

\## Module 02: Computer Forensics Investigation Process

\*\*Mục tiêu:\*\* Nắm vững các giai đoạn của một cuộc điều tra từ khi nhận thông báo đến khi báo cáo.



1\.  \*\*Giai đoạn Tiền điều tra:\*\*

&nbsp;   \*   Thiết lập phòng Lab (CFL), chuẩn bị công cụ phần cứng/phần mềm.

&nbsp;   \*   Xây dựng đội phản ứng nhanh (First Response Team) \[7].

2\.  \*\*Phản ứng đầu tiên (First Response):\*\*

&nbsp;   \*   Bảo vệ hiện trường, chụp ảnh, ghi chép sơ bộ.

&nbsp;   \*   Thu thập thông tin từ những người có mặt (interview) \[8].

3\.  \*\*Tìm kiếm và Thu giữ (Search and Seizure):\*\*

&nbsp;   \*   Cần có lệnh khám xét (Search Warrant) hoặc sự đồng thuận (Consent) \[9, 10].

&nbsp;   \*   Quy trình thu giữ thiết bị điện tử: Nếu máy đang bật, chụp ảnh màn hình, thu thập dữ liệu RAM trước khi tắt (hoặc rút nguồn nếu cần thiết để bảo vệ dữ liệu) \[11].

4\.  \*\*Chuỗi hành trình chứng cứ (Chain of Custody):\*\*

&nbsp;   \*   Tài liệu pháp lý quan trọng ghi lại lịch sử thu thập, vận chuyển và lưu trữ chứng cứ để tránh bị thay đổi hoặc đánh tráo \[12].

5\.  \*\*Báo cáo:\*\* Tạo báo cáo điều tra chi tiết và đóng vai trò nhân chứng chuyên gia (Expert Witness) tại tòa \[13, 14].



<a name="module-03"></a>

\## Module 03: Understanding Hard Disks and File Systems

\*\*Mục tiêu:\*\* Hiểu sâu về cấu trúc lưu trữ và cách hệ điều hành quản lý tập tin.



\*   \*\*Cấu trúc vật lý:\*\*

&nbsp;   \*   \*\*HDD:\*\* Platter, Track, Sector, Cluster \[15].

&nbsp;   \*   \*\*SSD:\*\* Sử dụng bộ nhớ Flash (NAND), không có bộ phận chuyển động \[16].

\*   \*\*Phân vùng (Partitioning):\*\*

&nbsp;   \*   \*\*MBR (Master Boot Record):\*\* Cấu trúc cũ, giới hạn 4 phân vùng chính, lưu ở sector đầu tiên \[17].

&nbsp;   \*   \*\*GPT (GUID Partition Table):\*\* Chuẩn mới (đi cùng UEFI), hỗ trợ ổ đĩa lớn hơn, bảo vệ dữ liệu tốt hơn \[18].

\*   \*\*Hệ thống tập tin (File Systems):\*\*

&nbsp;   \*   \*\*Windows:\*\* FAT (FAT12/16/32), NTFS (hỗ trợ bảo mật, nén, EFS), ReFS (Resilient File System) \[19-21].

&nbsp;   \*   \*\*Linux:\*\* Ext2, Ext3, Ext4 (hỗ trợ journaling) \[22, 23].

&nbsp;   \*   \*\*macOS:\*\* HFS+, APFS (Apple File System - tối ưu cho SSD) \[24, 25].

\*   \*\*Kỹ thuật phân tích:\*\*

&nbsp;   \*   \*\*File Slack:\*\* Dữ liệu còn sót lại trong cluster chưa được ghi đè, nơi chứa thông tin ẩn \[26].

&nbsp;   \*   \*\*Hex Editor:\*\* Sử dụng để xem chữ ký file (File Signature) nhằm xác định định dạng tập tin thực tế \[27, 28].



<a name="module-04"></a>

\## Module 04: Data Acquisition and Duplication

\*\*Mục tiêu:\*\* Kỹ thuật sao chép dữ liệu mà không làm thay đổi bằng chứng gốc.



\*   \*\*Các phương pháp thu thập:\*\*

&nbsp;   \*   \*\*Live Acquisition:\*\* Thu thập khi máy tính đang hoạt động (lấy RAM, process đang chạy).

&nbsp;   \*   \*\*Dead Acquisition:\*\* Thu thập từ ổ cứng khi máy đã tắt \[29].

\*   \*\*Định dạng ảnh (Image Formats):\*\*

&nbsp;   \*   \*\*Raw (dd):\*\* Sao chép bit-by-bit, không nén, không metadata \[30].

&nbsp;   \*   \*\*Proprietary (E01, AFF4):\*\* Nén, chứa metadata, kiểm tra toàn vẹn \[31, 32].

\*   \*\*Xác thực (Validation):\*\* Sử dụng hàm băm (MD5, SHA-1, SHA-256) để so sánh bản sao với bản gốc \[33].

\*   \*\*Công cụ:\*\* FTK Imager, Guymager (Linux), dd, dcfldd \[34, 35].

\*   \*\*RAID:\*\* Hiểu về các cấp độ RAID (0, 1, 5, 10) để thu thập và tái dựng lại dữ liệu từ hệ thống đĩa phức tạp \[36].



<a name="module-05"></a>

\## Module 05: Defeating Anti-Forensics Techniques

\*\*Mục tiêu:\*\* Phát hiện và xử lý các nỗ lực che giấu hoặc hủy dữ liệu của tội phạm.



\*   \*\*Khôi phục dữ liệu:\*\*

&nbsp;   \*   \*\*Recycle Bin:\*\* Phân tích file `$I` và `$R` để khôi phục thông tin file đã xóa \[37].

&nbsp;   \*   \*\*File Carving:\*\* Khôi phục file dựa trên header/footer khi không còn metadata hệ thống (sử dụng công cụ như Scalpel, Photorec) \[38].

\*   \*\*Mật khẩu và Mã hóa:\*\*

&nbsp;   \*   Kỹ thuật dò mật khẩu: Dictionary attack, Brute-force, Rainbow table \[39].

&nbsp;   \*   Công cụ: John the Ripper, Hashcat, Cain \& Abel \[40].

\*   \*\*Steganography (Giấu tin):\*\* Phát hiện dữ liệu ẩn trong file ảnh/âm thanh bằng cách phân tích sự thay đổi bit hoặc thống kê màu sắc \[41].

\*   \*\*Trail Obfuscation:\*\* Phát hiện việc thay đổi đuôi file, xóa log, hoặc giả mạo thời gian (Timestomping) \[42].



<a name="module-06"></a>

\## Module 06: Windows Forensics

\*\*Mục tiêu:\*\* Điều tra chuyên sâu trên môi trường Windows.



\*   \*\*Thu thập dữ liệu dễ bay hơi (Volatile):\*\*

&nbsp;   \*   Sử dụng các lệnh như `netstat` (kết nối mạng), `psloggedon` (người dùng đăng nhập), `tasklist` (tiến trình) \[43-45].

\*   \*\*Phân tích Registry:\*\*

&nbsp;   \*   Tìm kiếm thông tin về thiết bị USB đã kết nối (USBSTOR), phần mềm đã cài đặt, chương trình khởi động cùng Windows (Run keys) \[46-48].

&nbsp;   \*   UserAssist: Theo dõi các chương trình người dùng hay sử dụng \[49].

\*   \*\*Phân tích Trình duyệt (Web Browser Forensics):\*\*

&nbsp;   \*   Phân tích History, Cookies, Cache của Chrome, Edge, Firefox để tái hiện hành vi lướt web \[50, 51].

\*   \*\*Phân tích sự kiện (Event Logs):\*\* Kiểm tra log hệ thống để tìm dấu hiệu xâm nhập, đăng nhập thất bại.

\*   \*\*Bộ nhớ (Memory Forensics):\*\* Sử dụng công cụ như Volatility để phân tích file dump RAM, tìm malware không lưu trên ổ cứng \[52].



<a name="cac-module-mo-rong"></a>

\## Các Module mở rộng (Tổng quan)

\*Các module sau mở rộng phạm vi điều tra sang các nền tảng và công nghệ khác:\*



\*   \*\*Module 07: Linux and Mac Forensics:\*\* Điều tra trên hệ điều hành nguồn mở và Apple.

\*   \*\*Module 08: Network Forensics:\*\* Phân tích gói tin, log tường lửa, IDS.

\*   \*\*Module 09: Web Application Forensics:\*\* Điều tra tấn công web (SQLi, XSS).

\*   \*\*Module 10: Database Forensics:\*\* Truy vết dữ liệu trong CSDL.

\*   \*\*Module 11: Dark Web Forensics:\*\* Điều tra trên mạng ẩn danh Tor.

\*   \*\*Module 12: Cloud Forensics:\*\* Điều tra trên AWS, Azure.

\*   \*\*Module 13: Email and Social Media Forensics:\*\* Phân tích header email, lừa đảo.

\*   \*\*Module 14: Mobile Forensics:\*\* Điều tra Android/iOS.

\*   \*\*Module 15: IoT Forensics:\*\* Điều tra thiết bị thông minh.



