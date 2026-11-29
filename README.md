Cài đặt và chạy website lần đầu
Mở Terminal và chạy lần lượt các lệnh dưới đây.

1. Tạo môi trường Python riêng cho dự án bằng Python 3.12.

py -3.12 -m venv .venv

2. Cài đặt các thư viện cần thiết theo danh sách trong tệp requirements.txt.

.\.venv\Scripts\python.exe -m pip install -r requirements.txt

3. Tạo tệp cấu hình .env từ tệp mẫu .env.example. Nếu đã có .env, lệnh sẽ tự bỏ qua.

if (!(Test-Path .env)) { Copy-Item .env.example .env }

4. Tạo hoặc cập nhật các bảng trong cơ sở dữ liệu của dự án.

.\.venv\Scripts\python.exe manage.py migrate

5. Kiểm tra cấu hình Django để phát hiện lỗi trước khi khởi động website.

.\.venv\Scripts\python.exe manage.py check


6. Khởi động website trên máy tính. Giữ cửa sổ PowerShell mở rồi truy cập http://127.0.0.1:8000/.

.\.venv\Scripts\python.exe manage.py runserver
Sau khi đã cài đặt, chỉ cần chạy lại lệnh ở bước 6 để mở website. Nhấn Ctrl+C trong Terminal để dừng website.

7. Tên đăng nhập và mật khẩu
- Quản lý: admin mk: admin123
- Giáo viên: WillTran mk: 123456
- Học viên: kieuanh01 mk: T253@123

Bật chức năng AI khi cần

1. Kiểm tra cấu hình OpenAI trên máy trước khi chạy tiến trình xử lý AI. Chạy lệnh trong cửa sổ Terminal thứ hai. Chọn New Tab là có thể thêm cửa sổ

.\.venv\Scripts\python.exe manage.py check_openai

2. Khởi động tiến trình xử lý các yêu cầu AI đang chờ, chẳng hạn như bài Vocabulary hoặc Speaking. Chạy tiếp trong cửa sổ PowerShell thứ hai và giữ cửa sổ này mở.

.\.venv\Scripts\python.exe manage.py run_ai_worker

3. Kiểm tra định kỳ và đánh dấu các yêu cầu AI đã quá thời hạn xử lý. Chạy lệnh trong cửa sổ PowerShell thứ ba và giữ cửa sổ này mở.

.\.venv\Scripts\python.exe manage.py expire_ai_jobs --loop
Các lệnh dùng khi gặp lỗi
Kiểm tra phiên bản Python đã cài đặt nếu PowerShell báo không tìm thấy lệnh py.

python --version

Tạo môi trường Python riêng bằng lệnh python nếu kết quả kiểm tra hiển thị Python 3.12. Dùng lệnh này thay cho bước 1.

python -m venv .venv

Liệt kê các tệp trong thư mục hiện tại để kiểm tra xem đã mở đúng thư mục chứa manage.py và requirements.txt chưa.

Get-ChildItem

Chạy website ở cổng 8001 khi cổng 8000 đang được sử dụng. Sau đó truy cập http://127.0.0.1:8001/.

.\.venv\Scripts\python.exe manage.py runserver 8001