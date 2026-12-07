# OPPO Experience & Service Store Bạc Liêu — Dashboard Quản Lý Bán Hàng & Dịch Vụ

Bảng điều khiển quản trị bán hàng, chỉ tiêu KPI, dịch vụ GCSM, tồn kho và đối soát đơn hàng cho **OPPO Bạc Liêu** (xây dựng trên giao diện **Hope UI** kết hợp **ApexCharts**).

---

## 1. Các khu vực chức năng (6 Tab)

1. **Tổng quan điều hành**
   - 3 thẻ KPI chủ chốt: *Tổng điểm hoàn thành*, *Điểm bán điện thoại*, *Doanh thu ghi nhận*.
   - 4 biểu đồ xu hướng nhanh (*Tổng điểm*, *Doanh thu*, *Đơn Center SO*, *Đơn Dịch vụ GCSM*) và 3 biểu đồ **ApexCharts** (*Chỉ tiêu vs Thực đạt*, *Cơ cấu điểm*, *Xu hướng theo ngày*).
   - Bảng *Sản phẩm bán chạy*, *Bảng tổng hợp KPI nhóm hàng*, *Cảnh báo quản lý*, *Tồn kho (>60 ngày)* và *Nhận xét & kế hoạch điều hành*.
2. **Phân tích bán hàng**
   - Lọc theo khoảng ngày (`Từ ngày` – `Đến ngày`) và `Nhân viên`.
   - Bảng hiệu suất nhân viên (*Center SO + GCSM SO*), sản phẩm/dịch vụ bán chạy, đánh giá & kế hoạch hành động, thống kê dịch vụ GCSM.
3. **Đối soát đơn hàng**
   - Tra cứu chi tiết từng giao dịch theo *Nguồn đơn* (*Center SO* / *GCSM SO*), *Nhóm hàng* và ô tìm kiếm mã đơn / sản phẩm / nhân viên.
4. **Tiện ích khuyến mãi**
   - Tra cứu chương trình khuyến mãi *Tổng hợp T12* và *Điện thoại T12*, lọc theo nhóm hàng và điều kiện mua kèm.
5. **Quản lý dữ liệu**
   - Điều chỉnh chỉ tiêu (`Target`) theo từng tháng, lưu hoặc khôi phục gốc.
   - Tải lên riêng biệt 2 file nguồn **Center SO** và **GCSM SO** (`.xlsx`, `.xls`, `.csv`).
   - Xuất báo cáo ngày (Zalo) theo ngày chọn và xuất file Excel tổng hợp.
   - Theo dõi trạng thái đồng bộ **Supabase** và khôi phục dữ liệu mặc định.
6. **Hướng dẫn sử dụng**
   - Tóm tắt quy trình thao tác hàng ngày và các quy tắc dữ liệu ngay trên giao diện.

---

## 2. Tiện ích trên thanh điều hướng & Giao diện

- **Đa ngôn ngữ (VI / EN / ZH)**: Hỗ trợ chuyển đổi giữa *Tiếng Việt*, *English* và *中文* ở góc trên bên phải; mặc định luôn tải trang ở chế độ **100% Tiếng Việt (`vi`)**.
- **Chế độ đăng nhập & Hồ sơ người dùng**: Nút chọn chế độ đăng nhập (*Quản lý*, *Bán hàng*, *Dịch vụ*, *Khách*) ngay bên trái avatar tròn, kèm menu *Hồ sơ người dùng* và *Đăng xuất* (lưu trạng thái trong `localStorage`).
- **Tùy chỉnh giao diện**: Nút cài đặt (biểu tượng bánh răng cạnh phải) cho phép đổi chế độ *Sáng / Tối / Tự động* và màu chủ đạo.
- **Tìm kiếm nhanh**: Ô tìm kiếm trên thanh trên cùng tự động lọc và chuyển sang tab *Đối soát đơn hàng*.

---

## 3. Quy tắc dữ liệu & Đồng bộ

- **Center SO**: Chỉ tính các đơn xuất bán có trạng thái *Hiệu lực*.
- **GCSM SO**: Chỉ tính các đơn có trạng thái `Completed`; điểm được tính theo bảng quy tắc `Rule.csv`.
- **Upload độc lập**: Upload Center SO chỉ thay thế dữ liệu Center SO; upload GCSM SO chỉ thay thế dữ liệu GCSM SO, không ghi đè chéo nguồn còn lại.
- **Bộ lọc nhân viên**: Chỉ áp dụng cho các bảng phân tích chi tiết ở tab *Phân tích bán hàng*, không làm thay đổi KPI tổng của cửa hàng.
- **Tồn kho**: Đọc từ `Tồn kho Center.csv` và `Tồn kho trên 60 day.csv`.
- **Đồng bộ công khai (Supabase)**: Lưu trạng thái dùng chung tại bảng `dashboard_state` (`id = 'main'`) và tự động cập nhật realtime giữa các trình duyệt đang mở.

---

## 4. Cấu trúc thư mục

```text
oppo-services-dashboard/
├── index.html                  # Giao diện chính Hope UI + 6 tab chức năng + i18n + Login/Profile
├── assets/                     # CSS, JS, hình ảnh giao diện Hope UI v5.0.0
├── oppo-assets/                # Logic nghiệp vụ (app.js, management.js, supabase-sync.js, promotions.js, ...)
├── data/                       # Dữ liệu mặc định & dữ liệu khuyến mãi (default-data.js, promotions-*.js)
├── Rule.csv                    # Quy tắc tính điểm dịch vụ GCSM
├── Tồn kho Center.csv          # Dữ liệu tồn kho Center
├── Tồn kho trên 60 day.csv     # Danh sách tồn kho trên 60 ngày
└── README.md                   # Tài liệu hướng dẫn dự án
```

---

## 5. Cách chạy cục bộ

Mở thư mục dự án bằng một HTTP server tĩnh (tránh mở trực tiếp qua `file://` để `fetch()` đọc được các file `.csv`), ví dụ bằng PowerShell, Python hoặc VS Code Live Server, sau đó truy cập:

```text
https://lamvanchi.github.io/OppoBacLieu/
```

---

Bản quyền • Oppo Bạc Liêu
