# Phần Mềm Quản Lý Cửa Hàng Sữa Vinamilk (ASP.NET Core MVC)

Đồ án học phần **Lập trình .NET** — Trường Đại học Điện lực (Khoa Điện toán và Công nghệ số Năng lượng / Công nghệ Phần mềm).

- **Nhóm sinh viên thực hiện:** Nguyễn Thừa Khánh, Vũ Đức Dương, Đinh Văn Quang (Lớp D19CNPM5)
- **Giảng viên hướng dẫn:** ThS. Cấn Đức Hiệp
- **Công nghệ:** ASP.NET Core 8.0 MVC, Entity Framework Core 8.0 (Code-First), Microsoft SQL Server, Bootstrap 5, Chart.js.

---

## 1. Tính năng nổi bật

1. **Đăng nhập & Phân quyền 3 vai trò (`Admin`, `BanHang`, `Kho`):**
   - Mã hóa mật khẩu một chiều bằng thuật toán **SHA-256**.
   - Quản lý phiên làm việc bằng Session, bảo vệ phân hệ qua `AdminBaseController` và `UserBaseController`.
   - Đổi mật khẩu và khóa/mở khóa tài khoản nhân viên (xóa mềm, giữ toàn vẹn lịch sử giao dịch).
2. **Quản lý danh mục sữa & Nhà cung cấp:**
   - Quản lý Nhóm sản phẩm (`LoaiSanPham`), Sản phẩm sữa (`SanPham`), Tổng kho/Nhà cung cấp (`NhaCungCap`).
   - Tự động tổng hợp tồn kho thực tế của từng sản phẩm từ các lô còn hạn sử dụng.
3. **Quản lý nhập kho & Lô hạn sử dụng (Lot/Date):**
   - Lập phiếu nhập nhiều dòng mặt hàng kèm Số lô NSX, Ngày sản xuất, Hạn sử dụng, Số lượng và Đơn giá nhập.
   - Ràng buộc kiểm tra tự động: `HanSuDung > NgaySanXuat` và **chặn nhập lô cận hạn dưới 30 ngày**.
   - Bọc trong giao dịch **Database Transaction** bảo toàn dữ liệu.
4. **Bán hàng POS xuất kho tự động theo nguyên tắc FEFO & Tích điểm:**
   - **FEFO (First Expired, First Out):** Tự động ưu tiên trừ tồn kho ở lô còn hạn sử dụng gần nhất trước; tự động chia trừ qua nhiều lô nếu lô đầu không đủ.
   - Tra cứu khách hàng theo SĐT, đổi điểm giảm giá (1 điểm = 1.000đ) và tự động cộng điểm thưởng sau thanh toán (10.000đ = 1 điểm).
   - Hỗ trợ **xem & in hóa đơn thanh toán** trực tiếp (`window.print()`).
5. **Báo cáo thống kê & Cảnh báo cận date:**
   - Dashboard tổng quan 4 chỉ số KPI (Doanh thu hôm nay, Số hóa đơn, Mã sản phẩm, Lô cận hạn) và danh sách hóa đơn gần nhất.
   - Biểu đồ cột thống kê doanh thu theo nhóm sữa bằng **Chart.js** và Top sản phẩm bán chạy.
   - Cảnh báo tự động các lô sắp hết hạn: **mức đỏ (≤ 10 ngày)** và **mức vàng (≤ 30 ngày)**.

---

## 2. Cấu trúc thư mục dự án

```text
ProjectLapTrinh.Net/
├── Database/
│   └── QLCuaHangSuaVinamilk.sql        # Kịch bản T-SQL 11 bảng, SP FEFO, SP Cảnh báo & Trigger
├── WebAppVinamilk.sln                  # File Solution mở bằng Visual Studio 2022
├── WebAppVinamilk/
│   ├── Areas/
│   │   ├── Admin/                      # Phân hệ Quản lý (Quyen = "Admin")
│   │   │   ├── Controllers/            # Dashboard, SanPham, LoaiSanPham, NhaCungCap, NhapKho, NhanVien, TaiKhoan, Report
│   │   │   └── Views/
│   │   └── User/                       # Phân hệ Nhân viên (Quyen = "BanHang" | "Kho")
│   │       ├── Controllers/            # Home, BanHang (POS FEFO), KhachHang, Kho
│   │       └── Views/
│   ├── Controllers/                    # AccountController (Login/Logout/ChangePassword), HomeController
│   ├── Data/
│   │   └── ApplicationDbContext.cs     # Cấu hình 11 bảng 3NF + Seed dữ liệu mẫu Vinamilk
│   ├── Models/                         # 11 Entity + thư mục ViewModels
│   ├── Services/                       # AuthService, NhapKhoService, BanHangService, ThongKeService
│   ├── Views/                          # Màn hình Login, Đổi mật khẩu, Layout dùng chung
│   ├── wwwroot/                        # CSS, JS giao diện phẳng Vinamilk
│   ├── appsettings.json                # Chuỗi kết nối SQL Server
│   └── Program.cs
└── README.md
```

---

## 3. Cơ sở dữ liệu (11 bảng chuẩn 3NF)

1. `LoaiSanPham` — Nhóm sữa (Sữa tươi, Sữa bột, Sữa chua, Sữa thực vật, Sữa đặc...)
2. `SanPham` — Danh mục sản phẩm sữa Vinamilk
3. `NhaCungCap` — Tổng kho / Nhà phân phối Vinamilk
4. `LoHang` — Chi tiết từng lô NSX, ngày sản xuất, hạn sử dụng, số lượng tồn
5. `NhanVien` — Hồ sơ nhân sự cửa hàng
6. `TaiKhoan` — Tài khoản đăng nhập (SHA-256) và phân quyền
7. `KhachHang` — Khách hàng thành viên tích điểm
8. `PhieuNhap` — Phiếu nhập kho
9. `ChiTietPhieuNhap` — Chi tiết lô nhập (khóa chính kết hợp `MaPN, MaLo`)
10. `HoaDon` — Hóa đơn bán hàng
11. `ChiTietHoaDon` — Chi tiết lô xuất theo FEFO (khóa chính kết hợp `MaHD, MaLo`)

---

## 4. Hướng dẫn cài đặt và chạy trên Visual Studio 2022

### Yêu cầu môi trường
- **Visual Studio 2022** (đã chọn workload *ASP.NET and web development*)
- **.NET 8.0 SDK**
- **Microsoft SQL Server 2019 / 2022** (hoặc SQL Server Express / LocalDB) và **SSMS**

### Các bước chạy dự án
1. **Giải nén** mã nguồn và mở file **`WebAppVinamilk.sln`** bằng Visual Studio 2022.
2. **Cấu hình chuỗi kết nối SQL Server:** Mở file `WebAppVinamilk/appsettings.json` và sửa `Server=.` cho khớp tên SQL Server trên máy bạn:
   - Nếu dùng bản mặc định: `"Server=.;Database=QLCuaHangSuaVinamilk;Trusted_Connection=True;TrustServerCertificate=True;"`
   - Nếu dùng SQL Express: `"Server=.\SQLEXPRESS;Database=QLCuaHangSuaVinamilk;Trusted_Connection=True;TrustServerCertificate=True;"`
   - Nếu dùng Visual Studio LocalDB: `"Server=(localdb)\mssqllocaldb;Database=QLCuaHangSuaVinamilk;Trusted_Connection=True;TrustServerCertificate=True;"`
3. **Khởi tạo Cơ sở dữ liệu (chọn 1 trong 2 cách):**
   - **Cách 1 (Tự động — Khuyên dùng):** Nhấn **F5** chạy dự án ngay! Hệ thống đã cấu hình `db.Database.EnsureCreated()` trong `Program.cs` để tự tạo CSDL `QLCuaHangSuaVinamilk`, toàn bộ 11 bảng và dữ liệu mẫu Vinamilk.
   - **Cách 2 (Dùng Migrations):** Mở *Tools → NuGet Package Manager → Package Manager Console*, chạy:
     ```powershell
     Add-Migration InitialCreate
     Update-Database
     ```
   - *(Tùy chọn)* Mở file `Database/QLCuaHangSuaVinamilk.sql` trong SSMS để tạo thêm 2 Stored Procedures (`SP_LayLoHangFEFO`, `SP_CanhBaoLoCanHan`) phục vụ trình bày báo cáo.
4. Nhấn **F5** (hoặc chạy `dotnet run --project WebAppVinamilk`) và mở trình duyệt tại `https://localhost:7150` hoặc `http://localhost:5150`.

---

## 5. Tài khoản đăng nhập mặc định (Seed Data)

Tất cả tài khoản mẫu đều có mật khẩu mặc định là **`123456`** (đã băm SHA-256 trong CSDL):

| Vai trò | Tên đăng nhập | Mật khẩu | Phân hệ điều hướng |
| :--- | :--- | :--- | :--- |
| **Quản lý (Admin)** | `admin` | `123456` | `/Admin/Dashboard` (Toàn quyền hệ thống) |
| **Nhân viên Bán hàng** | `banhang` | `123456` | `/User/BanHang` (Bán hàng POS FEFO, Khách hàng) |
| **Nhân viên Kho** | `kho` | `123456` | `/User/Kho` (Nhập kho, Quản lý lô & HSD) |

---

## 6. Kịch bản kiểm thử nhanh (12 Test Cases theo Báo cáo)

- **TC01–TC03:** Đăng nhập `admin`, thử sai mật khẩu, thử `banhang` truy cập `/Admin/NhanVien` (bị chặn).
- **TC04–TC05:** Vào *Sản phẩm sữa*, thêm sản phẩm hợp lệ và thử nhập `GiaBan <= 0` (báo lỗi).
- **TC06–TC07:** Vào *Nhập kho*, nhập lô HSD còn 6 tháng (thành công), nhập lô HSD còn 10 ngày (bị chặn < 30 ngày).
- **TC08–TC10:** Vào *Bán hàng POS*, bán `SP001` (đã seed sẵn 2 lô HSD khác nhau — kiểm tra lô HSD sớm hơn bị trừ trước), nhập số lượng lớn hơn tổng tồn (báo lỗi), nhập SĐT khách `0912345678` thanh toán đơn 550.000đ (cộng 55 điểm).
- **TC11–TC12:** Vào *Thống kê & Cận date*, kiểm tra biểu đồ doanh thu theo nhóm sữa và lô sữa chua cận hạn ≤ 10 ngày được tô đỏ ở đầu bảng.

---

## 7. Hướng dẫn đẩy dự án lên GitHub

Mở Terminal (PowerShell hoặc Git Bash) ngay tại thư mục gốc chứa file `WebAppVinamilk.sln` và chạy lần lượt các lệnh sau:

```bash
git init
git add .
git commit -m "Initial commit: Phan mem quan ly cua hang sua Vinamilk ASP.NET Core MVC"
git branch -M main
git remote add origin https://github.com/khanh2k6bn-code/ProjectLapTrinh.Net.git
git push -u origin main
```

*(Nếu kho GitHub của bạn đã có sẵn file README hoặc commit ban đầu, hãy chạy `git pull origin main --allow-unrelated-histories` trước khi `git push -u origin main`.)*
