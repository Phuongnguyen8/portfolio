# FB Automation

[← Portfolio](README.md) · [ADA Suite](ada-suite.md) · **FB Automation** · [QBooking](qbooking.md)

**04/2026 – 09/2026** · Business Analyst · Phần mềm desktop

Phần mềm desktop giúp doanh nghiệp tự động hóa marketing trên Facebook: quản lý tài khoản và Fanpage hàng loạt, đăng bài, seeding, chat Page và quét dữ liệu nhóm, Page, profile để tìm khách hàng tiềm năng.

Tôi đặc tả yêu cầu cho toàn bộ 13 module, rồi đi tiếp sang kiểm thử, tài liệu hướng dẫn và hỗ trợ người dùng khi phần mềm vận hành.

| 13 | 8 | 5 |
|:---:|:---:|:---:|
| module chức năng đặc tả | phân hệ con quét dữ liệu | loại tài liệu: SRS, Use Case,<br>BPMN, Activity, Sequence |

## Từ yêu cầu đến người dùng

```mermaid
flowchart LR
    A["Đặc tả yêu cầu<br/>13 module"] --> B["Tài liệu & sơ đồ<br/>SRS · UC · BPMN"]
    B --> C["Test Case<br/>từ yêu cầu nghiệp vụ"]
    C --> D["Kiểm thử tự động<br/>Playwright"]
    D --> E["Hướng dẫn sử dụng"]
    E --> F["Hỗ trợ người dùng<br/>vận hành phần mềm"]
    style A fill:#c8371e,color:#fff,stroke:#c8371e
    style D fill:#c8371e,color:#fff,stroke:#c8371e
```

## Bản đồ 13 module

```mermaid
flowchart TB
    FB["FB Automation · 13 module"]
    FB --> Q["Quản lý tài khoản & trang"]
    FB --> N["Nội dung & tương tác"]
    FB --> S["Quét dữ liệu · 8 phân hệ con"]
    Q --> Q1["Dashboard"] & Q2["Quản lý tài khoản Facebook"] & Q3["Tạo Page hàng loạt"] & Q4["Quản lý Fanpage"] & Q5["Chat Page"] & Q6["Bản quyền phần mềm"]
    N --> N1["Đăng bài & tương tác tự động"] & N2["Đăng bài, bình luận nhóm & Fanpage"] & N3["Seeding bài viết & Page"]
    S --> S1["Nhóm: thông tin · thành viên · bài viết"] & S2["Page: thông tin · followers · bài viết"] & S3["Tài khoản đã tương tác bài viết"] & S4["Thông tin profile cá nhân"]
    style S fill:#c8371e,color:#fff,stroke:#c8371e
```

## Việc tôi làm

1. Phân tích và đặc tả yêu cầu cho 13 module chức năng, từ quản lý tài khoản, Fanpage, đăng bài, seeding đến quét dữ liệu.
2. Viết bộ tài liệu SRS, Use Case, BPMN, Activity Diagram và Sequence Diagram.
3. Chuyển yêu cầu nghiệp vụ thành Test Case và thực hiện kiểm thử tự động bằng **Playwright**.
4. Soạn tài liệu hướng dẫn sử dụng và hỗ trợ người dùng vận hành phần mềm.

## Nhóm quét dữ liệu phục vụ gì

Tám phân hệ con quét thông tin nhóm, thành viên nhóm, bài viết nhóm, thông tin Page, followers, bài viết Page, tài khoản đã tương tác bài viết và profile cá nhân. Đầu ra là danh sách khách hàng tiềm năng phục vụ hoạt động tiếp thị và bán hàng.

`SRS` `Use Case` `BPMN` `Activity Diagram` `Sequence Diagram` `Test Case` `Playwright` `User guide`
