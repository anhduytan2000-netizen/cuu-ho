1. Hướng dẫn chi tiết
Chuẩn bị file và link Raw trên GitHub
Mở file code trong kho lưu trữ anhduytan2000-netizen/cuu-ho trên nhánh main.

Đảm bảo file lưu ở định dạng UTF-8 (ưu tiên UTF-8 with BOM nếu chạy trên Windows PowerShell 5.1) để tiếng Việt hiển thị đúng và không bị lỗi ký tự.

Chuyển đường dẫn giao diện web sang địa chỉ Raw:

---PowerShell
------------------------------------------------------------------------
https://raw.githubusercontent.com/anhduytan2000-netizen/cuu-ho/main/code
------------------------------------------------------------------------
Thực thi script qua irm | iex
Mở Terminal (Admin) hoặc Windows PowerShell (Admin) (Win + X -> chọn quyền Admin, hoặc tìm powershell và nhấn Ctrl + Shift + Enter).

Kiểm tra thành công: Tiêu đề cửa sổ hiển thị Administrator và dấu nhắc lệnh nằm ở C:\Windows\System32.

Dán lệnh sau và nhấn Enter:

---PowerShell
------------------------------------------------------------------------------
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
-----------------------------------------------------------------------------------
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/cuu-ho/main/code" | iex
--------------------------------------------------------------------------------------
Kiểm tra thành công: Script tải nội dung về RAM mà không báo lỗi 404 hay lỗi kết nối SSL, sau đó hiện menu lựa chọn chức năng.

Chọn các mục cứu hộ/sửa lỗi theo số thứ tự rồi bấm 0 để thoát sạch khỏi vòng lặp menu.

Kiểm tra thành công: Menu dừng lại hẳn, không lặp lại và trả về dấu nhắc lệnh PowerShell bình thường.

2. Các lưu ý quan trọng
Không dùng break để thoát vòng lặp while bên trong switch: Trong PowerShell, break đặt trong switch chỉ thoát khối switch chứ không thoát vòng lặp while bao ngoài. Hãy dùng biến điều kiện ($running = $false) để thoát menu sạch sẽ.

Cẩn trọng khi chạy mã từ xa qua iex: Invoke-Expression thực thi trực tiếp mã tải về trong bộ nhớ. Chỉ nên chạy URL của chính bạn hoặc nguồn tin cậy; nếu cần kiểm soát chặt, có thể tải nội dung script về biến hoặc file tạm để kiểm tra trước khi chạy.

Quyền Admin và khởi động lại sau reset mạng: Các lệnh như netsh winsock reset, netsh int ip reset, DISM, sfc /scannow và dọn thư mục hệ thống yêu cầu quyền Administrator. Sau khi reset tầng mạng, hãy khởi động lại máy để cấu hình áp dụng đầy đủ.

Độ trễ cập nhật của link Raw và Read-Host: Sau khi sửa và commit code mới trên GitHub, nếu chạy lại irm | iex ngay mà vẫn thấy bản cũ, hãy chờ vài giây hoặc mở phiên PowerShell mới. Ngoài ra, script dùng Read-Host / ReadKey chỉ phù hợp chạy tương tác trực tiếp, không dùng cho tác vụ chạy nền tự động không có người nhập liệu.
