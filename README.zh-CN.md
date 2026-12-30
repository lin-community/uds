# uds

[English](README.md) | 简体中文

零 GC、100% 纯 Lin 裸机（`@NoGC` / `--bare`）Sans-IO 诊断协议库，基于 `lin-community/can` 实现 ISO-TP（ISO 15765-2）、内置只读安全策略锁的 UDS（ISO 14229-1）与 OBD-II（SAE J1979）。全面零警告通过 `--bare`、`--bare --target aarch64-none`、`--bare --target riscv64-none`、`wasm32-wasi`、`js-none`、`native`、`x86_64-linux` 与 `x86_64-windows` 检查。需要 Lin `>=0.22.0-rc.1`。

## 安全边界（`DiagnosticPolicy` 只读策略锁）

本库严格面向**合法合规的汽车与工业诊断场景**：

- 客户端编码器与 `UdsServer.NewReadOnly()` 均默认启用 `DiagnosticPolicy.ReadOnly()`。
- 所有写操作与特权控制服务（`0x11` ECU 复位、`0x14` 清除故障码、`0x2E` 写入 DID、`0x31` 例程控制、`0x34..0x37` 下载/上传/传输、`0x10 0x02` 编程会话）默认**硬阻断**，仅在调用方策略显式授权后放行。
- `0x27` SecurityAccess 破解或防盗绕过**无条件禁止且绝不实现**。

## 核心特性

- **ISO-TP（`src/isotp.lin`，`@file:NoGC`，直接复用 `can`）**：
  - 基于 `can.CanFrame` 的 Sans-IO `IsoTpEndpoint`，支持经典 CAN 2.0（8 字节）与 CAN-FD（最大 64 字节 DLC 对齐）。
  - 完整 PCI 状态机：单帧（`SF`，含 CAN-FD 扩展长度）、首帧（`FF`，支持 12 位与 32 位扩展长度）、连续帧（`CF`，严格模 16 序列号校验）与流控帧（`FC` CTS / Wait / Overflow，块大小 `BS` 与帧间隔 `STmin`）。
  - 有界 RX/TX 缓冲区（默认上限 `4095` 字节，可选扩展至 `4608` 字节用于 32 位扩展 FF 测试），内置 `N_Bs`/`N_Cr` 超时、`FC.Wait` 次数上限与 `FC.Overflow` 中止。
- **UDS ISO 14229-1（`src/uds.lin`，`@file:NoGC`）**：
  - 支持 `0x10` 诊断会话控制、`0x22` 按标识符读数据（DID）、`0x19` 读取故障码信息（`0x01`/`0x02`/`0x0A`）、`0x3E` 诊断仪在线（支持 `0x80` 抑制正响应）、`0x14` 清除故障码（受策略门控）以及完整 `0x7F` 负响应码（NRC）表与 `UdsServer` 状态机。
- **OBD-II SAE J1979（`src/obd2.lin`，`@file:NoGC`）**：
  - Mode `01` 实时 PID 解析（`0x00` 支持位图、`0x05` 冷却液温度、`0x06`/`0x07` 燃油修正、`0x0C` 发动机转速、`0x0D` 车速、`0x10` 空气流量 MAF、`0x11` 节气门开度）。
  - Mode `03`/`07`/`0A` 历史/待定/永久故障码解析，支持零分配 5 字符 `P`/`C`/`B`/`U` 格式化与反向解析。
  - Mode `09` PID `0x02` 17 位 ISO 3779 车架号（VIN）校验与解码。

## 使用示例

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

## 基准测试

`lin bench --opt speed --samples 5 --time 200ms .`（`Lin 0.22.0-rc.1`，`aarch64-macos`）实测结果：

| 基准项 | 优化前（`0.1.0`） | 优化后（`0.1.1`） | 加速比 | 吞吐量 | 每次分配 |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchIsoTpClassicMultiFrame64B` | 1.6 us | 1.4 us | 1.14x | 43.1 MB/s | 0 B / 0 allocs |
| `BenchIsoTpCanFdMultiFrame256B` | 1.7 us | 1.5 us | 1.13x | 166.4 MB/s | 0 B / 0 allocs |
| `BenchUdsReadDidAndDtc` | 263.1 ns | 211.8 ns | 1.24x | 162.1 MB/s | 0 B / 0 allocs |
| `BenchObd2PidAndDtcDecode` | 106.3 ns | 85.4 ns | 1.24x | 335.0 MB/s | 0 B / 0 allocs |

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
