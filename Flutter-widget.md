# Tùy chỉnh hành vi của con trỏ chuột trong Flutter với `Listener`

Widget `Listener` cho phép lắng nghe trực tiếp các sự kiện con trỏ thô (`PointerEvent`) trong Flutter, hỗ trợ bắt tín hiệu cuộn chuột/trackpad qua `onPointerSignal` (`PointerScrollEvent`) mà không can thiệp vào hệ thống tranh chấp cử chỉ (`GestureArena`).

---

## Mục lục

- [1. `Listener` và `onPointerSignal` dùng để làm gì?](#1-listener-và-onpointersignal-dùng-để-làm-gì)
- [2. Các lưu ý quan trọng](#2-các-lưu-ý-quan-trọng)
  - [Nguồn phát sinh `PointerScrollEvent`](#nguồn-phát-sinh-pointerscrollevent)
  - [Hành vi `hitTestBehavior`](#hành-vi-hittestbehavior)
  - [Tương tác với `GestureArena` và thao tác cuộn của `ListView`](#tương-tác-với-gesturearena-và-thao-tác-cuộn-của-listview)
  - [Hiệu năng callback tần suất cao](#hiệu-năng-callback-tần-suất-cao)
  - [Ghi log và ràng buộc layout của `ListView`](#ghi-log-và-ràng-buộc-layout-của-listview)
  - [Sự phụ thuộc nền tảng của `scrollDelta`](#sự-phụ-thuộc-nền-tảng-của-scrolldelta)
- [3. Ví dụ minh họa](#3-ví-dụ-minh-họa)

---

## 1. `Listener` và `onPointerSignal` dùng để làm gì?

`Listener` là widget tầng thấp (*low-level*) trong Flutter dùng để theo dõi trực tiếp các sự kiện con trỏ đi qua cây widget con:

- `onPointerDown`: Nhấn xuống.
- `onPointerMove`: Di chuyển.
- `onPointerUp`: Nhả ra.
- `onPointerCancel`: Hủy thao tác.
- `onPointerHover`: Di chuột khi không nhấn nút.
- `onPointerPanZoomStart` / `onPointerPanZoomUpdate` / `onPointerPanZoomEnd`: Thao tác đa điểm trên trackpad.
- `onPointerSignal`: Tín hiệu con trỏ đặc biệt, tiêu biểu là `PointerScrollEvent` khi cuộn bằng con lăn chuột hoặc trackpad.

Khi kết hợp `onPointerSignal` với `PointerScrollEvent` bọc quanh `ListView`, bạn có thể:

- Đọc độ dịch chuyển cuộn (`scrollDelta`) theo trục ngang (`.dx`) hoặc trục dọc (`.dy`) từ chuột hoặc trackpad.
- Theo dõi hoặc can thiệp sớm vào hành vi cuộn/con trỏ mà không cần dùng `GestureDetector`.

---

## 2. Các lưu ý quan trọng

### Nguồn phát sinh `PointerScrollEvent`

- `PointerScrollEvent` chủ yếu xuất hiện khi cuộn bằng **con lăn chuột** hoặc **trackpad** (trên Desktop, Web, hoặc một số trình giả lập có phát tín hiệu pointer scroll).
- Thao tác **vuốt cảm ứng bằng ngón tay** trên điện thoại hoặc máy tính bảng thường đi theo luồng kéo/cuộn thông thường thay vì `PointerScrollEvent`.

### Hành vi `hitTestBehavior`

- Giá trị mặc định là `HitTestBehavior.deferToChild`: `Listener` chỉ bắt sự kiện khi widget con bên trong (hoặc vùng hit-test của chúng) nhận sự kiện.
- Nếu `ListView` có ít item hoặc có khoảng trống chưa lấp đầy vùng `Listener`, hãy cân nhắc `HitTestBehavior.translucent` hoặc `HitTestBehavior.opaque` tùy mục đích sử dụng và kiểm tra tác động lên các widget phía sau/xung quanh.

### Tương tác với `GestureArena` và thao tác cuộn của `ListView`

- `Listener` chỉ quan sát sự kiện con trỏ đi qua và **không tham gia `GestureArena`** như `GestureDetector`, nên `ListView` bên trong vẫn cuộn bình thường.
- Lồng nhiều `Listener` hoặc thực hiện tác vụ nặng bên trong callback có thể làm giảm độ mượt khi cuộn.

### Hiệu năng callback tần suất cao

- `onPointerSignal` (cũng như `onPointerMove`, `onPointerHover`, `onPointerPanZoomUpdate`) có thể bắn liên tục với tần suất cao khi lăn chuột hoặc vuốt trackpad mượt.
- Giữ logic trong callback gọn nhẹ; tránh gọi `setState` không cần thiết hoặc cân nhắc lọc/gộp dữ liệu (*throttle* / *debounce*) khi cập nhật giao diện.

### Ghi log và ràng buộc layout của `ListView`

- Trong code thực tế, ưu tiên `debugPrint` (hoặc bỏ log) thay vì `print` liên tục vì log dày đặc khi cuộn có thể làm chậm console và DevTools.
- Đảm bảo `ListView` có đủ nội dung hoặc kích thước để cuộn rõ ràng. Nếu lồng `ListView` trong `Column` hoặc `SingleChildScrollView`, cần kiểm soát ràng buộc chiều cao (`Expanded`, `shrinkWrap`, ...) để tránh lỗi layout.

### Sự phụ thuộc nền tảng của `scrollDelta`

- Độ lớn và dấu của `scrollDelta.dx` / `scrollDelta.dy` thay đổi theo hướng cuộn, cài đặt hệ thống (ví dụ *Natural scrolling* trên macOS), thiết bị đầu vào và nền tảng (Web, macOS, Windows, Linux). Không giả định một giá trị cố định cho mọi môi trường.

---

## 3. Ví dụ minh họa
<img width="1871" height="552" alt="Screenshot 2026-12-09 at 16 04 27" src="https://github.com/user-attachments/assets/cfda52a2-9a92-4237-bd16-4b8c4cd984a3" />
```dart
import 'package:flutter/gestures.dart';
import 'package:flutter/material.dart';

class AllListenerEventsPage extends StatefulWidget {
  const AllListenerEventsPage({super.key});

  @override
  State<AllListenerEventsPage> createState() => _AllListenerEventsPageState();
}

class _AllListenerEventsPageState extends State<AllListenerEventsPage> {
  final List<String> _logs = [];
  String _action = 'Sẵn sàng tương tác';
  int _pressedButtons = 0;
  int _moveCount = 0;
  int _hoverCount = 0;
  int _panZoomUpdateCount = 0;

  String _buttonName(int buttons) {
    final names = <String>[];
    if (buttons & kPrimaryMouseButton != 0) names.add('chuột trái');
    if (buttons & kSecondaryMouseButton != 0) names.add('chuột phải');
    if (buttons & kMiddleMouseButton != 0) names.add('chuột giữa');
    return names.isEmpty ? 'con trỏ' : names.join(' + ');
  }

  void _addLog(
    String message, {
    required String action,
    bool throttleHighFreq = false,
  }) {
    debugPrint(message);
    if (!mounted) return;
    if (action != _action) {
      setState(() => _action = action);
    }
    if (throttleHighFreq) return;

    setState(() {
      _logs.insert(0, message);
      if (_logs.length > 100) {
        _logs.removeLast();
      }
    });
  }

  String _fmtOffset(Offset o) =>
      '(${o.dx.toStringAsFixed(1)}, ${o.dy.toStringAsFixed(1)})';

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Test Tất Cả Sự Kiện Của Listener'),
        actions: [
          IconButton(
            onPressed: () {
              setState(() {
                _logs.clear();
                _action = 'Sẵn sàng tương tác';
                _moveCount = 0;
                _hoverCount = 0;
                _panZoomUpdateCount = 0;
              });
            },
            icon: const Icon(Icons.delete_outline),
            tooltip: 'Xóa log',
          ),
        ],
      ),
      body: Column(
        children: [
          // Vùng lắng nghe toàn bộ sự kiện con trỏ
          Expanded(
            flex: 3,
            child: Listener(
              behavior: HitTestBehavior.opaque,
              onPointerDown: (event) {
                _pressedButtons = event.buttons;
                _addLog(
                  'onPointerDown | pointer=${event.pointer} | kind=${event.kind.name} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đang nhấn ${_buttonName(event.buttons)}',
                );
              },
              onPointerMove: (event) {
                _moveCount++;
                _addLog(
                  'onPointerMove (#$_moveCount) | pointer=${event.pointer} | delta=${_fmtOffset(event.delta)} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đang kéo ${_buttonName(event.buttons)}',
                  throttleHighFreq: _moveCount % 15 != 0,
                );
              },
              onPointerUp: (event) {
                _addLog(
                  'onPointerUp | pointer=${event.pointer} | kind=${event.kind.name} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đã thả ${_buttonName(_pressedButtons)}',
                );
              },
              onPointerCancel: (event) {
                _addLog(
                  'onPointerCancel | pointer=${event.pointer} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đã hủy thao tác',
                );
              },
              onPointerHover: (event) {
                _hoverCount++;
                _addLog(
                  'onPointerHover (#$_hoverCount) | kind=${event.kind.name} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đang di chuột',
                  throttleHighFreq: _hoverCount % 25 != 0,
                );
              },
              onPointerPanZoomStart: (event) {
                _addLog(
                  'onPointerPanZoomStart | pointer=${event.pointer} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Bắt đầu thao tác trackpad',
                );
              },
              onPointerPanZoomUpdate: (event) {
                _panZoomUpdateCount++;
                _addLog(
                  'onPointerPanZoomUpdate (#$_panZoomUpdateCount) | panDelta=${_fmtOffset(event.panDelta)} | scale=${event.scale.toStringAsFixed(2)} | rot=${event.rotation.toStringAsFixed(2)}',
                  action: event.scale != 1
                      ? 'Đang thu phóng bằng trackpad'
                      : event.rotation != 0
                          ? 'Đang xoay bằng trackpad'
                          : 'Đang cuộn bằng trackpad',
                  throttleHighFreq: _panZoomUpdateCount % 10 != 0,
                );
              },
              onPointerPanZoomEnd: (event) {
                _addLog(
                  'onPointerPanZoomEnd | pointer=${event.pointer} | pos=${_fmtOffset(event.localPosition)}',
                  action: 'Đã kết thúc thao tác trackpad',
                );
              },
              onPointerSignal: (event) {
                if (event is PointerScrollEvent) {
                  _addLog(
                    'onPointerSignal [Scroll] | scrollDelta=${_fmtOffset(event.scrollDelta)} | pos=${_fmtOffset(event.localPosition)}',
                    action: event.scrollDelta.dy != 0
                        ? (event.scrollDelta.dy > 0
                            ? 'Đang cuộn xuống'
                            : 'Đang cuộn lên')
                        : (event.scrollDelta.dx > 0
                            ? 'Đang cuộn sang phải'
                            : 'Đang cuộn sang trái'),
                  );
                } else {
                  _addLog(
                    'onPointerSignal [${event.runtimeType}] | pos=${_fmtOffset(event.localPosition)}',
                    action: 'Tín hiệu con trỏ',
                  );
                }
              },
              child: Container(
                width: double.infinity,
                margin: const EdgeInsets.all(12),
                decoration: BoxDecoration(
                  color: Colors.indigo.shade50,
                  border: Border.all(color: Colors.indigo.shade300, width: 2),
                  borderRadius: BorderRadius.circular(12),
                ),
                child: Center(
                  child: SingleChildScrollView(
                    padding: const EdgeInsets.all(16),
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: [
                        const Icon(Icons.mouse, size: 36, color: Colors.indigo),
                        const SizedBox(height: 12),
                        Text(
                          _action,
                          key: const ValueKey('current-pointer-action'),
                          textAlign: TextAlign.center,
                          style: const TextStyle(
                            fontSize: 24,
                            fontWeight: FontWeight.bold,
                            color: Colors.indigo,
                          ),
                        ),
                        const SizedBox(height: 16),
                        const Text(
                          'Tương tác trong vùng này:\n'
                          '• Chạm / nhấn giữ / kéo / thả\n'
                          '• Di chuột (chuột/trackpad)\n'
                          '• Cuộn con lăn chuột hoặc trackpad\n'
                          '• Chụm/xoay/kéo đa điểm bằng trackpad (PanZoom)',
                          textAlign: TextAlign.center,
                          style: TextStyle(fontSize: 15, height: 1.5),
                        ),
                      ],
                    ),
                  ),
                ),
              ),
            ),
          ),

          const Divider(height: 1),

          // Danh sách log sự kiện
          Expanded(
            flex: 2,
            child: _logs.isEmpty
                ? const Center(
                    child: Text('Chưa có sự kiện nào được ghi nhận.'),
                  )
                : ListView.builder(
                    itemCount: _logs.length,
                    itemBuilder: (context, index) {
                      return ListTile(
                        dense: true,
                        title: Text(
                          _logs[index],
                          style: const TextStyle(
                            fontSize: 12,
                            fontFamily: 'monospace',
                          ),
                        ),
                      );
                    },
                  ),


          ),
        ],
      ),
    );
  }
}
```