# Tài liệu kiểm thử module Login

Repository này lưu trữ tài liệu yêu cầu và tài liệu kiểm thử cho module đăng nhập của hệ thống **Perfex CRM | Anh Tester Demo**.

Mục tiêu chính của repository là:

- Ghi nhận yêu cầu chức năng và quy tắc nghiệp vụ của màn hình đăng nhập.
- Mô tả các luồng đăng nhập thành công, đăng nhập thất bại và quên mật khẩu.
- Làm cơ sở để xây dựng, rà soát và thực thi test case.
- Lưu các tài liệu khảo sát và ghi chú phục vụ quá trình kiểm thử.

## Phạm vi

Nội dung hiện tại tập trung vào:

- Màn hình đăng nhập quản trị.
- Kiểm tra email và mật khẩu bắt buộc.
- Xác thực thông tin đăng nhập.
- Tùy chọn `Remember me`.
- Điều hướng sau khi đăng nhập thành công.
- Xử lý đăng nhập thất bại.
- Luồng `Forgot Password`.
- Kiểm soát truy cập khi người dùng đã có phiên hợp lệ.

Repository hiện là **kho tài liệu**, chưa chứa mã nguồn ứng dụng hoặc quy trình build/chạy tự động.

## Cấu trúc repository

```text
course-ai-huydx/
├── Doc/
│   ├── SRS_Login_Module.md   # Đặc tả yêu cầu phần mềm cho module Login
│   ├── TESTCASE.txt          # Ghi chú/test case ở dạng văn bản
│   └── Trucquan.txt          # Tệp ghi chú trực quan (hiện đang trống)
├── Reqs/                     # Tài liệu yêu cầu làm việc cục bộ, không được Git theo dõi
├── .env                      # Biến môi trường cục bộ, không được Git theo dõi
├── .gitignore                # Danh sách tệp và thư mục Git bỏ qua
├── LICENSE                   # Giấy phép của repository
├── SRS_Login_Module.md       # Tệp SRS tại thư mục gốc (hiện đang trống)
└── test.md                   # Tệp thử nghiệm cục bộ
```

## Tài liệu chính

### `Doc/SRS_Login_Module.md`

Đây là tài liệu đặc tả chính, bao gồm:

- Mục đích và phạm vi của module.
- Tác nhân và các hệ thống liên quan.
- Thành phần giao diện Login và Forgot Password.
- Quy tắc nghiệp vụ.
- Yêu cầu chức năng và tiêu chí nghiệm thu.
- Các yêu cầu liên quan đến phiên đăng nhập và bảo mật.

### `Doc/TESTCASE.txt`

Tệp ghi chú bước kiểm thử ban đầu. Nội dung có thể được mở rộng thành các test case có cấu trúc, gồm điều kiện tiên quyết, dữ liệu kiểm thử, các bước thực hiện và kết quả mong đợi.

## Cách sử dụng

1. Đọc `Doc/SRS_Login_Module.md` để nắm phạm vi và yêu cầu nghiệp vụ.
2. Dựa trên từng yêu cầu chức năng và tiêu chí nghiệm thu để xây dựng test case.
3. Lưu tài liệu chính thức trong `Doc/` và cập nhật README khi cấu trúc repository thay đổi.
4. Kiểm tra thay đổi bằng Git trước khi commit:

   ```bash
   git status
   git diff
   ```

## Lưu ý bảo mật

- Không commit tệp `.env` hoặc thông tin đăng nhập thật.
- Không đưa mật khẩu, token, cookie phiên hoặc dữ liệu nhạy cảm vào tài liệu kiểm thử.
- Chỉ sử dụng tài khoản và dữ liệu được cấp phép trên môi trường demo/test.

## Trạng thái hiện tại

- Tài liệu SRS chính đã có trong `Doc/SRS_Login_Module.md`.
- Test case hiện mới ở mức ghi chú ban đầu.
- Chưa có mã nguồn ứng dụng, framework kiểm thử hoặc lệnh chạy tự động.

