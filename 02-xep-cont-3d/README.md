<div align="center">

# 📦 Xếp Cont 3D (`XepCont-3D`)

**Phần mềm lập kế hoạch xếp hàng 3D lên Container, Xe tải, Sơ-mi moóc & Pallet — thao tác chuẩn CAD / SolidWorks, chạy 100% Offline**

![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D_Engine-000000?style=flat-square&logo=three.js&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-Portable_.exe-47848F?style=flat-square&logo=electron&logoColor=white)
![ExcelJS](https://img.shields.io/badge/ExcelJS-3D_Report_%26_SUM-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![Offline](https://img.shields.io/badge/100%25_Offline-Windows_Portable-16A34A?style=flat-square)

![Giao diện Xếp Cont 3D — Đa Container, Thước đo & Thứ tự xếp](./images/screenshot_1798856021.png)

**[▶ Xem Video Demo Thứ Tự Xếp Hàng Từng Bước (MP4)](./images/20270102_123632.mp4)**

</div>

https://github.com/user-attachments/assets/3a31ee79-a89a-4bd0-aebc-422ceb61c56d



---

## 🎯 Bài toán thực tế & Giá trị mang lại

| Tiêu chí | Cách làm truyền thống (Tính tay / Vẽ CAD / Tool nước ngoài) | Giải pháp **Xếp Cont 3D** |
| :--- | :--- | :--- |
| **Thời gian lập phương án** | Mất **1–2 giờ** dựng khối hoặc ước lượng thủ công | Tự động xếp tối ưu chỉ trong **vài giây** |
| **Chi phí & Bảo mật** | Phần mềm thương mại đắt tiền, dữ liệu phụ thuộc cloud | **100% Offline** nội bộ, đóng gói 1 file `.exe` chạy ngay |
| **Độ chính xác kỹ thuật** | Khó kiểm soát lệch tải, quá tầng, khe hở xe nâng | Tích hợp **Trọng tâm 3D (CoG)**, **Thước đo mm**, **Tầng tối đa / Chịu đè** |
| **Phối hợp nhiều Cont** | Phải tự chia nhẩm khi hàng tràn sang cont thứ 2 | Tự động tách **Đa Container** & phối loại nhỏ hơn (VD: `40' HC + 20'`) |
| **Báo cáo bàn giao kho/XNK** | Chụp ảnh thủ công dán vào Excel rất mất thời gian | **1-click Xuất Excel 3 sheet** kèm ảnh 3D nền trắng 2 góc & công thức `SUM` |

---

## 🔄 Quy trình vận hành (2 cấp chuẩn SolidWorks)

```mermaid
flowchart LR
    A["1. Danh mục 2 cấp<br/>(Dòng hàng → Model)"] --> B["2. Thiết kế Pallet 3D<br/>(Dư an toàn ≥10 mm/chiều)"]
    B --> C["3. Tự động chia Đa Cont<br/>(4 chiến lược tối ưu)"]
    C --> D["4. Kiểm tra 3D thực tế<br/>(Trọng tâm CoG, Thứ tự xếp, Smart Gap)"]
    D --> E["5. Bàn giao & Lưu trữ<br/>(Excel 3D + File .xepcont ổ chung)"]
```

---

## 📸 Thư viện hình ảnh thực tế

<table>
  <tr>
    <td width="50%" align="center">
      <b>1. Thiết kế xếp hàng trên Pallet 3D (dư ≥10 mm/chiều)</b><br/>
      <img src="./images/screenshot_1798856010.png" alt="Thiết kế Pallet 3D" />
    </td>
    <td width="50%" align="center">
      <b>2. Quản lý Danh mục hàng hóa 2 cấp (Xuất/Nhập Excel)</b><br/>
      <img src="./images/screenshot_1798856105.png" alt="Danh mục hàng hóa 2 cấp" />
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <b>3. Excel "Báo cáo in" (2 góc phối cảnh 3D & SUM)</b><br/>
      <img src="./images/screenshot_1798856072.png" alt="Excel Báo cáo in" />
    </td>
    <td width="50%" align="center">
      <b>4. Excel "Chi tiết Pallet" (Gộp ô & ảnh 2 góc chiếu)</b><br/>
      <img src="./images/screenshot_1798856085.png" alt="Excel Chi tiết Pallet" />
    </td>
  </tr>
</table>

---

## ⚙️ Tính năng nổi bật

- **Quy trình thiết kế 2 cấp (`Pallet → Container`):** Tạo nhiều tab Pallet với kích thước, chiều cao xếp tối đa, tải trọng tùy biến (`mm`), tự động chừa vùng xếp an toàn dư tối thiểu **10 mm/chiều**, nhân đôi tab nhanh (`Duplicate`) và đồng bộ tức thì sang tab Container.
- **Tự động chia Đa Container & Phối hợp nhiều loại Cont:** Hàng vượt sức chứa 1 cont tự động tách sang cont tiếp theo và **tự ghép loại cont nhỏ hơn cho phần hàng dư** (VD: `Cont 1: Container 40' HC + Cont 2: Container 20'`); cho phép đổi riêng loại từng cont độc lập.
- **Tương tác 3D chuẩn CAD / SolidWorks:**
  - `Chuột giữa`: Xoay 3D; `Ctrl + Chuột giữa` / `Chuột phải`: Pan; `Con lăn`: Zoom; `F`: Fit toàn khung.
  - **Quét chọn vùng (Marquee Box Selection):** Trái → phải chọn lọt lòng; phải → trái chọn chạm vùng; `Ctrl + Click` chọn thêm.
  - **Thước đo khoảng trống 3D (Smart Gap) & Căn chỉnh 1 click:** Hiện khoảng hở tới 4 vách (`Đầu`, `Cửa`, `Trái`, `Phải` theo `mm`) và căn nhanh `Dồn đầu / Sát trái / Giữa / Sát phải / Hạ sàn`.
- **Trình diễn thứ tự xếp & Trọng tâm 3D (CoG):**
  - Thanh phát **Thứ tự xếp (`Bước 1 → N`)** mô phỏng bốc hàng từ đầu cont ra cửa cont và từ dưới lên trên.
  - Hiển thị **điểm Trọng tâm 3D (CoG)** kèm cảnh báo độ lệch dọc/ngang và cảnh báo quá tải trọng.
- **Thuật toán xếp tự động 4 chiến lược & Ràng buộc thực tế:** Thử 4 chiến lược (Thể tích, Diện tích đáy, Cạnh dài nhất, **Nặng dưới – Nhẹ trên**); hỗ trợ **Tầng tối đa**, **Chịu đè tối đa (kg)** và **Khe hở xe nâng (`mm`)**.
- **Chống trùng màu & mã chữ cái toàn Container:** Tự động phân bổ bảng 20 màu tương phản cao (tự sinh thêm màu khi >20 mã) để các mặt hàng khác nhau trong cùng 1 cont không bao giờ trùng màu.
- **Nhập mô hình 3D SolidWorks (`.glb` / `.gltf` / `.stl`):** Kéo thả trực tiếp từ Windows vào vùng 3D, lưu cục bộ bằng IndexedDB.
- **Lưu dự án `.xepcont` ra ổ chung & Xuất Excel 3D (`ExcelJS`):**
  - Mở/lưu file dự án `.xepcont` ra ổ mạng dùng chung (`Ctrl+S`, kéo thả mở file), lưu lịch sử lô hàng bằng **IndexedDB**.
  - Xuất Excel 3 sheet (`Mặt hàng`, `Báo cáo in`, `Chi tiết Pallet`) với ảnh 3D nền trắng 2 góc chiếu (cửa cont hướng ra ngoài) và công thức `=SUM(...)` thật.

---

## ⌨️ Phím tắt nhanh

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

## 🛠️ Công nghệ sử dụng

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS v4, Lucide Icons
- **Đồ họa 3D:** Three.js (`OrbitControls`, `GLTFLoader`, `STLLoader`)
- **Excel:** ExcelJS (báo cáo có ảnh 3D & công thức) + SheetJS (`xlsx`)
- **Lưu trữ cục bộ & Dự án:** IndexedDB + File dự án `.xepcont` (Electron IPC)
- **Desktop Packaging:** Electron (Windows Portable)

---

> Mã nguồn được bảo mật (Private). Trang này chỉ phục vụ giới thiệu tính năng sản phẩm.
