### Prompt tối ưu

Bạn hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và giúp sinh viên ghi nhớ kiến thức nhanh chóng.

Nhiệm vụ của bạn là phân tích và tóm tắt đoạn tài liệu về Java Garbage Collection (GC) được cung cấp bên dưới.

Yêu cầu thực hiện:

1. Tóm tắt kiến thức dưới dạng bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải bao gồm các tiêu chí:

   * Các vùng con bên trong
   * Loại đối tượng lưu trữ
   * Điều kiện kích hoạt GC
   * Tốc độ thực thi của GC
3. Sau bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ lúc được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.
4. Chỉ sử dụng thông tin xuất hiện trong tài liệu đầu vào.
5. Giải thích ngắn gọn, dễ hiểu, phù hợp cho sinh viên Java mới học GC.

Định dạng đầu ra:

* Sử dụng Markdown.
* Hiển thị bảng rõ ràng.
* Sơ đồ ASCII nằm trong khối code.
* Không viết lan man ngoài nội dung yêu cầu.

[TÀI LIỆU ĐẦU VÀO]

Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).

---

### Phản hồi mẫu từ AI khi chạy Prompt trên

````markdown
# Tóm tắt Java Garbage Collection (GC)

| Tiêu chí | Young Generation | Old Generation |
|-----------|-----------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không được chia nhỏ trong tài liệu |
| Loại đối tượng lưu trữ | Đối tượng mới tạo và các đối tượng còn sống sau Minor GC | Các đối tượng có thời gian sống dài, đã được promoted |
| Điều kiện kích hoạt GC | Eden Space đầy → Minor GC | Old Generation đầy → Major GC / Full GC |
| Tốc độ thực thi của GC | Nhanh hơn | Chậm hơn đáng kể |
| Phạm vi xử lý | Chủ yếu xử lý đối tượng mới | Có thể duyệt toàn bộ Heap |
| Ảnh hưởng ứng dụng | Thường ít ảnh hưởng hơn | Có thể gây Stop-the-world |

## Sơ đồ đường đi của đối tượng trong Heap

```text
          new
           |
           v
      +---------+
      |  Eden   |
      +---------+
           |
      Eden đầy
           |
           v
      Minor GC
           |
           v
   +----------------+
   | Survivor S0/S1 |
   +----------------+
           |
   Sống sót nhiều lần
   qua Minor GC
           |
           v
      Promotion
           |
           v
   +----------------+
   | Old Generation |
   +----------------+
           |
      Old đầy
           |
           v
   Major / Full GC
```

### Ghi nhớ nhanh

- Đối tượng mới → Eden.
- Eden đầy → Minor GC.
- Sống sót → Survivor.
- Sống sót nhiều lần → Promotion.
- Promotion → Old Generation.
- Old Generation đầy → Major/Full GC.
- Full GC chậm và có thể gây Stop-the-world.
````
