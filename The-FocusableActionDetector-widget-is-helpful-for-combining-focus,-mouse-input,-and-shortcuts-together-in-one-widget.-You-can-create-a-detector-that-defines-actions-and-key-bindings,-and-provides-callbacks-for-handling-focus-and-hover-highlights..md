```dart
import 'package:flutter/services.dart';
import 'package:material_ui/material_ui.dart';

void main() {
  runApp(
    const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: FocusableActionDetectorDemoPage(),
    ),
  );
}

class FocusableActionDetectorDemoPage extends StatefulWidget {
  const FocusableActionDetectorDemoPage({super.key});

  @override
  State<FocusableActionDetectorDemoPage> createState() =>
      _FocusableActionDetectorDemoPageState();
}

class _FocusableActionDetectorDemoPageState
    extends State<FocusableActionDetectorDemoPage> {
  final List<String> _logs = [];

  void _addLog(String message) {
    debugPrint(message);
    setState(() {
      _logs.insert(0, '${TimeOfDay.now().format(context)} - $message');
      if (_logs.length > 50) {
        _logs.removeLast();
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Test FocusableActionDetector'),
        actions: [
          IconButton(
            tooltip: 'Xóa log',
            icon: const Icon(Icons.delete_outline),
            onPressed: () => setState(_logs.clear),
          ),
        ],
      ),
      body: Column(
        children: [
          const Padding(
            padding: EdgeInsets.all(16),
            child: Text(
              'Hướng dẫn test:\n'
              '• Nhấn phím Tab / Shift+Tab để chuyển focus qua lại giữa các widget.\n'
              '• Di chuột qua để xem hiệu ứng Hover & đổi con trỏ chuột.\n'
              '• Khi đang Focus, nhấn Enter / Space (kích hoạt mặc định) hoặc phím X (phím tắt riêng).',
              style: TextStyle(fontSize: 14, height: 1.5),
            ),
          ),
          Expanded(
            flex: 3,
            child: Center(
              child: Wrap(
                spacing: 32,
                runSpacing: 24,
                alignment: WrapAlignment.center,
                crossAxisAlignment: WrapCrossAlignment.center,
                children: [
                  // Widget 1: Mở rộng từ đoạn code mẫu của bạn
                  BasicActionDetector(
                    label: 'Logo 1 (autofocus)',
                    autofocus: true,
                    onLog: _addLog,
                  ),
                  // Widget 2: Để test di chuyển focus qua lại bằng phím Tab
                  BasicActionDetector(label: 'Logo 2', onLog: _addLog),
                  // Một nút chuẩn của Flutter để so sánh traversal
                  ElevatedButton(
                    onPressed: () => _addLog('ElevatedButton chuẩn được nhấn'),
                    child: const Text('Nút chuẩn (so sánh Tab)'),
                  ),
                ],
              ),
            ),
          ),
          const Divider(height: 1),
          // Khu vực hiển thị log trực quan
          Expanded(
            flex: 2,
            child: _logs.isEmpty
                ? const Center(child: Text('Chưa có tương tác nào.'))
                : ListView.builder(
                    itemCount: _logs.length,
                    itemBuilder: (context, index) => ListTile(
                      dense: true,
                      title: Text(
                        _logs[index],
                        style: const TextStyle(
                          fontSize: 13,
                          fontFamily: 'monospace',
                        ),
                      ),
                    ),
                  ),
          ),
        ],
      ),
    );
  }
}

/// Intent tùy chỉnh cho phím tắt riêng (ví dụ phím X)
class CustomToggleIntent extends Intent {
  const CustomToggleIntent();
}

class BasicActionDetector extends StatefulWidget {
  const BasicActionDetector({
    super.key,
    required this.label,
    required this.onLog,
    this.autofocus = false,
  });

  final String label;
  final ValueChanged<String> onLog;
  final bool autofocus;

  @override
  State<BasicActionDetector> createState() => _BasicActionDetectorState();
}

class _BasicActionDetectorState extends State<BasicActionDetector> {
  bool _hasFocus = false;
  bool _isHovered = false;
  bool _isToggled = false;

  Widget _roundedBorder() {
    return IgnorePointer(
      child: Container(
        decoration: BoxDecoration(
          borderRadius: BorderRadius.circular(14),
          border: Border.all(color: Colors.blueAccent, width: 3),
        ),
      ),
    );
  }

  @override
  Widget build(BuildContext context) {
    return Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        FocusableActionDetector(
          autofocus: widget.autofocus,
          mouseCursor: SystemMouseCursors.click,
          onFocusChange: (value) {
            setState(() => _hasFocus = value);
            widget.onLog('[${widget.label}] onFocusChange: $value');
          },
          onShowHoverHighlight: (value) {
            setState(() => _isHovered = value);
            widget.onLog('[${widget.label}] onShowHoverHighlight: $value');
          },
          // Ánh xạ thêm phím tắt X -> CustomToggleIntent
          shortcuts: const <ShortcutActivator, Intent>{
            SingleActivator(LogicalKeyboardKey.keyX): CustomToggleIntent(),
          },
          actions: <Type, Action<Intent>>{
            // Kích hoạt mặc định khi nhấn Enter hoặc Space (do WidgetsApp cung cấp sẵn shortcut)
            ActivateIntent: CallbackAction<ActivateIntent>(
              onInvoke: (intent) {
                setState(() => _isToggled = !_isToggled);
                widget.onLog(
                  '[${widget.label}] Enter hoặc Space được nhấn! (Toggled: $_isToggled)',
                );
                return null;
              },
            ),
            // Kích hoạt khi nhấn phím X
            CustomToggleIntent: CallbackAction<CustomToggleIntent>(
              onInvoke: (intent) {
                setState(() => _isToggled = !_isToggled);
                widget.onLog(
                  '[${widget.label}] Phím tắt X được nhấn! (Toggled: $_isToggled)',
                );
                return null;
              },
            ),
          },
          child: GestureDetector(
            // Vẫn hỗ trợ click chuột / chạm màn hình như một control hoàn chỉnh
            onTap: () {
              setState(() => _isToggled = !_isToggled);
              widget.onLog(
                '[${widget.label}] Được click/chạm! (Toggled: $_isToggled)',
              );
            },
            child: Stack(
              clipBehavior: Clip.none,
              children: [
                AnimatedContainer(
                  duration: const Duration(milliseconds: 150),
                  padding: const EdgeInsets.all(12),
                  decoration: BoxDecoration(
                    color: _isToggled
                        ? Colors.amber.shade100
                        : (_isHovered
                              ? Colors.indigo.shade50
                              : Colors.grey.shade100),
                    borderRadius: BorderRadius.circular(10),
                  ),
                  child: const FlutterLogo(size: 80),
                ),
                // Viền highlight âm (-4) khi widget có focus
                if (_hasFocus)
                  Positioned(
                    left: -4,
                    top: -4,
                    bottom: -4,
                    right: -4,
                    child: _roundedBorder(),
                  ),
              ],
            ),
          ),
        ),
        const SizedBox(height: 8),
        Text(
          widget.label,
          style: TextStyle(
            fontWeight: _hasFocus ? FontWeight.bold : FontWeight.normal,
            color: _hasFocus ? Colors.blueAccent : Colors.black87,
          ),
        ),
      ],
    );
  }
}

```