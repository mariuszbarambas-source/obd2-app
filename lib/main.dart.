import 'dart:async';
import 'dart:io';
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';
import 'package:flutter_bluetooth_classic_serial/flutter_bluetooth_classic.dart';
import 'package:permission_handler/permission_handler.dart';
import 'package:wakelock_plus/wakelock_plus.dart';

void main() {
  WidgetsFlutterBinding.ensureInitialized();
  runApp(const MaterialApp(debugShowCheckedModeBanner: false, home: ConnectPage()));
}

class VgateClient {
  final _bt = FlutterBluetoothClassic();
  final _buf = StringBuffer();
  StreamSubscription<BtcData>? _sub;
  Completer<String>? _waiter;

  Future<void> connect(void Function(String) onStatus) async {
    if (Platform.isAndroid) {
      final res = await [Permission.bluetoothConnect, Permission.bluetoothScan].request();
      if (res[Permission.bluetoothConnect]?.isGranted != true) {
        throw StateError('Nadaj uprawnienie Bluetooth (Urządzenia w pobliżu).');
      }
    }
    final paired = await _bt.getPairedDevices();
    final dev = paired.firstWhere(
      (d) {
        final n = (d.name ?? '').toUpperCase();
        return n.contains('V-LINK') || n.contains('VLINK') || n.contains('OBD');
      },
      orElse: () => throw StateError('Sparuj V-LINK (PIN 1234) w ustawieniach BT.'),
    );
    for (var i = 1; i <= 5; i++) {
      onStatus('Wybudzanie i łączenie ($i/5)...');
      await _sub?.cancel();
      _buf.clear();
      _sub = _bt.onDataReceived.listen((e) {
        _buf.write(e.asString());
        final s = _buf.toString();
        if (s.contains('>')) {
          _buf.clear();
          final w = _waiter;
          _waiter = null;
          if (w != null && !w.isCompleted) w.complete(s);
        }
      });
      try {
        if (await _bt.connect(dev.address)) return;
      } catch (_) {}
      await _sub?.cancel();
      if (i < 5) await Future.delayed(const Duration(seconds: 2));
    }
    throw StateError('Brak odpowiedzi z Vgate iCar2. Włącz zapłon lub przycisk na adapterze.');
  }

  Future<String> send(String cmd) async {
    if (_waiter != null && !_waiter!.isCompleted) _waiter!.complete('');
    _buf.clear();
    final c = Completer<String>();
    _waiter = c;
    await _bt.sendString(cmd.endsWith('\r') ? cmd : '$cmd\r');
    return c.future.timeout(const Duration(milliseconds: 1200), onTimeout: () {
      _waiter = null;
      return '';
    });
  }

  Future<void> disconnect() async {
    await _sub?.cancel();
    _sub = null;
    await _bt.disconnect();
  }
}

class ConnectPage extends StatefulWidget {
  const ConnectPage({super.key});
  @override
  State<ConnectPage> createState() => _ConnectPageState();
}

class _ConnectPageState extends State<ConnectPage> {
  final _client = VgateClient();
  String _status = 'Sparuj V-LINK (PIN 1234) i włącz zapłon';
  bool _busy = false;

  Future<void> _open() async {
    setState(() => _busy = true);
    try {
      await _client.connect((s) {
        if (mounted) setState(() => _status = s);
      });
      if (!mounted) return;
      await Navigator.of(context).push(
        MaterialPageRoute(builder: (_) => ShiftLightPage(send: _client.send)),
      );
      await _client.disconnect();
    } catch (e) {
      if (mounted) setState(() => _status = e.toString());
    } finally {
      if (mounted) setState(() => _busy = false);
    }
  }

  @override
  void dispose() {
    _client.disconnect();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      backgroundColor: Colors.black,
      body: Center(
        child: Padding(
          padding: const EdgeInsets.all(24),
          child: Column(
            mainAxisSize: MainAxisSize.min,
            children: [
              Text(_status, textAlign: TextAlign.center, style: const TextStyle(color: Colors.white, fontSize: 18)),
              const SizedBox(height: 20),
              ElevatedButton(onPressed: _busy ? null : _open, child: const Text('Połącz z Vgate iCar2')),
            ],
          ),
        ),
      ),
    );
  }
}

class ShiftLightPage extends StatefulWidget {
  final Future<String> Function(String) send;
  const ShiftLightPage({super.key, required this.send});
  @override
  State<ShiftLightPage> createState() => _ShiftLightPageState();
}

class _ShiftLightPageState extends State<ShiftLightPage> {
  static const _ratios = {1: 119.8, 2: 64.7, 3: 44.3, 4: 34.7, 5: 28.7};
  double _rpm = 0, _shiftRpm = 5600;
  int _speed = 0;
  int? _gear;
  bool _run = true, _landscape = true;

  @override
  void initState() {
    super.initState();
    WakelockPlus.enable();
    SystemChrome.setPreferredOrientations([DeviceOrientation.landscapeLeft, DeviceOrientation.landscapeRight]);
    _loop();
  }

  double? _parseRpm(String raw) {
    final c = raw.replaceAll(RegExp(r'\s+'), '').toUpperCase();
    final i = c.indexOf('410C');
    if (i == -1 || c.length < i + 8) return null;
    final a = int.tryParse(c.substring(i + 4, i + 6), radix: 16);
    final b = int.tryParse(c.substring(i + 6, i + 8), radix: 16);
    return (a == null || b == null) ? null : ((a * 256) + b) / 4.0;
  }

  int? _parseSpeed(String raw) {
    final c = raw.replaceAll(RegExp(r'\s+'), '').toUpperCase();
    final i = c.indexOf('410D');
    return (i == -1 || c.length < i + 6) ? null : int.tryParse(c.substring(i + 4, i + 6), radix: 16);
  }

  int? _detectGear(double rpm, int kmh) {
    if (kmh < 5 || rpm < 900) return null;
    final r = rpm / kmh;
    int? best;
    var err = double.infinity;
    for (final e in _ratios.entries) {
      final d = (r - e.value).abs() / e.value;
      if (d < err) {
        err = d;
        best = e.key;
      }
    }
    return err <= 0.12 ? best : null;
  }

  Future<void> _loop() async {
    for (final cmd in ['ATZ', 'ATE0', 'ATL0', 'ATS0', 'ATSP0']) {
      await widget.send(cmd);
    }
    while (_run && mounted) {
      final rpm = _parseRpm(await widget.send('010C1'));
      final kmh = _parseSpeed(await widget.send('010D1'));
      if (mounted && rpm != null && kmh != null) {
        setState(() {
          _rpm = rpm;
          _speed = kmh;
          _gear = _detectGear(rpm, kmh);
        });
      }
      await Future.delayed(const Duration(milliseconds: 60));
    }
  }

  @override
  void dispose() {
    _run = false;
    WakelockPlus.disable();
    SystemChrome.setPreferredOrientations(DeviceOrientation.values);
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final shouldShift = _rpm >= _shiftRpm && (_gear ?? 0) < 5;
    final bg = shouldShift
        ? Colors.red.shade700
        : (_rpm >= _shiftRpm - 500 ? Colors.amber.shade700 : Colors.black);
    final gearText = FittedBox(
      fit: BoxFit.scaleDown,
      child: Text(_gear?.toString() ?? 'N',
          style: const TextStyle(fontSize: 180, fontWeight: FontWeight.bold, color: Colors.white, height: 1.0)),
    );
    final info = Column(
      mainAxisSize: MainAxisSize.min,
      children: [
        FittedBox(
          fit: BoxFit.scaleDown,
          child: Text('${_rpm.round()} RPM',
              style: const TextStyle(fontSize: 48, fontWeight: FontWeight.w800, color: Colors.white)),
        ),
        Text('$_speed km/h', style: const TextStyle(fontSize: 26, color: Colors.white70)),
        SizedBox(
          height: 36,
          child: shouldShift
              ? const Text('ZMIEŃ BIEG',
                  style: TextStyle(fontSize: 24, fontWeight: FontWeight.w900, color: Colors.white))
              : null,
        ),
        Text('Próg: ${_shiftRpm.round()} RPM', style: const TextStyle(fontSize: 16, color: Colors.white)),
        Slider(
          value: _shiftRpm,
          min: 2500,
          max: 6200,
          divisions: 37,
          activeColor: Colors.white,
          inactiveColor: Colors.white30,
          onChanged: (v) => setState(() => _shiftRpm = v),
        ),
      ],
    );

    return Scaffold(
      backgroundColor: bg,
      body: SafeArea(
        child: Padding(
          padding: const EdgeInsets.all(16),
          child: Column(
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceBetween,
                children: [
                  IconButton(
                    onPressed: () => Navigator.of(context).pop(),
                    icon: const Icon(Icons.arrow_back, color: Colors.white),
                  ),
                  IconButton(
                    onPressed: () => setState(() => _landscape = !_landscape),
                    icon: const Icon(Icons.screen_rotation, color: Colors.white),
                  ),
                ],
              ),
              Expanded(
                child: _landscape
                    ? Row(
                        children: [
                          Expanded(flex: 2, child: Center(child: gearText)),
                          const SizedBox(width: 16),
                          Expanded(flex: 3, child: Center(child: info)),
                        ],
                      )
                    : Column(
                        mainAxisAlignment: MainAxisAlignment.center,
                        children: [Expanded(child: gearText), info],
                      ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
