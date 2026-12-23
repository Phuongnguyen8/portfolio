# QBooking · Nền tảng đặt lịch nghệ sĩ

[← Portfolio](README.md) · [ADA Suite](ada-suite.md) · [FB Automation](fb-automation.md) · **QBooking**

**12/2025 – 05/2026** · Business Analyst · App di động & web quản trị

Nền tảng trung gian kết nối khách hàng với nghệ sĩ (ca sĩ, DJ, MC), gồm ứng dụng di động Flutter và trang quản trị web.

Đây là dự án tôi làm việc trực tiếp với khách hàng: nghe nhu cầu, xác định phạm vi, chuyển thành yêu cầu nghiệp vụ và dựng prototype trên Figma để trực quan hóa luồng.

| 7 | 3 | 4 | 2 |
|:---:|:---:|:---:|:---:|
| module đặc tả | loại đặt show: lẻ,<br>combo, yêu cầu riêng | nhóm người dùng chính | nền tảng: app di động<br>và web quản trị |

## Luồng đặt show chính

Hai bước tô đỏ là lúc nghệ sĩ báo giá và khách chốt đơn bằng đặt cọc.

```mermaid
flowchart LR
    A["Chọn nghệ sĩ<br/>một hoặc nhiều"] --> B["Điền thông tin show<br/>địa điểm, ngày giờ, sự kiện"]
    B --> C["Nghệ sĩ báo giá<br/>trọn gói"]
    C --> D["Xác nhận & đặt cọc"]
    D --> E["Giữ lịch"]
    E --> F["Diễn show"]
    F --> G["Đánh giá 2 chiều"]
    style C fill:#c8371e,color:#fff,stroke:#c8371e
    style D fill:#c8371e,color:#fff,stroke:#c8371e
```

## Việc tôi làm

1. Trực tiếp trao đổi với khách hàng để khai thác và làm rõ yêu cầu.
2. Phân tích quy trình hiện tại (As-is) và đề xuất quy trình tương lai (To-be) cho nghiệp vụ quản lý nghệ sĩ.
3. Đặc tả yêu cầu cho 7 module: Đăng nhập, Tìm kiếm, Đặt lịch, Báo giá, Thanh toán, Chat và Thông báo.
4. Tự thiết kế prototype giao diện trên **Figma** để trực quan hóa luồng nghiệp vụ.
5. Rà soát tài liệu đặc tả và giao diện Admin, phát hiện các điểm thiếu hoặc chưa nhất quán trong yêu cầu.

## Ba loại đặt show

| Loại | Cách hoạt động |
|---|---|
| Đặt lẻ | Khách đặt một nghệ sĩ. |
| Combo | Đặt nhiều nghệ sĩ cùng lúc (DJ, ca sĩ, MC). Combo có thành viên bắt buộc; nếu thành viên bắt buộc từ chối thì cả combo không thành công. |
| Yêu cầu riêng | Khách muốn nghệ sĩ chưa có trên hệ thống thì gửi yêu cầu, quản trị viên liên hệ nghệ sĩ thay khách. |

## Các bên tham gia

| Nhóm | Nền tảng | Vai trò chính |
|---|---|---|
| Khách hàng | App di động | Tìm và chọn nghệ sĩ, đặt show, thanh toán, đánh giá. |
| Nghệ sĩ | App di động | Đăng ký hồ sơ, báo giá, nhận hoặc từ chối show, quản lý lịch và doanh thu. |
| Công ty quản lý | App di động | Quản lý nhiều nghệ sĩ, điều phối và thao tác thay nghệ sĩ. |
| Quản trị viên | Web quản trị | Duyệt, quản trị, cấu hình và chăm sóc người dùng. |

`Requirement Elicitation` `As-is / To-be` `Figma prototype` `Đặc tả module` `Review`
