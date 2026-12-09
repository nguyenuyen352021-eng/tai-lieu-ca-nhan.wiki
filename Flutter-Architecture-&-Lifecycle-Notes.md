# 📱 Flutter Architecture & Lifecycle Notes

Tài liệu tóm tắt kiến thức về cơ chế hoạt động, quản lý State và Vòng đời của `StatefulWidget` trong Flutter. Bấm vào từng mục để xem chi tiết.

---

<details>
  <summary><b>1. Bản chất của StatefulWidget & State Objects</b></summary>

  - **Tách biệt đối tượng:** `StatefulWidget` và `State` là hai đối tượng hoàn toàn riêng biệt và có vòng đời (lifecycle) khác nhau.
  - **Widgets (Tạm thời):** Là các đối tượng tạm thời (temporary), được sử dụng để dựng nên cấu trúc hiển thị của ứng dụng tại trạng thái hiện tại.
  - **State objects (Bền vững):** Ngược lại với Widget, đối tượng State tồn tại bền vững giữa các lần gọi hàm `build()`. Nhờ đó, chúng có khả năng lưu trữ và ghi nhớ thông tin một cách liên tục.
</details>

<details>
  <summary><b>2. Phạm vi sống của Root Widget (`runApp`)</b></summary>

  - **Cơ chế gắn gốc:** Hàm `runApp(MyApp())` gắn `MyApp` làm widget gốc cao nhất của toàn bộ ứng dụng. 
  - **Thời gian tồn tại:** Trừ khi ứng dụng bị đóng hoặc tắt hoàn toàn, widget gốc này sẽ không bao giờ bị tháo rời khỏi cây giao diện (widget tree).
  - **State toàn cục:** Ở trường hợp cực hạn, nếu `MyApp` là một `StatefulWidget` và nắm giữ state (hoặc quản lý các controller/store/state toàn cục ở tầng này), đối tượng `State` đó sẽ **sống xuyên suốt từ lúc mở app cho đến khi tắt app**, bất chấp mọi lần chuyển màn hình hay gọi hàm `build()`.
</details>

<details>
  <summary><b>3. Cơ chế Rebuild và Tối ưu hóa của Framework</b></summary>

  - **Quá trình Rebuild:** Khi widget cha rebuild, nó sẽ tạo ra một instance hoàn toàn mới cho các widget con (ví dụ: `ShoppingListItem`).
  - **Tại sao chi phí lại rẻ (Cheap operation)?** 
    - Việc tạo instance mới diễn ra rất nhanh và không tốn nhiều tài nguyên.
    - Flutter Framework sẽ tự động so sánh cây widget mới được dựng (`newly built widgets`) với cây widget trước đó (`previously built widgets`).
    - Nó chỉ áp dụng phần thay đổi khác biệt (`differences`) xuống lớp `RenderObject` bên dưới để vẽ lại màn hình, thay vì hủy đi và tạo lại toàn bộ.
</details>

<details>
  <summary><b>4. Vòng đời của StatefulWidget (Lifecycle)</b></summary>

  Sơ đồ chuỗi sự kiện cốt lõi:
  `createState()` ➡️ `initState()` ➡️ `didUpdateWidget()` ➡️ `dispose()`

  ### Chi tiết các giai đoạn:
  - **`createState()`:** Được gọi bởi Framework ngay khi widget được khởi tạo và đưa vào cây giao diện.
  - **Cơ chế tái sử dụng State khi cha Rebuild:**
    - Khi widget cha tiến hành rebuild, cha sẽ tạo ra một instance mới của Widget đó.
    - Tuy nhiên, Framework sẽ **tái sử dụng (reuse) instance `_TheWidgetState` cũ** đang nằm sẵn trên cây giao diện, chứ **không** gọi lại hàm `createState()` một lần nữa.
  - **`didUpdateWidget()`:** Nếu bạn muốn nhận thông báo hoặc xử lý logic mỗi khi các thuộc tính (properties) của widget cha thay đổi và truyền xuống, hãy ghi đè (override) hàm này. Hàm này cung cấp một tham số `oldWidget` giúp bạn dễ dàng so sánh widget cũ với widget hiện tại.
  - **`dispose()`:** Được gọi khi đối tượng state không còn cần thiết nữa và bị loại bỏ hoàn toàn khỏi cây giao diện. Bạn thường giải phóng bộ nhớ (clear controller, stream...) tại đây.
</details>

<details>
  <summary><b>5. Cơ chế hoạt động của `setState()`</b></summary>

  > *"Việc gọi `setState()` sẽ đánh dấu widget này là 'bẩn' (lỗi thời / cần cập nhật) và lên lịch để nó được xây dựng lại (build) vào lần tiếp theo ứng dụng cần cập nhật màn hình."*

  ### Thuật ngữ:
  - **`dirty` (Bẩn):** Chỉ một thành phần (Element / Widget tương ứng trong cây giao diện) đang chứa trạng thái cũ, chưa đồng bộ với dữ liệu mới và cần được tính toán để vẽ lại.
  - **`clean` (Sạch):** Trạng thái giao diện hiện tại hoàn toàn trùng khớp với dữ liệu đang có, không cần thực hiện thêm thao tác gì.

  ### Quy trình 4 bước thực tế khi gọi `setState()`:
  1. **Cập nhật State:** Callback bên trong `setState(() { count++; })` được thực thi để thay đổi giá trị của biến trạng thái.
  2. **Đánh dấu "dirty":** Flutter gắn cờ `dirty` cho widget/element tương ứng để ghi nhận: *"Chỗ này đã có thay đổi dữ liệu"*.
  3. **Lên lịch rebuild (Không vẽ lại ngay lập tức):** Flutter đưa widget này vào một danh sách chờ cập nhật cho khung hình (**frame**) tiếp theo. Nhờ cơ chế trì hoãn này, nếu bạn gọi `setState()` nhiều lần liên tiếp trong cùng một nhịp xử lý microtask, Flutter sẽ gộp chúng lại làm một thay vì render thừa thãi.
  4. **Build lại ở frame kế tiếp:** Đến chu kỳ render tiếp theo của màn hình, Flutter duyệt qua danh sách các phần tử đang bị gắn cờ `dirty`, gọi lại hàm `build()` của chúng để tạo cây widget mới và cập nhật lại giao diện hiển thị.
</details>
