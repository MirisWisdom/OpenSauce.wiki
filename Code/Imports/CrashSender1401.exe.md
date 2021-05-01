### CrashSender1401.exe

#### ADVAPI32.dll
<details>

```
RegCloseKey
RegCreateKeyExW
RegDeleteKeyW
RegDeleteValueW
RegEnumKeyExW
RegEnumValueW
RegOpenKeyExW
RegQueryInfoKeyW
RegQueryValueExW
RegSetValueExW
```
</details>


#### COMCTL32.dll
<details>

```
ImageList_Create
ImageList_Remove
ImageList_ReplaceIcon
InitCommonControlsEx
_TrackMouseEvent
```
</details>


#### COMDLG32.dll
<details>

```
GetOpenFileNameW
GetSaveFileNameW
```
</details>


#### DNSAPI.dll
<details>

```
DnsFree
DnsQuery_W
```
</details>


#### GDI32.dll
<details>

```
BitBlt
CreateCompatibleBitmap
CreateCompatibleDC
CreateDCW
CreateDIBSection
CreateFontIndirectW
CreateFontW
CreateHalftonePalette
CreatePalette
CreatePen
CreateRectRgn
CreateSolidBrush
DeleteDC
DeleteObject
GetDIBColorTable
GetDIBits
GetObjectW
GetStockObject
Polygon
RealizePalette
SelectClipRgn
SelectObject
SelectPalette
SetBkColor
SetBkMode
SetDIBits
SetLayout
SetStretchBltMode
SetTextColor
SetViewportOrgEx
StretchBlt
TextOutW
```
</details>


#### KERNEL32.dll
<details>

```
CloseHandle
CompareStringA
CompareStringW
CopyFileW
CreateDirectoryW
CreateEventW
CreateFileA
CreateFileMappingW
CreateFileW
CreateMutexW
CreateProcessW
CreateThread
CreateToolhelp32Snapshot
DebugBreak
DeleteCriticalSection
EnterCriticalSection
ExitProcess
FileTimeToLocalFileTime
FileTimeToSystemTime
FindClose
FindFirstFileW
FindNextFileW
FindResourceW
FlushFileBuffers
FlushInstructionCache
FormatMessageW
FreeEnvironmentStringsW
FreeLibrary
GetACP
GetCommandLineW
GetConsoleCP
GetConsoleMode
GetConsoleOutputCP
GetCPInfo
GetCurrentDirectoryA
GetCurrentProcess
GetCurrentProcessId
GetCurrentThreadId
GetDateFormatA
GetDriveTypeA
GetDriveTypeW
GetEnvironmentStringsW
GetExitCodeProcess
GetFileAttributesExW
GetFileAttributesW
GetFileInformationByHandle
GetFileSizeEx
GetFileType
GetFullPathNameW
GetLastError
GetLocaleInfoA
GetModuleFileNameA
GetModuleFileNameW
GetModuleHandleA
GetModuleHandleW
GetOEMCP
GetPrivateProfileStringW
GetProcAddress
GetProcessHeap
GetProcessTimes
GetStartupInfoA
GetStartupInfoW
GetStdHandle
GetStringTypeA
GetStringTypeW
GetSystemDirectoryA
GetSystemInfo
GetSystemTime
GetSystemTimeAsFileTime
GetTempFileNameW
GetTempPathW
GetTickCount
GetTimeFormatA
GetTimeZoneInformation
GetVersionExW
GlobalAlloc
GlobalFree
GlobalLock
GlobalUnlock
HeapAlloc
HeapCreate
HeapFree
HeapReAlloc
HeapSize
InitializeCriticalSection
InitializeCriticalSectionAndSpinCount
InterlockedCompareExchange
InterlockedDecrement
InterlockedIncrement
IsDebuggerPresent
IsProcessorFeaturePresent
IsValidCodePage
LCMapStringA
LCMapStringW
LeaveCriticalSection
LoadLibraryA
LoadLibraryExW
LoadLibraryW
LoadResource
lstrcmpiW
lstrcmpW
lstrlenA
lstrlenW
MapViewOfFile
MulDiv
MultiByteToWideChar
OpenFileMappingW
OpenProcess
OutputDebugStringW
Process32FirstW
Process32NextW
QueryPerformanceCounter
RaiseException
ReadFile
ReadProcessMemory
ResetEvent
RtlUnwind
SetEndOfFile
SetEnvironmentVariableA
SetEnvironmentVariableW
SetEvent
SetFilePointer
SetHandleCount
SetLastError
SetStdHandle
SetUnhandledExceptionFilter
SizeofResource
Sleep
SystemTimeToFileTime
SystemTimeToTzSpecificLocalTime
TerminateProcess
TlsAlloc
TlsFree
TlsGetValue
TlsSetValue
UnhandledExceptionFilter
UnmapViewOfFile
VirtualAlloc
VirtualFree
WaitForSingleObject
WideCharToMultiByte
WriteConsoleA
WriteConsoleW
WriteFile
WritePrivateProfileStringW
```
</details>


#### ole32.dll
<details>

```
CoCreateGuid
CoCreateInstance
CoInitialize
CoTaskMemAlloc
CoTaskMemFree
CoTaskMemRealloc
CoUninitialize
```
</details>


#### OLEAUT32.dll
<details>

```
VarDateFromStr
VarDecCmp
VarDecFromStr
VarI4FromStr
VarR8FromStr
VarUI4FromStr
```
</details>


#### PSAPI.dll
<details>

```
GetProcessMemoryInfo
```
</details>


#### RPCRT4.dll
<details>

```
RpcStringFreeA
UuidToStringA
```
</details>


#### SHELL32.dll
<details>

```
CommandLineToArgvW
ExtractIconW
ShellExecuteW
Shell_NotifyIconW
SHFileOperationW
SHGetFileInfoW
SHGetSpecialFolderPathW
```
</details>


#### USER32.dll
<details>

```
AdjustWindowRectEx
AnimateWindow
BeginPaint
CallWindowProcW
CharNextW
CharUpperW
CheckMenuRadioItem
CloseClipboard
CopyRect
CreateDialogParamW
CreateWindowExW
DefWindowProcW
DeleteMenu
DestroyIcon
DestroyMenu
DestroyWindow
DialogBoxParamW
DispatchMessageW
DrawFocusRect
DrawIcon
DrawTextExA
DrawTextExW
DrawTextW
EmptyClipboard
EnableMenuItem
EnableWindow
EndDialog
EndPaint
EnumDisplayMonitors
EnumWindows
FillRect
FlashWindow
GetActiveWindow
GetCapture
GetClassNameW
GetClientRect
GetCursorInfo
GetCursorPos
GetDC
GetDesktopWindow
GetDlgCtrlID
GetDlgItem
GetFocus
GetGuiResources
GetIconInfo
GetKeyState
GetMenu
GetMessageW
GetMonitorInfoW
GetParent
GetScrollInfo
GetSubMenu
GetSysColor
GetSysColorBrush
GetSystemMetrics
GetWindow
GetWindowLongW
GetWindowRect
GetWindowTextLengthW
GetWindowTextW
GetWindowThreadProcessId
IntersectRect
InvalidateRect
IsDialogMessageW
IsWindow
IsWindowEnabled
IsWindowVisible
KillTimer
LoadCursorW
LoadIconW
LoadImageW
LoadMenuW
LoadStringW
MapWindowPoints
MessageBoxW
MonitorFromPoint
MonitorFromWindow
MoveWindow
OffsetRect
OpenClipboard
PeekMessageW
PostMessageW
PostQuitMessage
PtInRect
RedrawWindow
ReleaseCapture
ReleaseDC
ScreenToClient
SendMessageW
SetCapture
SetClipboardData
SetCursor
SetFocus
SetMenuItemInfoW
SetProcessDefaultLayout
SetRectEmpty
SetScrollInfo
SetTimer
SetWindowLongW
SetWindowPos
SetWindowTextW
ShowWindow
SystemParametersInfoW
TrackPopupMenu
TranslateMessage
UnregisterClassA
UpdateWindow
```
</details>


#### VERSION.dll
<details>

```
GetFileVersionInfoSizeW
GetFileVersionInfoW
VerQueryValueW
```
</details>


#### WININET.dll
<details>

```
HttpEndRequestW
HttpOpenRequestW
HttpQueryInfoW
HttpSendRequestExW
InternetCloseHandle
InternetConnectW
InternetOpenW
InternetQueryOptionW
InternetReadFile
InternetSetOptionW
InternetWriteFile
```
</details>


#### WS2_32.dll
<details>

```
closesocket
connect
gethostbyaddr
gethostbyname
getservbyname
getservbyport
htonl
htons
inet_addr
inet_ntoa
ntohs
recv
send
socket
WSACleanup
WSAGetLastError
WSASetLastError
WSAStartup
```
</details>