# ADA Suite · Phân hệ Mua hàng

[← Portfolio](README.md) · **ADA Suite** · [FB Automation](fb-automation.md) · [QBooking](qbooking.md)

**10/2026 – nay** · Business Analyst · Hệ thống ERP

ADA Suite là hệ thống ERP cho doanh nghiệp sản xuất, gồm các phân hệ Sản xuất (BOM, MRP, Lệnh sản xuất), Nhân sự – Tiền lương, Mua hàng, Kho và CRM. Tôi phụ trách phân tích và đặc tả phân hệ **Mua hàng**: hai nhóm chức năng **Yêu cầu mua hàng (YCMH)** và **Đơn đặt hàng (PO)**.

Mục tiêu nghiệp vụ: mọi PO đều truy được về nhu cầu gốc, không tạo PO vượt số lượng đã duyệt, và kết quả nhận hàng được chuyển tiếp thành phiếu nhập kho nháp và bản nháp hóa đơn.

| 22 | 106 | 7 | 6 |
|:---:|:---:|:---:|:---:|
| chức năng đặc tả<br>(11 YCMH, 11 PO) | quy tắc nghiệp vụ<br>(59 YCMH, 47 PO) | vai trò người dùng | trạng thái trong<br>vòng đời YCMH |

## Luồng chứng từ mua hàng

Phần tô đỏ là phạm vi tôi đặc tả.

```mermaid
flowchart LR
    A["Nhu cầu<br/>MRP / thủ công"] --> B["Yêu cầu mua hàng"]
    B -->|duyệt| C["Đơn đặt hàng (PO)"]
    C -->|giao| D["Nhận hàng<br/>QC kiểm tra"]
    D --> E["Phiếu nhập kho<br/>Kho"]
    E --> F["Bản nháp hóa đơn<br/>Kế toán AP"]
    style B fill:#c8371e,color:#fff,stroke:#c8371e
    style C fill:#c8371e,color:#fff,stroke:#c8371e
```

## Việc tôi làm

1. Xác định phạm vi, vai trò người dùng và ranh giới trách nhiệm với các phân hệ MRP, Sản xuất, Danh mục vật tư, Kho, QC và Kế toán.
2. Đặc tả 22 chức năng theo cùng một khung: mục tiêu, logic nghiệp vụ, luồng xử lý chính, luồng ngoại lệ và đặc tả dữ liệu.
3. Xây dựng 106 quy tắc nghiệp vụ, chia theo nhóm: khởi tạo dữ liệu, tích hợp MRP, phê duyệt, chuyển đổi sang PO, nhận hàng và phiếu nhập kho, hóa đơn, trạng thái, kiểm soát và kiểm toán.
4. Thiết kế vòng đời trạng thái và ma trận phân quyền theo vai trò, tách riêng quyền tạo, sửa, gửi, phê duyệt, xác nhận nhận hàng và tạo chứng từ.
5. Đặc tả các tình huống khó: gộp nhiều YCMH vào một PO, một YCMH tạo nhiều PO, chuyển đổi từng phần, nhận hàng một phần, hủy YCMH khi đã có PO.

## Điểm thiết kế đáng chú ý

- Trạng thái PO được tách thành **ba nhóm quản lý độc lập** thay vì dồn vào một trường: vòng đời PO (Nháp, Đã gửi NCC…), tiến độ nhận hàng (Chưa nhận, Nhận một phần, Đã nhận đủ) và trạng thái khởi tạo hóa đơn. Kho và Kế toán đọc đúng tình trạng của cùng một đơn mà không chặn lẫn nhau.
- Ranh giới phân hệ được ghi rõ: PO quản lý đơn mua và tiến độ nhận hàng; Kho quản lý phiếu nhập và tồn kho chính thức; QC quản lý kết quả kiểm định; Kế toán xử lý hóa đơn.
- Khi gộp nhiều YCMH vào một PO, hệ thống lưu quan hệ giữa từng dòng PO và dòng YCMH nguồn, nên vẫn truy được nhu cầu gốc từ MRP hay lệnh sản xuất.

`SRS` `Business Rules` `State lifecycle` `Ma trận phân quyền` `Đặc tả dữ liệu` `Luồng ngoại lệ`

## Vòng đời yêu cầu mua hàng

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Nhap
    Nhap --> ChoDuyet: gửi duyệt
    ChoDuyet --> DaDuyet: phê duyệt
    ChoDuyet --> TuChoi: từ chối
    DaDuyet --> DaTaoPO: chuyển PO (toàn bộ hoặc từng phần)
    DaDuyet --> DaHuy: hủy
    Nhap: Nháp
    ChoDuyet: Chờ duyệt
    DaDuyet: Đã duyệt
    TuChoi: Từ chối
    DaTaoPO: Đã tạo PO
    DaHuy: Đã hủy
```

YCMH đã duyệt có thể chuyển thành PO toàn bộ hoặc từng phần. Hủy YCMH không tự động hủy PO đã tạo.

## 22 chức năng đã đặc tả

| # | Yêu cầu mua hàng (YCMH) | Đơn đặt hàng (PO) |
|---|---|---|
| 01 | Danh sách YCMH | Danh sách và tra cứu PO |
| 02 | Tạo YCMH thủ công | Xem chi tiết đơn đặt hàng |
| 03 | Tiếp nhận YCMH từ MRP | Tạo PO thủ công |
| 04 | Xem chi tiết YCMH | Tạo PO từ YCMH |
| 05 | Chỉnh sửa YCMH | Quản lý dòng hàng và giá trị PO |
| 06 | Phê duyệt YCMH | Quản lý trạng thái và phát hành PO |
| 07 | Từ chối YCMH | Xác nhận nhận hàng |
| 08 | Hủy YCMH | Tạo phiếu nhập kho |
| 09 | Chuyển đổi YCMH thành PO | Khởi tạo bản nháp hóa đơn mua |
| 10 | Theo dõi PO liên kết | Truy vết chứng từ liên quan |
| 11 | Lịch sử xử lý | Lịch sử và xử lý ngoại lệ |

## Vai trò và trách nhiệm

| Vai trò | Trách nhiệm trong phân hệ Mua hàng |
|---|---|
| Người yêu cầu mua hàng | Tạo YCMH thủ công, nhập vật tư, số lượng, ngày cần hàng, lý do; trình duyệt và theo dõi kết quả. |
| Người phê duyệt | Kiểm tra tính hợp lý và nguồn nhu cầu gốc; phê duyệt hoặc từ chối YCMH, PO khi quy trình yêu cầu. |
| Nhân viên mua hàng | Chọn YCMH đã duyệt để tạo PO, chọn nhà cung cấp, quản lý dòng hàng, phát hành PO, theo dõi giao hàng. |
| Nhân viên kho | Xác nhận nhận hàng, ghi số lượng thực nhận, kho nhận thực tế; tạo phiếu nhập kho nháp. |
| Nhân viên QC | Kiểm tra thông tin nhận hàng, ghi nhận hoặc tham chiếu kết quả QC. |
| Kế toán AP | Tiếp nhận bản nháp hóa đơn mua tại phân hệ Kế toán. |
| Quản trị hệ thống | Quản lý quyền, cấu hình; tra cứu lịch sử thao tác, hỗ trợ xử lý lỗi tích hợp. |
