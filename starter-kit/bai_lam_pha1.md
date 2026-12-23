# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên: Hà Minh Diệu**
- **Lớp: CNTT4**
- **Link repository: [github.com/DieuuHaa/HN_KS25_CNTT4_CTDL_GT_H01.git](https://github.com/DieuuHaa/HN_KS25_CNTT4_CTDL_GT_H01.git)**
- **Hệ điều hành (Windows/macOS): Windows**
- **Phiên bản Python (gõ `python --version`):3.14**

## 4.1. Phân tích độ phức tạp

| Hàm           | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                                                               |
| -------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| tim_khach_tiem | O(n)                                    | phải duyệt tất cả các phần tử n trong danh sách khi mã cần tìm nằm ở cuối danh sách hoặc không tìm thấy                       |
| loc_trung      | O(n^2)                                  | phải duyệt hết tất cả các phần tử n trong danh sách, nếu không tìm thấy mã trong mảng thì phải thêm mã và trả về kết quả |
| goi_het        | O(n^2)                                  | có vòng while để  duyệt qua danh sách khách tiêm, sau mỗi lần duyệt thì sẽ xóa đi phần tử cuối                                |

## 4.2. Hàng khách tiêm chờ tiêm

> Chấm trực tiếp trên file vaxpoint/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [X] enqueue
- [X] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [X] size

## 4.3. Lịch tiêm có nút Hoàn tác

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] huy_tiem
- [X] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file vaxpoint/lich_tiem.py.

- [X] hoan_tac đẩy thao tác vào _lam_lai
- [X] lam_lai
- [X] dat_tiem, huy_tiem xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file vaxpoint/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
print(la_doi_xung("ABBA"))
```

### b) Tên lỗi Python báo

```text
  File "C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint\de_quy.py", line 22, in <module>
    print(la_doi_xung("ABBA"))
          ~~~~~~~~~~~^^^^^^^^
  File "C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint\de_quy.py", line 21, in la_doi_xung
    return la_doi_xung(ma[1:-1])
  File "C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint\de_quy.py", line 21, in la_doi_xung
    return la_doi_xung(ma[1:-1])
  File "C:\Users\admin\Desktop\HN_KS25_CNTT4_HaMinhDieu_09\starter-kit\vaxpoint\de_quy.py", line 19, in la_doi_xung
    if ma[0] != ma[-1]:
       ~~^^^
IndexError: string index out of range
```

### b) Nguyên nhân

lỗi với các mã chẵn, khi so sánh hết các phần tử, danh sách trả về [] mà trường cơ sở lại kiểm tra len(ma) == 1 nên list rỗng vẫn qua được trường cơ sở và chạy tới dòng kiểm tra đối xứng khi đó dẫn đến lỗi IndexError
