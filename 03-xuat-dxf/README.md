<div align="center">

# 🛠️ Tool Xuất DXF Tự Động (SolidWorks → Laser & Đề Nghị Vật Tư)

**Chỉ 1 nút bấm trong SolidWorks: tự động xuất DXF phân loại gửi bộ phận Laser và kết nối phần mềm Xếp Phôi để lên đề nghị vật tư chính.**

![Platform](https://img.shields.io/badge/Windows-SolidWorks%20Macro-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![Laser](https://img.shields.io/badge/Bo%20phan%20Laser-DXF%20TOTAL%201%3A1-FF8200?style=for-the-badge)
![Material](https://img.shields.io/badge/Vat%20tu%20chinh-Tich%20hop%20Xep%20Phoi-2EA44F?style=for-the-badge)

</div>

---

## ✨ Điểm cải tiến nổi bật

1. **Tự động xuất & gộp bản vẽ tổng gửi bộ phận Laser:**
   - Tự tách toàn bộ chi tiết kim loại tấm thành file `.dxf` lẻ và chia sẵn vào từng thư mục **Vật liệu + Độ dày**.
   - Tự động gộp ngầm thành **1 file bản vẽ tổng (`*_TOTAL.dxf`)** trong ~0.3 giây (không cần mở phần mềm CAD phụ trợ), tỉ lệ `1:1`, hiển thị sẵn **tên chi tiết + số lượng (`_SL`)** — **giúp bộ phận Laser xem số lượng trực tiếp ngay trên bản vẽ mà không cần tra lại BOM**.
2. **Tự động tích hợp phần mềm Xếp Phôi để lên đề nghị vật tư chính:**
   - Tự tổng hợp số lượng chính xác từng chi tiết (Assembly × Cut-List) và mở thẳng sang **phần mềm Xếp Phôi**.
   - Tính ngay số lượng **tấm phôi/tôn chính** theo từng mác vật liệu & độ dày để lên đề nghị vật tư nhanh, chuẩn, không sót.

```mermaid
flowchart LR
    A["Bam nut DXF\nSolidWorks"] --> B["Xuat DXF theo\nVat lieu\nva Do day"]
    B --> C["*_TOTAL.dxf\ngui bo phan\nLaser"]
    B --> D["XepPhoi\nlen de nghi\nvat tu chinh"]
```

---

## 📸 Minh họa giao diện & quy trình sử dụng

### 1. Bấm nút **DXF** trong SolidWorks
Chỉ cần mở Assembly/Part và bấm 1 nút macro đã gắn trên thanh công cụ:

![Bấm nút DXF trong SolidWorks](image/screenshot_1797651763.png)

---

### 2. Kết quả xuất ra tự động (tạo song song)

* **Thư mục `CAD\` tự phân loại:** Các file `.dxf` lẻ chia theo `Vật liệu + Độ dày` (`SS400 2`, `SS400 3`...), kèm file tổng `*_TOTAL.dxf` và bảng danh sách chi tiết:

![Thư mục CAD tự động phân loại](image/screenshot_1797652257.png)

* **Bản vẽ tổng `*_TOTAL.dxf` gửi bộ phận Laser:** Xếp từng nhóm vật liệu trên 1 hàng ngang căn thẳng đáy, tự xoay ngang chi tiết dài, chữ Arial rõ nét có hậu tố `_SL` (**số lượng chính xác của chi tiết trên cụm Assembly**) và giữ nguyên đường chấn nét đứt:

![Bản vẽ tổng trên CADian](image/screenshot_1797653809.png)

> [!NOTE]
> Nhãn `_SL` (ví dụ `_SL1`, `_SL2`, `_SL4`) trên bản vẽ tổng thể hiện **số lượng chính xác của chi tiết đó trên toàn cụm Assembly** (tự động đếm bỏ qua chi tiết bị suppress), giúp bộ phận Laser cắt đủ số lượng ngay mà không cần tra lại BOM. Tên các file `.dxf` lẻ vẫn giữ sạch không dính `_SL`.

---

### 3. Lên đề nghị vật tư chính trên phần mềm Xếp Phôi

* **Bước 1 — Xác nhận mở phần mềm:** Ngay sau khi xuất xong, hệ thống hiện hộp thoại hỏi mở phần mềm Xếp Phôi → bấm **Yes**:

![Hộp thoại mở phần mềm Xếp Phôi](image/screenshot_1797651966.png)

* **Bước 2 — Tự nạp danh sách chi tiết:** Phần mềm tự nhận đủ tên chi tiết, vật liệu, độ dày, kích thước và số lượng (`SL`), xem trước được từng chi tiết:

![Danh sách chi tiết tự nạp vào Xếp Phôi](image/screenshot_1797652000.png)

* **Bước 3 — Bấm `XẾP PHÔI & ĐẾM TẤM`:** Phần mềm tự tính tổng số tấm tôn cần cấp theo từng mác vật liệu & khổ phôi:

![Kết quả đếm số tấm phôi](image/screenshot_1797653727.png)

---

## 📖 Tính năng xử lý chi tiết

### Chế độ 1 — Xuất toàn bộ cụm Assembly / Part
- Mở file `.SLDASM` hoặc `.SLDPRT` và bấm nút **DXF** trên thanh công cụ SolidWorks.
- Nếu thư mục `CAD\` đã có file cũ → hệ thống hỏi xác nhận ghi đè & dọn file `.dxf` cũ để tránh gộp nhầm chi tiết đã xóa.
- Tự đếm chính xác số lượng trên toàn cụm, **bỏ qua chi tiết bị lỗi Flat-Pattern** (không trải phẳng được) và liệt kê rõ tên trong bảng báo cáo cuối để tránh lọt hình 3D lỗi vào bản vẽ cắt Laser.
- Tự động gộp `*_TOTAL.dxf` trong ~0.3 giây và hỏi mở phần mềm Xếp Phôi.

### Chế độ 2 — Xuất cập nhật riêng các chi tiết vừa sửa
*(Dùng khi cụm lớn chỉ sửa 1–2 chi tiết, không cần xuất lại cả cụm)*
- Chọn các chi tiết (hoặc cụm con) cần xuất lại trên cây thiết kế → bấm nút **DXF** → chọn chỉ xuất các chi tiết đang chọn.
- Giữ nguyên các file `.dxf` cũ không sửa, tính đúng tổng số lượng trên toàn cụm và tự xóa file cũ nếu chi tiết đổi vật liệu/độ dày.
- Khi cập nhật lại `*_TOTAL.dxf`, hệ thống tự động **vẽ vòng tròn trắng kèm ngày update (`dd/mm/yyyy`)** phía trên khung đỏ của các chi tiết vừa sửa để bộ phận Laser dễ nhận biết.

![Minh họa đánh dấu ngày update trên chi tiết vừa sửa](image/screenshot_1798615993.png)

---

> Mã nguồn được bảo mật (Private). Trang này chỉ phục vụ giới thiệu tính năng và hình ảnh minh họa sản phẩm.
