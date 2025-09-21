# 🧹 Desktop Cleaner

Script Python tự động dọn dẹp desktop theo loại file, giúp desktop luôn sạch sẽ và có tổ chức.

## ✨ Tính năng

- **Tự động phân loại file**: Gom file theo extension (Images, Documents, Videos, Audio, Archives, Code, Executables, Others)
- **Tạo thư mục tự động**: Tự động tạo các thư mục phân loại nếu chưa tồn tại
- **Xử lý file trùng tên**: Tự động thêm timestamp khi file đích đã tồn tại
- **Chế độ preview**: Xem trước file sẽ được dọn dẹp
- **Chế độ thử nghiệm**: Chạy thử không di chuyển file thật
- **Ghi log chi tiết**: Theo dõi quá trình dọn dẹp
- **Thống kê kết quả**: Hiển thị số file đã xử lý

## 🚀 Cài đặt

### Yêu cầu hệ thống
- Python 3.6 trở lên
- Windows (script được tối ưu cho Windows)

### Cài đặt
1. Clone hoặc tải project về máy
2. Mở terminal/command prompt tại thư mục project
3. Không cần cài đặt package nào thêm (sử dụng thư viện chuẩn Python)

```bash
# Kiểm tra Python version
python --version

# Chạy script
python desktop_cleaner.py
```

## 📖 Hướng dẫn sử dụng

### Chạy script
```bash
python desktop_cleaner.py
```

### Menu chính
Script sẽ hiển thị menu với các tùy chọn:

1. **Xem preview**: Hiển thị danh sách file sẽ được dọn dẹp theo từng loại
2. **Chạy thử nghiệm**: Chạy thử không di chuyển file thật, chỉ hiển thị kết quả
3. **Thực hiện dọn dẹp**: Thực hiện dọn dẹp thật
4. **Thoát**: Thoát chương trình

### Cấu trúc thư mục sau khi dọn dẹp

```
Desktop/
├── Images/          # .jpg, .png, .gif, .svg, etc.
├── Documents/       # .pdf, .doc, .txt, .xlsx, etc.
├── Videos/          # .mp4, .avi, .mkv, .mov, etc.
├── Audio/           # .mp3, .wav, .flac, .aac, etc.
├── Archives/        # .zip, .rar, .7z, .tar, etc.
├── Code/            # .py, .js, .html, .css, etc.
├── Executables/     # .exe, .msi, .deb, .app, etc.
└── Others/          # File không thuộc loại nào
```

## 🔧 Tùy chỉnh

### Thay đổi đường dẫn desktop
```python
# Trong file desktop_cleaner.py, dòng 25
cleaner = DesktopCleaner("C:\\Users\\YourUsername\\Desktop")
```

### Thêm loại file mới
Chỉnh sửa dictionary `file_categories` trong class `DesktopCleaner`:

```python
self.file_categories = {
    'Images': ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.tiff', '.svg', '.ico', '.webp'],
    'Documents': ['.pdf', '.doc', '.docx', '.txt', '.rtf', '.odt', '.xls', '.xlsx', '.ppt', '.pptx'],
    'Videos': ['.mp4', '.avi', '.mkv', '.mov', '.wmv', '.flv', '.webm', '.m4v'],
    'Audio': ['.mp3', '.wav', '.flac', '.aac', '.ogg', '.wma', '.m4a'],
    'Archives': ['.zip', '.rar', '.7z', '.tar', '.gz', '.bz2'],
    'Code': ['.py', '.js', '.html', '.css', '.java', '.cpp', '.c', '.php', '.rb', '.go'],
    'Executables': ['.exe', '.msi', '.deb', '.rpm', '.dmg', '.app'],
    'YourCategory': ['.your_extension'],  # Thêm loại mới
    'Others': []
}
```

## 📝 Log và thống kê

### File log
Script tự động tạo file `desktop_cleaner.log` để ghi lại:
- Thời gian chạy
- File đã di chuyển
- Lỗi (nếu có)
- Thống kê chi tiết

### Thống kê hiển thị
- Tổng số file
- Số file đã di chuyển thành công
- Số file bỏ qua (do lỗi)
- Số thư mục đã tạo

## ⚠️ Lưu ý quan trọng

1. **Backup**: Nên backup desktop trước khi chạy lần đầu
2. **File trùng tên**: Script tự động thêm timestamp để tránh ghi đè
3. **File hệ thống**: Script chỉ xử lý file thông thường, không động vào file hệ thống
4. **Thư mục**: Script không di chuyển thư mục, chỉ xử lý file

## 🐛 Xử lý lỗi

### Lỗi thường gặp

1. **Permission denied**
   - Chạy Command Prompt với quyền Administrator
   - Kiểm tra file đang được sử dụng bởi ứng dụng khác

2. **Desktop path không tồn tại**
   - Kiểm tra đường dẫn desktop trong script
   - Đảm bảo user có quyền truy cập

3. **File đang được sử dụng**
   - Đóng tất cả ứng dụng đang mở file trên desktop
   - Thử lại sau vài giây

## 📞 Hỗ trợ

Nếu gặp vấn đề, hãy kiểm tra:
1. File log `desktop_cleaner.log`
2. Đảm bảo Python version >= 3.6
3. Kiểm tra quyền truy cập thư mục desktop

## 📄 License

MIT License - Sử dụng tự do cho mục đích cá nhân và thương mại.

---

**Chúc bạn có desktop sạch sẽ và có tổ chức! 🎉**
# Python_Cleaner_App
