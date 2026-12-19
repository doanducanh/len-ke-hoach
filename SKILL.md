---
name: len-ke-hoach
description: Lên kế hoạch dạng plan.md trong thư mục đang làm cho một task sửa lỗi hoặc thêm tính năng, chia thành các bước nhỏ, mỗi bước làm xong và test xong luôn. Chỉ viết plan rồi chờ người dùng duyệt; sau đó làm từng bước và dừng sau mỗi bước để người dùng test tay. Dùng khi người dùng nói "lên kế hoạch", "lên plan", "/len-ke-hoach" hoặc đưa mô tả task và yêu cầu lập plan.
---

# Lên kế hoạch

Đầu vào: mô tả một lỗi **đã được xác minh** hoặc một tính năng mới. Viết `plan.md` ở thư mục gốc dự án, chờ duyệt, rồi làm từng bước.

## Quy tắc

- **Không xác minh lại lỗi.** Chép nguyên mô tả và gốc lỗi người dùng đưa. Chỉ đọc code đủ để biết sửa ở đâu (`file:dòng`).
- **Đơn giản nhất, không overthinking.** Chỉ làm đúng việc được yêu cầu, chọn cách gọn nhất mà vẫn đúng. Không thêm bước, ca test hay xử lý cho trường hợp rất khó xảy ra.
- **Mỗi bước ghi hướng làm và kết quả phải đạt**, không chép code mẫu.
- **Phạm vi:** chỉ sửa lỗi được report / làm tính năng được yêu cầu. Lỗi có sẵn khác ghi vào "Ngoài phạm vi", không sửa. Luồng đang chạy đúng phải giữ nguyên.
- **Viết plan xong thì dừng**, chờ duyệt. **Mỗi lần chỉ làm 1 bước**, xong thì dừng, chờ người dùng bảo làm tiếp.
- Thiếu thông tin quyết định phạm vi thì hỏi (gom một lần), không đoán.
- **Không bao giờ xóa `plan.md`**, kể cả khi task xong. Người dùng tự xóa bằng tay.

## Cách chia bước: xong là xong hẳn

Không bước nào về sau được buộc phải quay lại test bước trước:

1. Chia nhỏ, mỗi bước có tiêu chí xong cụ thể.
2. Phần nền/dùng chung làm và test trước; gom hết mọi thứ dùng chung vào đó. Giai đoạn sau chỉ dùng, không sửa giai đoạn trước, và chỉ đụng file của nó.
3. Không có bước "có điều kiện". Điểm chưa chắc kiểm tra ở Giai đoạn 0 rồi chốt thiết kế.
4. Mỗi giai đoạn kết thúc bằng **Claude test** rồi **Test tay**, chỉ gồm ca phụ thuộc code của giai đoạn đó. Ca chỉ phụ thuộc phần nền thì test một lần ở giai đoạn nền cho mọi nơi.
5. Phần không sửa nhưng có thể bị ảnh hưởng: có giai đoạn riêng chỉ để test, đặt ngay sau phần nó phụ thuộc.
6. Rà lại: "giai đoạn sau có sửa file/hàm của giai đoạn này không?" Có thì sắp xếp lại.

## Khung plan.md

````markdown
# Kế hoạch <sửa lỗi / thêm tính năng>: <tên ngắn>

> **Quy trình**
> - `plan.md` chỉ để theo dõi tiến độ, **không commit**. Người dùng tự xóa bằng tay.
> - Branch `<fix|feature>/<tên>` từ `<branch chính>`. Commit chỉ file code, soạn message chờ duyệt.
> - Mỗi lần 1 bước → test → lint → tick → báo kết quả + thao tác test tay → **dừng chờ**.
> - Đổi thiết kế: sửa plan và báo. Context > 40–50%: báo để mở phiên mới.
> - Lint: `<lệnh lint của dự án>`

## 1. <Lỗi | Yêu cầu>
- Tóm tắt report / yêu cầu.
| # | Gốc lỗi (`file:dòng`) | Xử lý ở giai đoạn |

## 2. Nguyên tắc
- Phạm vi, cách giữ nguyên luồng cũ, những gì không sửa, ràng buộc kỹ thuật riêng.

## 3. Môi trường & test
- Site/app, công cụ, quy chuẩn code.
- **Dữ liệu test:** ca thường, ca biên, ca "bẫy" phải giữ nguyên.
- **Claude test C1..n:** thao tác (theo cách người dùng thật kích hoạt) → kết quả mong đợi. Có 1 ca so baseline cho luồng ngoài phạm vi.
- **Test tay M1..n:** menu → tab → nút, dữ liệu nhập → kết quả cần thấy.

## 4. Checklist
### Giai đoạn 0 — Chuẩn bị (chưa sửa code)
- [ ] Dữ liệu mẫu, baseline; kiểm tra giả định chưa chắc.
### Giai đoạn 1 — <Phần nền>
- [ ] **1.1** … (`file:dòng`)
- [ ] **1.n** Lint
- [ ] **1.n+1** Claude test: C…
- [ ] **1.n+2** Test tay: M… (không có giao diện thì gửi kết quả Claude test để xem)
### Giai đoạn 2..N — <Từng phần riêng>
### Hồi quy
- [ ] So baseline; rà `git diff` từng hunk; rà danh sách file; chức năng liên quan vẫn chạy.
### Hoàn tất
- [ ] Lint; CHANGELOG; commit (chờ duyệt).

## 5. Ngoài phạm vi
- Lỗi có sẵn, việc để sau.

## 6. Nhật ký tiến độ
- Ghi chú cho agent: ID, lệnh, kết quả, quyết định.
````

**Giai đoạn 0 và Nhật ký viết cho agent** để tiết kiệm context: chỉ dữ kiện cần để làm tiếp (ID, đường dẫn, lệnh, kết quả, quyết định), ghi chú ngắn, không kể quá trình, xóa mục đã lỗi thời.

## Thực hiện (sau khi duyệt)

Mỗi lần người dùng bảo làm tiếp:
1. Đọc `plan.md`, làm đúng bước chưa tick đầu tiên (hoặc bước được chỉ định).
2. Test, lint, tick, cập nhật Nhật ký; đổi thiết kế thì sửa plan và báo.
3. Báo kết quả; ở bước Test tay đưa thao tác cụ thể (đường đi giao diện, ID dữ liệu, kết quả mong đợi).
4. Dừng.
