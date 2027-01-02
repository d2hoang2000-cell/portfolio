# Xếp Cont 3D (`XepCont-3D`)

Phần mềm lập kế hoạch xếp hàng 3D lên **Container, Xe tải, Sơ-mi moóc và Pallet** hoạt động **100% offline** trên Windows, thiết kế theo phong cách thao tác trực quan chuẩn CAD / SolidWorks.

---

## Hình ảnh thực tế

### 1. Thiết kế xếp hàng trên Pallet 3D (dư an toàn ≥10 mm/chiều)
![Thiết kế Pallet 3D](./images/screenshot_1798856010.png)

### 2. Xếp nhiều Pallet lên Container 3D (Cây thiết kế 2 cấp)
![Xếp Container 3D](./images/screenshot_1798856021.png)

### 3. Xuất Excel báo cáo kèm 2 góc phối cảnh 3D & công thức SUM
![Excel Báo cáo in](./images/screenshot_1798856072.png)

### 4. Sheet Chi tiết Pallet (Gộp ô, mã màu hàng con không trùng, ảnh 2 góc chiếu)
![Excel Chi tiết Pallet](./images/screenshot_1798856085.png)

### 5. Quản lý Danh mục hàng hóa 2 cấp (Hỗ trợ Xuất/Nhập Excel dự phòng)
![Quản lý Danh mục hàng hóa](./images/screenshot_1798856105.png)

---

## Tính năng chính

- **Quy trình thiết kế 2 cấp (Pallet → Container):**
  - Tạo nhiều tab **Pallet** với kích thước, chiều cao xếp tối đa, tải trọng và số lượng tùy biến (`mm`), tự động chừa vùng xếp an toàn dư tối thiểu **10 mm/chiều** và đồng bộ sang tab **Container (Assembly)**.
  - Hỗ trợ nhân đôi mẫu Pallet (`Duplicate`) ngay trên thanh tab dưới đáy.
- **Chia tự động nhiều Container & Phối hợp nhiều loại Cont:**
  - Đơn hàng lớn vượt sức chứa 1 cont sẽ tự động tách thành nhiều cont và **tự động phối hợp loại cont nhỏ hơn cho phần hàng dư** (VD: `1× Container 40' + 1× Container 20'`).
  - Cho phép chuyển xem và đổi riêng loại từng Container độc lập ngay trên thanh Đa Container.
- **Tương tác 3D chuẩn CAD / SolidWorks:**
  - `Chuột giữa`: Xoay góc nhìn 3D; `Ctrl + Chuột giữa` / `Chuột phải`: Di chuyển khung hình (Pan); `Con lăn chuột`: Phóng to / thu nhỏ; `F`: Căn vừa khung hình (Fit).
  - **Quét chọn vùng (Marquee Box Selection):** Kéo từ trái → phải (khung xanh dương) chọn các kiện lọt lòng; kéo từ phải → trái (khung xanh lá nét đứt) chọn các kiện chạm vùng; `Ctrl + Click` để chọn thêm.
  - **Thước đo khoảng trống 3D (Smart Gap) & Căn chỉnh 1 click:** Hiện khoảng hở tới 4 vách (`Đầu`, `Cửa`, `Trái`, `Phải` theo `mm`) và căn nhanh `Dồn đầu / Sát trái / Giữa / Sát phải / Hạ sàn`.
- **Trình diễn thứ tự xếp & Kiểm tra Trọng tâm (CoG):**
  - Thanh phát **Thứ tự xếp (`Bước 1 → N`)** mô phỏng từng kiện từ đầu cont ra cửa cont và từ dưới lên trên.
  - Hiển thị **điểm Trọng tâm 3D (CoG)** kèm cảnh báo độ lệch dọc/ngang và cảnh báo quá tải trọng.
- **Thuật toán xếp tự động 4 chiến lược & Ràng buộc thực tế:**
  - Tự động thử 4 chiến lược sắp xếp (Thể tích, Diện tích đáy, Cạnh dài nhất, **Nặng dưới – Nhẹ trên**) để tối ưu số lượng kiện và không gian.
  - Hỗ trợ giới hạn **Tầng tối đa**, **Chịu đè tối đa (kg)**, và **Khe hở xe nâng / chèn lót (`mm`)**.
- **Chống trùng màu & mã chữ cái toàn Container:**
  - Tự động phân bổ 20 màu tương phản cao (và tự sinh thêm màu khi >20 mã), đảm bảo các mặt hàng khác nhau trên cùng Container không bị trùng màu hoặc trùng mã.
- **Nhập mô hình 3D thực tế & Danh mục 2 cấp:**
  - Hỗ trợ file `.glb`, `.gltf`, `.stl` xuất từ SolidWorks (nút tải hoặc kéo thả trực tiếp vào vùng 3D), lưu cục bộ bằng IndexedDB.
  - Quản lý Danh mục hàng hóa 2 cấp (`Dòng hàng` → `Model`), đồng bộ trực tiếp khi sửa kích thước và hỗ trợ **Xuất/Nhập Excel dự phòng**.
- **Lưu dự án `.xepcont` ra ổ chung & Xuất Excel 3D (`ExcelJS`):**
  - Mở/lưu file dự án `.xepcont` ra ổ mạng dùng chung (`Ctrl+S`, kéo thả mở file) và lưu lịch sử lô hàng bằng **IndexedDB**.
  - Xuất file Excel 3 sheet (`Mặt hàng`, `Báo cáo in`, `Chi tiết Pallet`) với ảnh 3D nền trắng 2 góc chiếu (cửa cont hướng ra ngoài) và công thức `=SUM(...)` thật.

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
| `Ctrl + S` | Lưu nhanh vào file `.xepcont` đang mở (hoặc lưu lô hàng) |
| `Ctrl + C` / `Ctrl + V` | Sao chép & Dán kiện hàng hoặc mặt hàng |
| `Ctrl + Z` / `Ctrl + Y` | Hoàn tác / Làm lại |
| `Delete` | Xóa kiện đang chọn |
| `ESC` | Hủy kéo thả hoặc bỏ chọn |

---

## Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Đồ họa 3D:** Three.js (`OrbitControls`, `GLTFLoader`, `STLLoader`)
- **Excel:** ExcelJS (báo cáo có ảnh 3D & công thức) + SheetJS (`xlsx`)
- **Lưu trữ cục bộ & Dự án:** IndexedDB + File dự án `.xepcont` (Electron IPC)
- **Desktop Packaging:** Electron (Windows Portable)

---

> Mã nguồn được bảo mật (Private). Trang này chỉ phục vụ giới thiệu tính năng sản phẩm.
