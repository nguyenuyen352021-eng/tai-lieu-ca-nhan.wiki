# 📜 Flutter: ListView vs GridView Comparison

Tài liệu so sánh cơ chế hoạt động, tiêu chí lựa chọn và cách tối ưu hiệu năng giữa `ListView` và `GridView` khi làm việc với danh sách cuộn trong Flutter.

---

<details>
  <summary><b>📊 1. Bảng so sánh điểm khác nhau chính</b></summary>

  Cả hai đều kế thừa từ `BoxScrollView` và dùng để hiển thị danh sách có thể cuộn, nhưng chúng khác nhau cơ bản ở cách sắp xếp không gian hai chiều:

  | Tiêu chí | ListView | GridView |
  | :--- | :--- | :--- |
  | **Cách bố trí** | Sắp xếp các item theo **1 trục chính** (mặc định là dọc từ trên xuống, hoặc ngang từ trái sang phải). | Sắp xếp các item theo **lưới 2 chiều** (bao gồm nhiều hàng và nhiều cột). |
  | **Kích thước item** | Trục phụ thường chiếm toàn bộ chiều rộng (với danh sách dọc). Item tự co theo nội dung trên trục chính. | Các ô trên cùng một hàng có chiều rộng đồng đều (phụ thuộc vào `gridDelegate` như FixedCrossAxisCount hoặc MaxCrossAxisExtent). |
  | **Trải nghiệm quét** | Phù hợp đọc tuần tự từng dòng, các mục có nhiều chi tiết hoặc tiêu đề dài. | Phù hợp so sánh nhanh trực quan nhiều mục cùng lúc (hình ảnh, thẻ sản phẩm, icon...). |
  | **Tối ưu danh sách lớn** | Dùng `ListView.builder` để chỉ dựng các item đang hiển thị trên màn hình. | Dùng `GridView.builder` để chỉ dựng các ô lưới đang hiển thị trên màn hình. |

</details>

<details>
  <summary><b>📝 2. Khi nào nên dùng ListView?</b></summary>

  Nên ưu tiên sử dụng `ListView` khi dữ liệu mang tính tuần tự theo dòng hoặc mỗi mục cần nhiều không gian theo chiều ngang:

  - **Dữ liệu dạng dòng:** Danh sách tin nhắn, feed bài viết, lịch sử giao dịch, menu cài đặt (`ListTile`).
  - **Nội dung phức tạp:** Các mục có văn bản dài, nhiều dòng mô tả, hoặc tích hợp nút hành động nằm ngang ở bên phải.
  - **Thanh điều hướng phụ:** Làm thanh cuộn ngang đơn giản như dải tag/chip lựa chọn hoặc danh sách ngang kích thước nhỏ.
</details>

<details>
  <summary><b>🔲 3. Khi nào nên dùng GridView?</b></summary>

  Nên ưu tiên sử dụng `GridView` khi nội dung có tính đồng dạng về mặt trực quan và người dùng được hưởng lợi từ việc nhìn thấy nhiều mục cùng một lúc:

  - **Hiển thị đa phương tiện:** Thư viện ảnh, album, bộ sưu tập hình minh họa.
  - **Thẻ thông tin ngắn:** Danh sách sản phẩm dạng thẻ (gồm ảnh + tên ngắn + giá), danh mục ứng dụng, bảng màu, bàn phím số.
  - **Tối ưu Responsive:** Thiết kế giao diện trên màn hình lớn (tablet, desktop) khi muốn tận dụng tối đa chiều ngang thay vì kéo dài một cột duy nhất.
</details>

<details>
  <summary><b>💡 4. Ý nghĩa của việc sử dụng Constructor `.builder`</b></summary>

  > *"For example, if your original app used a ListView.builder, swap that out for a GridView.builder. If your app has a large number of items, it's recommended to use this builder constructor to only build the item widgets that are actually visible."*

  ### Phân tích ý nghĩa đoạn trích:
  - **Dễ dàng chuyển đổi cấu trúc:** Khi chuyển giao diện từ danh sách 1 cột sang dạng lưới (chẳng hạn để thích ứng với màn hình rộng hơn), bạn chỉ cần hoán đổi `ListView.builder` thành `GridView.builder` mà không cần thay đổi tư duy quản lý dữ liệu.
  - **Tối ưu hóa hiệu năng và tài nguyên hệ thống:** 
    - Thay vì khởi tạo tất cả widget cùng một lúc ngay từ đầu (dễ gây tốn RAM và làm giật lag khung hình khi danh sách lên tới hàng trăm/hàng nghìn mục).
    - Constructor `.builder` áp dụng cơ chế **Lazy Loading**: Chỉ tạo widget cho những item thực sự nằm trong vùng nhìn thấy (visible) của màn hình (cộng thêm một vùng đệm nhỏ xung quanh viewport) và sẽ tự động tái sử dụng (recycle) hoặc hủy đi khi người dùng cuộn qua.
</details>
