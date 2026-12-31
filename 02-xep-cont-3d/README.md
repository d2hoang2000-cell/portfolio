# Xếp Cont 3D (`XepCont-3D`)

Phần mềm lập kế hoạch xếp hàng 3D lên **Container, Xe tải, Sơ-mi moóc và Pallet** hoạt động **100% offline** trên Windows, thiết kế theo phong cách thao tác trực quan chuẩn CAD / SolidWorks.

---

## Tính năng chính

- **Quy trình thiết kế 2 cấp (Pallet → Container):**
  - Tạo nhiều tab **Pallet** với kích thước, chiều cao xếp tối đa, tải trọng và số lượng tùy biến (`mm`), tự động đồng bộ sang tab **Container (Assembly)**.
  - Hỗ trợ nhân đôi mẫu Pallet (`Duplicate`) ngay trên thanh tab dưới đáy.
- **Tương tác 3D chuẩn CAD / SolidWorks:**
  - `Chuột giữa`: Xoay góc nhìn 3D.
  - `Ctrl + Chuột giữa` hoặc `Chuột phải`: Di chuyển khung hình (Pan).
  - `Con lăn chuột`: Phóng to / thu nhỏ; `F`: Căn vừa khung hình (Fit).
  - **Quét chọn vùng (Marquee Box Selection):** Kéo chuột trái từ trái → phải (khung xanh dương) chọn các kiện lọt lòng; kéo từ phải → trái (khung xanh lá nét đứt) chọn các kiện chạm vùng; `Ctrl + Click` để chọn thêm.
- **Chỉnh sửa thủ công & Thao tác nhóm:**
  - Kéo thả trực tiếp hoặc nhấn `M` để di chuyển kiện / cụm kiện đang chọn (hỗ trợ bắt dính nam châm & kiểm tra va chạm).
  - Xoay 90° (`R` hoặc `Space` khi đang kéo; `Q`/`E` để nghiêng trục X/Z), `ESC` để hủy thao tác kéo.
  - Dịch chuyển tinh bằng phím mũi tên (`10 mm`), giữ `Shift + Mũi tên` (`50 mm`).
  - `P`: Tạo dãy Pattern 3D; `Ctrl+C` / `Ctrl+V`: Sao chép & dán; `Ctrl+Z` / `Ctrl+Y`: Hoàn tác / Làm lại; `Delete`: Xóa; `Dọn 3D`: Xóa nhanh mô hình 3D nhưng giữ nguyên danh sách hàng.
- **Nhập mô hình 3D thực tế:**
  - Hỗ trợ file `.glb`, `.gltf`, `.stl` xuất từ SolidWorks (nút tải hoặc kéo thả trực tiếp từ Windows vào vùng 3D), tự động lưu cục bộ.
- **Danh mục hàng hóa 2 cấp & Đồng bộ trực tiếp:**
  - Quản lý theo cây 2 cấp (`Dòng hàng / Nhóm` → `Model`) ở thanh bên phải.
  - Sửa kích thước `D / R / C (mm)` hoặc khối lượng trên cây bên trái sẽ cập nhật trực tiếp lên Danh mục và thay đổi kích thước tất cả kiện hàng tương ứng đang có trên 3D.
- **Thuật toán xếp tự động đa chiến lược:**
  - Tự động so sánh nhiều chiến lược sắp xếp (Thể tích, Diện tích đáy, Cạnh dài nhất) để tối ưu số lượng kiện và không gian.
  - Điều chỉnh **Khe hở xe nâng / chèn lót (`mm`)** sẽ tự động xếp lại 3D ngay lập tức.
- **Hiệu năng 3D tối ưu:**
  - Render theo nhu cầu (**on-demand**), tái sử dụng Geometry/Material dùng chung, cập nhật viền chọn không dựng lại toàn bộ lưới 3D.
- **Báo cáo & Dữ liệu:**
  - Nhập / Xuất danh sách hàng qua **Excel (`.xlsx`)**.
  - In **báo cáo PDF 2 cấp** (Tổng quan Container + chi tiết từng mẫu Pallet).

---

## Phím tắt nhanh

| Phím tắt | Chức năng |
| :--- | :--- |
| `F` | Căn vừa khung hình 3D (Zoom to Fit) |
| `M` | Di chuyển kiện / cụm kiện đang chọn |
| `R` | Xoay ngang 90° quanh trục Y |
| `Space` *(khi đang kéo)* | Xoay nhanh 90° quanh trục Y |
| `Q` / `E` *(khi đang kéo)* | Nghiêng 90° quanh trục X / Z |
| `Mũi tên` / `Shift + Mũi tên` | Dịch chuyển tinh `10 mm` / `50 mm` |
| `P` | Mở công cụ Pattern 3D cho kiện/nhóm đang chọn |
| `Ctrl + C` / `Ctrl + V` | Sao chép & Dán kiện hàng hoặc mặt hàng |
| `Ctrl + Z` / `Ctrl + Y` | Hoàn tác / Làm lại |
| `Delete` | Xóa kiện đang chọn |
| `ESC` | Hủy kéo thả hoặc bỏ chọn |

---

## Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Đồ họa 3D:** Three.js (`OrbitControls`, `GLTFLoader`, `STLLoader`)
- **Excel:** SheetJS (`xlsx`)
- **Desktop Packaging:** Electron (Windows Portable)

---

> Mã nguồn được bảo mật (Private). Trang này chỉ phục vụ giới thiệu tính năng sản phẩm.
