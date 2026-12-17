# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**Đồng Lê Tuyet Nhung
- **Lớp:**CNTT2
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**https://share.gemini.google/7KAmDf0WxmGv

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [ ] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
(Dán kết quả vào đây – xoá dòng này)

```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
(Dán toàn bộ kết quả vào đây – xoá dòng này)

```

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | | |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng | | |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | | |
| TH4. Mã tiêm chủng không có trong hàng | | |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n) | Trong trường hợp xấu nhất (node nằm ở cuối hàng hoặc không tồn tại), thuật toán phải duyệt tuần tự qua tối đa n phần tử của danh sách liên kết đơn. |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1) | Khi đã có sẵn tham chiếu tới node cần xóa và node đứng trước nó, thao tác cập nhật con trỏ liên kết và head/tail/_size chỉ tốn số phép toán cố định không phụ thuộc vào n. |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không, độ phức tạp thời gian xấu nhất của roi_hang vẫn là O(n) vì bước tìm node có giá trị value vẫn phải duyệt tuần tự từng phần tử theo giá trị khi chưa có chỉ mục trực tiếp. Việc có thêm con trỏ prev chỉ hỗ trợ lùi về node trước khi gỡ node (thao tác vốn đã là O(1) trên danh sách liên kết đơn khi đã biết node trước), nên không làm giảm độ phức tạp tổng thể của toàn phương thức.
