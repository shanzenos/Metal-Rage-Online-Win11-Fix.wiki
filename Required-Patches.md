The following page contains information on all the fixes to get the game running on Windows 11
This will be broken up into the application specific patches and the general client fixes


# Application Patches

## SizeOfImage Alignment
* Field: PE header SizeOfImage
* Original: 0x6C0CF
* Patched: 0x6D000

Windows 11 requires page-aligned SizeOfImage values.

## y0da Entry Point NOP
* Offset: 0x19213 (RVA 0x51213)
* Original: EB 1E (jmp +0x1E)
* Patched: 90 90 (NOP NOP)

This fixes a Windows 11-specific branch that skips the 32-byte XOR decryption loop, causing a crash during unpacking.

## NRV Decompressor Address
* y0da's NRV decompressor hardcodes a source address between 0x10000 and 0x3FFFFF.
* Windows 11 WoW64 reserves this range. The launcher must pre-allocate a decompression buffer at ImageBase - 0x4000 prior to execution.

## TLS Callback Skips
* y0da registers two TLS callbacks (0x1095112D and 0x10951159) which cause an access violation at address 0x0 to 0x3.
* This causes the client to freeze up, hang or delay loading times.
* Set the TLS directory's `AddressOfCallBacks` to 0 to skip these, and store callback 2 (0x5A bytes at file offset 0x19159) pre-decoded.


# General Game Client Fixes

## SEHOP Registry Override
Disable SEHOP validation for the executable to maintain compatibility with y0da's exception handling.

`HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\MetalRage.exe`
  `DisableExceptionChainValidation = 1 (DWORD)`

## D3D9Drv.dll Patch
Windows 11 WMI hangs during DxDiag hardware enumeration, causing CoCreateInstance to never return. This leads to a NULL pointer crash in FMallocWindows::Free at RVA 0x4505.

Apply a 5-byte patch at file offset 0xF040 to skip the check:
* Original: 83 EC 10 56 6A 00 8B F1
* Patched: B0 01 C2 04 00 90 90 90

This forces the DxDiag function to return TRUE immediately. Note: y0da does not CRC-check companion DLLs, making this patch safe.

## Server Redirection
Redirect the client from mr.wasabii.com.tw to a local or private environment.

Launch Parameters:
`MetalRage.exe -globalid=TW -ip=127.0.0.1 -port=9211 -age=30`

Overrides:
Set ServerIP=127.0.0.1 in both MetalRage.ini and Default.ini to ensure the internal IP (default 172.31.23.56) is fully overridden.

## Launcher Resume Loop
y0da occasionally suspends the main game thread. The custom launcher handles this and the NRV buffer allocation:

1. Applies SEHOP registry fix.
2. Allocates decompression buffer at ImageBase - 0x4000.
3. Launches MetalRage_packed.exe.
4. Monitors thread status:

Python:

`while process.is_running():
   for thread in process.threads():
      if thread.suspend_count > 0:
           thread.resume()
             time.sleep(1)`

## Display Settings Tweak
Windowed mode is required to prevent crashes on startup. 

Set `StartupFullscreen=False` in both `[WinDrv.WindowsClient]` and `[SDLDrv.SDLClient]` within `MetalRage.ini` and `Default.ini` Within the client.