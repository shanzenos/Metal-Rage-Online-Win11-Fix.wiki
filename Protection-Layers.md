# Protection Layers

## y0da Protector (v1.03.x)
* Packing: NRV compression + XOR encryption (key 0x21).
* CRC: Monitors the .text section of MetalRage.exe. Modifications cause a crash within ~5 seconds.
* Anti-Debug: Checks BeingDebugged, IsDebuggerPresent, and ProcessDebugPort.
* Thread Ops: High-frequency NtQueryInformationThread calls (~230k/2min).

(Do not terminate y0da's monitor threads; game code relies on runtime services in the .Jeus section.)

## Themida Protection
ZNetwork.dll is protected by two Themida versions (2009 and 2010), handling import virtualization and code integrity. This prevents ws2_32.dll proxying and standard injection techniques.

## xsigncode and Anti-Attach
* xsign: Intercepts File I/O
* Anti-Attach: Detects and blocks runtime debuggers