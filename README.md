# uds

English | [简体中文](README.zh-CN.md)

Zero-GC, 100% pure-Lin bare-metal (`@NoGC` / `--bare`) Sans-IO ISO-TP (ISO 15765-2), UDS (ISO 14229-1) with an enforced read-only safety policy lock, and OBD-II (SAE J1979) diagnostic protocol library built directly on `lin-community/can`. Compiles cleanly with zero warnings across `--bare`, `--bare --target aarch64-none`, `--bare --target riscv64-none`, `wasm32-wasi`, `js-none`, `native`, `x86_64-linux`, and `x86_64-windows`. Requires Lin `>=0.22.0-rc.1`.

## Safety Boundary (`DiagnosticPolicy`)

This library is designed strictly for **lawful automotive and industrial diagnostics**:

- `DiagnosticPolicy.ReadOnly()` is the default on both client encoders and `UdsServer.NewReadOnly()`.
- State-mutating and privileged services (`0x11` ECUReset, `0x14` ClearDiagnosticInformation, `0x2E` WriteDataByIdentifier, `0x31` RoutineControl, `0x34..0x37` Download/Upload/Transfer, `0x10 0x02` ProgrammingSession) are **hard-blocked** unless explicitly enabled by caller policy.
- SecurityAccess (`0x27`) cracking or immobilizer bypass is **unconditionally blocked and not implemented**.

## Features

- **ISO-TP (`src/isotp.lin`, `@file:NoGC`, `import can`)**:
  - Sans-IO `IsoTpEndpoint` over `can.CanFrame` supporting classic CAN 2.0 (8B) and CAN-FD (up to 64B DLC framing).
  - Full PCI support: Single Frame (`SF`, classic & CAN-FD extended), First Frame (`FF`, 12-bit & 32-bit extended length), Consecutive Frame (`CF` with mod-16 sequence-number verification), and Flow Control (`FC` CTS / Wait / Overflow, Block Size `BS`, `STmin`).
  - Bounded RX/TX buffers (`4095`B default cap, configurable up to `4608`B for 32-bit extended FF testing) with `N_Bs`/`N_Cr` timeouts, `FC.Wait` cap, and `FC.Overflow` aborts.
- **UDS ISO 14229-1 (`src/uds.lin`, `@file:NoGC`)**:
  - Encoders, decoders, and Sans-IO `UdsServer` for `0x10` DiagnosticSessionControl, `0x22` ReadDataByIdentifier, `0x19` ReadDTCInformation (`0x01`/`0x02`/`0x0A`), `0x3E` TesterPresent (with `suppressPosRsp` bit `0x80`), `0x14` ClearDiagnosticInformation (policy-gated), and full `0x7F` Negative Response Code (`NRC`) table.
- **OBD-II SAE J1979 (`src/obd2.lin`, `@file:NoGC`)**:
  - Mode `01` live PIDs (`0x00` supported mask, `0x05` coolant temperature, `0x06`/`0x07` fuel trims, `0x0C` RPM, `0x0D` vehicle speed, `0x10` MAF rate, `0x11` throttle position).
  - Mode `03`/`07`/`0A` stored/pending/permanent DTC decoder with zero-alloc 5-char `P`/`C`/`B`/`U` ASCII formatting (`FormatObdDtcCode` / `ParseObdDtcCode`).
  - Mode `09` PID `0x02` 17-character ISO 3779 VIN decoder/validator.

## Usage

```toml
[dependencies]
uds = { pkg = "lin-community/uds", version = "^0.1.1" }
```

```lin
import uds

fun ReadVinDid() -> I64 {
	var server = uds.UdsServer.NewReadOnly()
	_ = server.SetDid(0xF190u16, b"1HGCM82633A004352")

	var req: Array[U8, 4608] = Array.Zero()
	var resp: Array[U8, 4608] = Array.Zero()
	let policy = uds.DiagnosticPolicy.ReadOnly()
	let n = match uds.EncodeReadDataById(policy, 0xF190u16, var req) {
		.Ok(v) => v
		.Err(_) => return 0
	}
	server.HandleRequest(req.AsSlice()[0..n], var resp)
}
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.0`) | After (`0.1.1`) | Speedup | Throughput | Alloc / op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchIsoTpClassicMultiFrame64B` | 1.6 us | 1.4 us | 1.14x | 43.1 MB/s | 0 B / 0 allocs |
| `BenchIsoTpCanFdMultiFrame256B` | 1.7 us | 1.5 us | 1.13x | 166.4 MB/s | 0 B / 0 allocs |
| `BenchUdsReadDidAndDtc` | 263.1 ns | 211.8 ns | 1.24x | 162.1 MB/s | 0 B / 0 allocs |
| `BenchObd2PidAndDtcDecode` | 106.3 ns | 85.4 ns | 1.24x | 335.0 MB/s | 0 B / 0 allocs |

## License

Apache-2.0. See [LICENSE](LICENSE).
