# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Hà Minh Diệu**
- **Lớp: CNTT4**
- **Link repository:[github.com/DieuuHaa/HN_KS25_CNTT4_CTDL_GT_H01](https://github.com/DieuuHaa/HN_KS25_CNTT4_CTDL_GT_H01)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini): ChatGPT**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:[chatgpt.com/share/6b2b7f57-8124-83e8-aa42-aff8f37ad980](https://chatgpt.com/share/6b2b7f57-8124-83e8-aa42-aff8f37ad980)**

## 4.6. Khách tiêm rời hàng chờ

> Chấm trực tiếp trên file vaxpoint/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file vaxpoint/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

```text
PS C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint> py -m pytest -q test_roi_hang.py
..                                                         [100%]
2 passed in 0.02s
```

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

```text
PS C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint> py kiem_chung.py
TH1. Hàng rỗng, gọi roi_hang("VX-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có VX-111, khách tiêm đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng VX-111, VX-222, VX-333; khách tiêm cuối rời hàng, sau đó thêm VX-444
   roi_hang trả True; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm VX-444: to_list() = ['VX-111', 'VX-222', 'VX-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng VX-111, VX-222; gọi roi_hang("VX-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['VX-111', 'VX-222']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp                                                          | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
| ---------------------------------------------------------------------- | --------------------------- | ------------------ |
| TH1. Hàng rỗng                                                       | Đúng                      | không có         |
| TH2. Hàng chỉ có 1 khách tiêm, khách tiêm đó rời hàng       | Đúng                      | không có         |
| TH3. Khách tiêm cuối rời hàng, sau đó thêm 1 khách tiêm mới | Đúng                      | không có         |
| TH4. Mã tiêm chủng không có trong hàng                           | Đúng                      | không có         |

### b) Độ phức tạp của roi_hang

| Bước                                                              | Độ phức tạp (xấu nhất) | Lý do (một câu)                                                                                  |
| ------------------------------------------------------------------- | ---------------------------- | --------------------------------------------------------------------------------------------------- |
| Tìm node có giá trị value                                       | O(n)                         | Phải duyệt lần lượt các node từ đầu đến cuối hàng để tìm mã tiêm chủng cần xóa |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)                         | Chỉ cần thay đổi liên kết giữa các node và cập nhật head hoặc tail nếu cần            |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Khi đổi sang danh sách liên kết đôi thì độ phức tạp không giảm

Do độ phức tạp vẫn là O(n) vì chương trình vẫn phải duyệt hàng để tìm node có mã tiêm chủng cần xóa\. Danh sách liên kết đôi chỉ giúp thao tác gỡ node thuận tiện hơn khi đã tìm được node
