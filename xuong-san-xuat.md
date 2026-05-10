# Hướng Dẫn Sử Dụng — Tab "Xưởng Sản Xuất"

**Dành cho:** Nhân viên xưởng, Quản đốc xưởng, Phó quản đốc xưởng, Thủ kho
**Phiên bản:** PMS-KD (cập nhật 2026-05-10)

---

## Mục Lục

1. [Tổng quan — Tab "Xưởng Sản Xuất" là gì?](#1-tổng-quan)
2. [Ai được dùng chức năng nào?](#2-phân-quyền)
3. [Bảng đơn lãnh vật tư](#3-bảng-đơn-lãnh-vật-tư)
4. [Tạo phiếu lãnh vật tư mới](#4-tạo-phiếu-lãnh-vật-tư-mới)
5. [Xem chi tiết phiếu lãnh](#5-xem-chi-tiết-phiếu-lãnh)
6. [Quy trình duyệt và xuất kho](#6-quy-trình-duyệt-và-xuất-kho)
7. [Bảng đề nghị nhập kho](#7-bảng-đề-nghị-nhập-kho)
8. [Bảng lịch sản xuất](#8-bảng-lịch-sản-xuất)
9. [Bảng tồn kho xưởng](#9-bảng-tồn-kho-xưởng)
10. [Các lỗi thường gặp và cách xử lý](#10-các-lỗi-thường-gặp)

---

## 1. Tổng Quan

Tab **"Xưởng sản xuất"** nằm ở thanh menu bên trái, trong mục **QUẢN LÝ ĐƠN HÀNG**.

Tab này dùng để:
- **Lãnh vật tư** từ kho để sản xuất (tạo phiếu lãnh)
- **Theo dõi** phiếu lãnh đang xử lý
- **Xuất kho** vật tư cho xưởng
- **Xem lịch sản xuất** của xưởng
- **Xem đề nghị nhập kho** sản phẩm đã hoàn thành

Khi bấm vào tab "Xưởng sản xuất", bạn sẽ thấy **4 bảng con** (tab nhỏ phía trên):

| Tab con | Ý nghĩa |
|---------|----------|
| Bảng đơn lãnh vật tư | Danh sách tất cả phiếu lãnh vật tư |
| Bảng đề nghị nhập kho | Danh sách sản phẩm chờ nhập kho sau khi sản xuất xong |
| Bảng lịch sản xuất | Lịch sản xuất theo đơn hàng |
| Bảng tồn kho xưởng | Số lượng vật tư đang có trong xưởng |

---

## 2. Phân Quyền

Không phải ai cũng được làm mọi thao tác. Dưới đây là bảng phân quyền:

### Ai được XEM tab này?

| Chức vụ | Được xem? |
|---------|-----------|
| Quản lý (Manager) | ✅ Có |
| Quản đốc xưởng Phuy Thùng | ✅ Có |
| Quản đốc xưởng Cơ Khí Ô Tô | ✅ Có |
| Phó quản đốc xưởng Phuy Thùng | ✅ Có |
| Phó quản đốc xưởng Cơ Khí Ô Tô | ✅ Có |
| Nhân viên xưởng | ✅ Có |
| Quản lý hậu cần | ✅ Có |
| Thủ kho 1 | ✅ Có |
| Thủ kho 2 | ✅ Có |
| Thủ kho (cũ) | ✅ Có |

### Ai được TẠO phiếu lãnh vật tư?

| Chức vụ | Được tạo? |
|---------|-----------|
| Quản lý (Manager) | ✅ Có |
| Quản đốc xưởng Phuy Thùng | ✅ Có |
| Quản đốc xưởng Cơ Khí Ô Tô | ✅ Có |
| Phó quản đốc xưởng Phuy Thùng | ✅ Có |
| Phó quản đốc xưởng Cơ Khí Ô Tô | ✅ Có |
| Nhân viên xưởng | ❌ Không |
| Thủ kho | ❌ Không |

### Ai được CHỈNH SỬA phiếu lãnh?

Chỉ khi phiếu ở trạng thái **"Mở"** (Open):
- Quản lý
- Quản đốc xưởng (cả 2 xưởng)
- Phó quản đốc xưởng (cả 2 xưởng)

### Ai được XUẤT KHO?

Chỉ khi phiếu ở trạng thái **"Đang Xuất Kho"** (Exporting):
- Quản lý
- Thủ kho 1 (chỉ xuất kho 1)
- Thủ kho 2 (chỉ xuất kho 2)

---

## 3. Bảng Đơn Lãnh Vật Tư

Đây là bảng chính, hiện ra đầu tiên khi bạn bấm tab "Xưởng sản xuất".

### Các cột trong bảng

| Cột | Giải thích |
|-----|-----------|
| Tên phiếu | Tên của phiếu lãnh (ví dụ: "PLVT-001") |
| Trạng thái | Mở / Đang Xuất Kho / Hoàn Thành / Đã Hủy |
| Ngày tạo | Ngày phiếu được tạo |
| Hạn | Ngày hạn chót cần vật tư |
| Khẩn cấp | Có dấu chấm đỏ nếu là phiếu gấp |

### Cách tìm phiếu

1. **Tìm kiếm:** Gõ tên phiếu vào ô tìm kiếm phía trên bảng
2. **Lọc:** Bấm nút lọc để lọc theo trạng thái (Mở, Đang Xuất Kho, Hoàn Thành, Đã Hủy)
3. **Sắp xếp:** Bấm vào tiêu đề cột để sắp xếp tăng/giảm

### Xem chi tiết phiếu

Bấm vào **bất kỳ dòng nào** trong bảng để mở chi tiết phiếu lãnh đó.

---

## 4. Tạo Phiếu Lãnh Vật Tư Mới

> ⚠️ Chỉ Quản đốc, Phó quản đốc, và Quản lý mới thấy nút tạo mới.

### Bước 1: Bấm nút "Tạo mới"

Nút **"+ Tạo mới"** nằm ở góc phải phía trên bảng. Khi bấm vào sẽ hiện 2 lựa chọn:

| Lựa chọn | Khi nào dùng |
|-----------|-------------|
| **Tạo phiếu lãnh vật tư** | Khi bạn muốn tự chọn vật tư cần lãnh |
| **Tạo phiếu lãnh từ sản phẩm** | Khi bạn muốn hệ thống tự tính vật tư cần thiết dựa trên sản phẩm và đơn hàng |

---

### Cách 1: Tạo phiếu lãnh vật tư (tự chọn)

**Bước 2:** Sau khi bấm "Tạo phiếu lãnh vật tư", bạn sẽ vào trang tạo mới.

**Bước 3: Thêm vật tư vào phiếu**

1. Bấm nút **"Thêm vật tư"** trong phần danh sách vật tư
2. Một cửa sổ nhỏ hiện ra, hiển thị danh sách tất cả vật tư trong hệ thống
3. **Tìm vật tư:** Gõ tên hoặc mã vật tư vào ô tìm kiếm
4. **Chọn vật tư:** Bấm vào vật tư muốn thêm
5. **Nhập số lượng:** Gõ số lượng cần lãnh vào cột "Số lượng"
6. Lặp lại cho mỗi vật tư cần thêm

**Bước 4: Chọn độ ưu tiên**

- **Khẩn cấp:** Bật công tắc "Khẩn cấp" nếu cần vật tư gấp
- **Hạn chót:** Chọn ngày hạn chót cần nhận vật tư (bấm vào ô ngày, chọn ngày trên lịch)

**Bước 5: Ghi chú (nếu cần)**

Gõ ghi chú vào ô "Ghi chú" phía dưới (ví dụ: "Cần trước 2 giờ chiều")

**Bước 6: Bấm "Tạo yêu cầu"**

Bấm nút **"Tạo yêu cầu"** ở góc phải phía trên. Nếu thành công, hệ thống sẽ hiện thông báo xanh "Tạo phiếu lãnh vật tư thành công" và chuyển sang trang chi tiết phiếu.

**Nếu muốn huỷ:** Bấm "Huỷ bỏ" hoặc nút mũi tên quay lại ở góc trái phía trên.

---

### Cách 2: Tạo phiếu lãnh từ sản phẩm

**Bước 2:** Sau khi bấm "Tạo phiếu lãnh từ sản phẩm", một cửa sổ stepper (nhiều bước) hiện ra.

**Bước 3:** Chọn đơn hàng và sản phẩm cần sản xuất. Hệ thống sẽ tự động tính toán vật tư cần thiết dựa trên công thức sản phẩm (BOM).

**Bước 4:** Xác nhận danh sách vật tư. Bạn có thể chỉnh sửa số lượng nếu cần.

**Bước 5:** Bấm xác nhận để tạo phiếu.

---

## 5. Xem Chi Tiết Phiếu Lãnh

Khi bấm vào một phiếu trong bảng, bạn sẽ thấy trang chi tiết gồm:

### Phần đầu trang

| Thông tin | Giải thích |
|-----------|-----------|
| Tên phiếu | Ví dụ: "PLVT-001" |
| Trạng thái | Hiển thị bằng nhãn màu (xanh = Mở, vàng = Đang xuất, xanh lá = Hoàn thành, đỏ = Đã hủy) |
| Khẩn cấp | Dấu chấm đỏ + chữ "Khẩn cấp" nếu có |
| Hạn | Ngày hạn chót |

### Thanh tiến trình (Progress Bar)

Hiển thị phiếu đang ở bước nào:

```
Mở → Đang Xuất Kho → Hoàn Thành
```

### Danh sách vật tư

Bảng liệt kê tất cả vật tư trong phiếu lãnh:

| Cột | Giải thích |
|-----|-----------|
| Tên vật tư | Tên vật tư cần lãnh |
| Mã vật tư | Mã hệ thống của vật tư |
| Số lượng yêu cầu | Số lượng muốn lãnh |
| Đơn vị | Đơn vị đo (kg, mét, cái, ...) |
| Đã xuất | Số lượng đã xuất kho (chỉ thấy khi đang xuất kho) |
| Kho | Vật tư nằm ở Kho 1 hay Kho 2 |

### Phần phụ trách

Hiển thị người được giao phụ trách phiếu:

| Ô | Giải thích |
|---|-----------|
| Quản đốc xưởng / Phó quản đốc | Người duyệt và quản lý phiếu |
| Thủ kho 1 | Người xuất vật tư từ Kho 1 |
| Thủ kho 2 | Người xuất vật tư từ Kho 2 |

### Liên kết đơn hàng

Nếu phiếu lãnh được tạo từ đơn hàng, phần trên cùng sẽ hiển thị link đến đơn hàng liên quan.

### Tệp đính kèm

Khu vực tải lên / xem tệp đính kèm (hình ảnh, tài liệu) liên quan đến phiếu lãnh.

---

## 6. Quy Trình Duyệt và Xuất Kho

### Tổng quan quy trình

```
┌──────────┐     ┌──────────────┐     ┌───────────┐
│   MỞ     │ ──→ │ ĐANG XUẤT KHO│ ──→ │ HOÀN THÀNH│
│          │     │              │     │           │
│ Quản đốc │     │   Thủ kho    │     │   Tự động │
│ tạo/sửa  │     │   xuất hàng  │     │           │
└──────────┘     └──────────────┘     └───────────┘
      │
      ↓
┌──────────┐
│  ĐÃ HỦY  │ (nếu bị từ chối)
└──────────┘
```

---

### Bước 1: Quản đốc chọn thủ kho (trạng thái MỞ)

> Ai làm: Quản đốc xưởng hoặc Phó quản đốc

1. Mở phiếu lãnh (bấm vào phiếu trong bảng)
2. Nhìn phần **"Phụ trách"** bên phải
3. Bấm vào ô **"Thủ kho 1"** → Một danh sách thả xuống hiện ra → Chọn tên thủ kho
4. Nếu phiếu có vật tư ở Kho 2, bấm vào ô **"Thủ kho 2"** → Chọn tên thủ kho
5. Hệ thống hiện thông báo xanh "Bàn giao - [tên] (Thủ kho 1) thành công"

> ⚠️ **BẮT BUỘC:** Phải chọn đủ thủ kho trước khi gửi. Nếu chưa chọn, nút "Gửi tới thủ kho" sẽ bị mờ (không bấm được).

---

### Bước 2: Quản đốc gửi phiếu cho thủ kho (trạng thái MỞ → ĐANG XUẤT KHO)

> Ai làm: Quản đốc xưởng hoặc Phó quản đốc

1. Sau khi đã chọn thủ kho, bấm nút **"Gửi tới thủ kho"** (nút xanh, góc phải phía trên)
2. Hệ thống hiện **bản xem trước phiếu lãnh** (file Word) để bạn kiểm tra
3. Kiểm tra thông tin trên phiếu xem trước:
   - Tên phiếu
   - Danh sách vật tư và số lượng
   - Đơn vị tính
4. Nếu đúng: Bấm nút **"Gửi tới thủ kho"** trên cửa sổ xem trước
5. Nếu sai: Bấm **X** hoặc nút đóng để quay lại chỉnh sửa

Sau khi gửi thành công:
- Trạng thái phiếu chuyển sang **"Đang Xuất Kho"**
- Thủ kho sẽ thấy phiếu này trong danh sách của họ
- Hệ thống hiện thông báo xanh "Gửi cho thủ kho thành công"

---

### Bước 3: Thủ kho xuất vật tư (trạng thái ĐANG XUẤT KHO)

> Ai làm: Thủ kho 1 (cho Kho 1) hoặc Thủ kho 2 (cho Kho 2)

1. Mở phiếu lãnh đang ở trạng thái "Đang Xuất Kho"
2. Bấm nút **"Tiến hành xuất kho"** (nút xanh)
3. Một cửa sổ hiện ra hiển thị danh sách vật tư cần xuất
4. Với mỗi vật tư:
   - Xem **số lượng yêu cầu** (số lượng xưởng cần)
   - Nhập **số lượng thực xuất** (số lượng bạn thực sự lấy ra khỏi kho)
   - Nếu không đủ hàng, nhập số lượng thực tế có thể xuất
5. Bấm **"Xác nhận xuất kho"** để hoàn tất

> 💡 **Lưu ý:** Thủ kho 1 chỉ xuất vật tư thuộc Kho 1. Thủ kho 2 chỉ xuất vật tư thuộc Kho 2. Bạn không thấy nút này nếu phiếu không có vật tư thuộc kho của bạn.

---

### Bước 4: Thủ kho hoàn thành xuất kho

> Ai làm: Thủ kho 1 hoặc Thủ kho 2

Sau khi đã xuất đủ vật tư:

1. Bấm nút **"Hoàn thành xuất kho"** (nút xanh có biểu tượng ✓)
2. Hệ thống hỏi: "Bạn có chắc chắn muốn hoàn thành xuất kho cho phiếu này không?"
3. Bấm **"Đồng ý"** để xác nhận

> ⚠️ **Quan trọng:**
> - Nếu phiếu cần xuất từ CẢ HAI kho (Kho 1 và Kho 2), thì CẢ HAI thủ kho đều phải bấm "Hoàn thành xuất kho"
> - Phiếu chỉ chuyển sang trạng thái "Hoàn Thành" khi TẤT CẢ kho đã xuất xong

---

### Huỷ phiếu lãnh

> Ai làm: Quản đốc xưởng hoặc Phó quản đốc (chỉ khi phiếu ở trạng thái "Mở")

1. Mở phiếu lãnh
2. Bấm nút **"Huỷ phiếu lãnh"**
3. Nhập lý do huỷ vào ô text
4. Bấm **"Từ chối duyệt phiếu lãnh"** để xác nhận

Sau khi huỷ, phiếu chuyển sang trạng thái **"Đã Hủy"** và không thể chỉnh sửa nữa.

---

## 7. Bảng Đề Nghị Nhập Kho

Bấm vào tab con **"Bảng đề nghị nhập kho"** phía trên.

Bảng này hiển thị danh sách sản phẩm đã sản xuất xong, đang chờ được nhập vào kho thành phẩm.

### Ai dùng bảng này?

- **Quản đốc xưởng / Phó quản đốc:** Tạo đề nghị nhập kho khi sản phẩm sản xuất xong
- **Thủ kho:** Xác nhận nhận hàng vào kho

### Cách tạo đề nghị nhập kho

(Chức năng dành cho Quản đốc xưởng — xem chi tiết trong mục Bulk Import)

---

## 8. Bảng Lịch Sản Xuất

Bấm vào tab con **"Bảng lịch sản xuất"** phía trên.

Bảng này hiển thị lịch sản xuất theo đơn hàng — giúp bạn biết:
- Đơn hàng nào đang cần sản xuất
- Thứ tự ưu tiên
- Tiến độ sản xuất

### Ai xem được?

- Quản lý
- Quản đốc xưởng (cả 2 xưởng)
- Phó quản đốc (cả 2 xưởng)

---

## 9. Bảng Tồn Kho Xưởng

Bấm vào tab con **"Bảng tồn kho xưởng"** phía trên.

Bảng này hiển thị số lượng vật tư hiện đang có trong xưởng sản xuất (đã xuất khỏi kho nhưng chưa sử dụng hết).

> ℹ️ Chức năng này đang được phát triển.

---

## 10. Các Lỗi Thường Gặp

### "Nút Gửi tới thủ kho bị mờ, không bấm được"

**Nguyên nhân:** Chưa chọn đủ thủ kho.

**Cách xử lý:**
1. Kéo xuống phần "Phụ trách" bên phải
2. Bấm vào ô "Thủ kho 1" và chọn người
3. Nếu có vật tư ở Kho 2, bấm vào ô "Thủ kho 2" và chọn người
4. Sau khi chọn đủ, nút sẽ sáng lên và bấm được

---

### "Không thấy nút Tạo mới"

**Nguyên nhân:** Tài khoản của bạn không có quyền tạo phiếu lãnh.

**Cách xử lý:** Liên hệ Quản đốc xưởng hoặc Quản lý để tạo phiếu giúp bạn.

---

### "Không thấy nút Tiến hành xuất kho"

**Nguyên nhân:** Một trong các lý do sau:
- Phiếu chưa ở trạng thái "Đang Xuất Kho" (Quản đốc chưa gửi cho thủ kho)
- Bạn là Thủ kho 1 nhưng phiếu không có vật tư ở Kho 1
- Bạn đã xuất kho rồi (mỗi thủ kho chỉ xuất 1 lần)

**Cách xử lý:** Kiểm tra trạng thái phiếu và xem vật tư thuộc kho nào.

---

### "Không chỉnh sửa được phiếu lãnh"

**Nguyên nhân:** Phiếu đã được gửi cho thủ kho (trạng thái "Đang Xuất Kho") hoặc đã hoàn thành/huỷ.

**Cách xử lý:** Chỉ có thể chỉnh sửa khi phiếu ở trạng thái "Mở". Nếu cần thay đổi, hãy huỷ phiếu hiện tại và tạo phiếu mới.

---

### "Bấm Hoàn thành xuất kho nhưng phiếu vẫn ở Đang Xuất Kho"

**Nguyên nhân:** Phiếu cần xuất từ 2 kho, nhưng mới có 1 kho hoàn thành.

**Cách xử lý:** Chờ thủ kho còn lại bấm "Hoàn thành xuất kho" — khi cả 2 bên xong, phiếu mới tự động chuyển sang "Hoàn Thành".

---

## Các Nút Khác Trên Trang Chi Tiết

| Nút | Chức năng | Ai dùng |
|-----|-----------|---------|
| **Tải phiếu lãnh** | Tải file Word của phiếu lãnh về máy tính | Tất cả |
| **Nhân bản** | Tạo phiếu mới giống phiếu hiện tại (copy) | Quản đốc |
| **Chỉnh sửa** | Sửa thông tin phiếu (chỉ khi trạng thái Mở) | Quản đốc |
| **Huỷ phiếu lãnh** | Huỷ phiếu (chỉ khi trạng thái Mở) | Quản đốc |

---

## Tóm Tắt Quy Trình (Ai Làm Gì)

| Bước | Ai làm | Thao tác |
|------|--------|----------|
| 1 | Quản đốc xưởng | Tạo phiếu lãnh, thêm vật tư, chọn độ ưu tiên |
| 2 | Quản đốc xưởng | Chọn thủ kho phụ trách |
| 3 | Quản đốc xưởng | Bấm "Gửi tới thủ kho" |
| 4 | Thủ kho | Bấm "Tiến hành xuất kho", nhập số lượng thực xuất |
| 5 | Thủ kho | Bấm "Hoàn thành xuất kho" |
| 6 | Hệ thống | Tự động chuyển trạng thái "Hoàn Thành" khi tất cả kho đã xuất |

---

*Tài liệu này được tạo cho nhân viên nhà máy. Nếu có thắc mắc, liên hệ Quản đốc xưởng hoặc bộ phận IT.*
