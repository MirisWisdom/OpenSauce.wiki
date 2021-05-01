### OS_Sapien.exe

#### ADVAPI.dll
<details>

```cpp
GetUserNameA
GetUserNameW
RegCloseKey
RegCreateKeyExA
RegDeleteKeyA
RegDeleteValueA
RegEnumKeyExA
RegOpenKeyA
RegOpenKeyExA
RegQueryInfoKeyA
RegQueryValueA
RegQueryValueExA
RegSetValueA
RegSetValueExA
```
</details>


#### comdlg32.dll
<details>

```cpp
ChooseColorA
GetOpenFileNameA
GetSaveFileNameA
```
</details>


#### COMCTL32.dll
<details>

```cpp
CreateMappedBitmap
CreateStatusWindowA
ImageList_AddMasked
ImageList_Create
ImageList_Destroy
ImageList_Draw
ImageList_GetImageCount
ImageList_LoadImageA
ImageList_ReplaceIcon
InitCommonControlsEx
```
</details>


#### DSOUND.dll
<details>

```cpp
GetDeviceID
```
</details>


#### GDI32.dll
<details>

```cpp
BitBlt
CreateBitmap
CreateCompatibleBitmap
CreateCompatibleDC
CreateDIBSection
CreateFontIndirectA
CreatePatternBrush
CreatePen
CreateSolidBrush
DeleteDC
DeleteObject
ExtTextOutA
GetBkColor
GetDeviceCaps
GetDeviceGammaRamp
GetObjectA
GetStockObject
GetTextColor
PatBlt
Rectangle
SelectObject
SetBkColor
SetBkMode
SetBrushOrgEx
SetDeviceGammaRamp
SetTextColor
SetViewportOrgEx
TextOutA
```
</details>


#### imagehlp.dll
<details>

```cpp
UnDecorateSymbolName
```
</details>


#### KERNEL32.dll
<details>

```cpp
CloseHandle
CompareStringA
CompareStringW
CopyFileA
CreateDirectoryA
CreateFileA
CreateFileMappingA
CreateFileW
CreateMutexA
CreateProcessA
CreateThread
DebugBreak
DeleteCriticalSection
DeleteFileA
DeleteFileW
EnterCriticalSection
EnumResourceNamesA
EnumSystemLocalesA
ExitProcess
ExitThread
FatalAppExitA
FileTimeToLocalFileTime
FileTimeToSystemTime
FillConsoleOutputAttribute
FillConsoleOutputCharacterA
FindClose
FindFirstFileA
FindNextFileA
FindResourceA
FindResourceExA
FindResourceW
FlushFileBuffers
FlushInstructionCache
FormatMessageA
FreeEnvironmentStringsA
FreeEnvironmentStringsW
FreeLibrary
GetACP
GetCommandLineA
GetConsoleCursorInfo
GetConsoleScreenBufferInfo
GetCPInfo
GetCurrentDirectoryA
GetCurrentProcess
GetCurrentProcessId
GetCurrentThread
GetCurrentThreadId
GetDateFormatA
GetDriveTypeA
GetEnvironmentStrings
GetEnvironmentStringsW
GetExitCodeProcess
GetExitCodeThread
GetFileAttributesA
GetFileAttributesExA
GetFileAttributesW
GetFileInformationByHandle
GetFileSize
GetFileTime
GetFileType
GetFullPathNameA
GetLastError
GetLocaleInfoA
GetLocaleInfoW
GetLocalTime
GetLogicalDrives
GetModuleFileNameA
GetModuleHandleA
GetNumberOfConsoleInputEvents
GetOEMCP
GetPriorityClass
GetProcAddress
GetProcessHeap
GetStartupInfoA
GetStdHandle
GetStringTypeA
GetStringTypeW
GetSystemInfo
GetSystemTimeAsFileTime
GetTempFileNameA
GetTempPathA
GetThreadContext
GetThreadLocale
GetThreadPriority
GetTickCount
GetTimeFormatA
GetTimeZoneInformation
GetUserDefaultLCID
GetVersionExA
GetVolumeInformationA
GlobalAlloc
GlobalFree
GlobalLock
GlobalMemoryStatus
GlobalReAlloc
GlobalSize
GlobalUnlock
HeapAlloc
HeapCreate
HeapDestroy
HeapFree
HeapReAlloc
HeapSize
InitializeCriticalSection
InterlockedDecrement
InterlockedExchange
InterlockedIncrement
IsBadCodePtr
IsBadReadPtr
IsBadWritePtr
IsDBCSLeadByte
IsProcessorFeaturePresent
IsValidCodePage
IsValidLocale
LCMapStringA
LCMapStringW
LeaveCriticalSection
LoadLibraryA
LoadLibraryExA
LoadResource
LocalFree
LockResource
lstrcmpA
lstrcmpiA
lstrcpyA
lstrcpynA
lstrcpynW
lstrlenA
lstrlenW
MapViewOfFile
MoveFileA
MulDiv
MultiByteToWideChar
OutputDebugStringA
PeekNamedPipe
QueryPerformanceCounter
QueryPerformanceFrequency
RaiseException
ReadConsoleInputA
ReadFile
ReleaseMutex
RemoveDirectoryA
ResumeThread
RtlUnwind
SetConsoleCtrlHandler
SetConsoleCursorInfo
SetConsoleCursorPosition
SetCurrentDirectoryA
SetEndOfFile
SetEnvironmentVariableA
SetErrorMode
SetFileAttributesA
SetFilePointer
SetHandleCount
SetLastError
SetPriorityClass
SetStdHandle
SetThreadLocale
SetThreadPriority
SetUnhandledExceptionFilter
SizeofResource
Sleep
TerminateProcess
TerminateThread
TlsAlloc
TlsFree
TlsGetValue
TlsSetValue
UnhandledExceptionFilter
UnmapViewOfFile
VirtualAlloc
VirtualFree
VirtualProtect
VirtualQuery
WaitForSingleObject
WideCharToMultiByte
WriteConsoleA
WriteConsoleOutputCharacterA
WriteFile
```
</details>


#### ole32.dll
<details>

```cpp
CLSIDFromString
CoCreateGuid
CoCreateInstance
CoInitialize
CoTaskMemAlloc
CoTaskMemFree
CoTaskMemRealloc
CoUninitialize
OleInitialize
OleUninitialize
StringFromGUID2
```
</details>


#### OLEAUT32.dll
<details>

```cpp
SysFreeString
VariantClear
VariantInit
VarUI4FromStr
```
</details>


#### SHELL32.dll
<details>

```cpp
ShellExecuteA
```
</details>


#### SHLWAPI.dll
<details>

```cpp
PathRelativePathToA
```
</details>


#### USER32.dll
<details>

```cpp
AdjustWindowRect
AdjustWindowRectEx
BeginPaint
BringWindowToTop
CallNextHookEx
CallWindowProcA
CharLowerA
CharNextA
CharUpperA
ClientToScreen
CloseClipboard
CopyRect
CreateDialogParamA
CreatePopupMenu
CreateWindowExA
DefFrameProcA
DefMDIChildProcA
DefWindowProcA
DestroyMenu
DestroyWindow
DialogBoxIndirectParamA
DialogBoxParamA
DispatchMessageA
DrawEdge
DrawFocusRect
DrawFrameControl
DrawMenuBar
DrawTextA
DrawTextExA
DrawTextW
EnableMenuItem
EnableWindow
EndDialog
EndPaint
EnumChildWindows
FillRect
FindWindowA
FrameRect
GetActiveWindow
GetAsyncKeyState
GetCapture
GetClassInfoExA
GetClassNameA
GetClientRect
GetClipboardData
GetCursorPos
GetDC
GetDesktopWindow
GetDlgCtrlID
GetDlgItem
GetDlgItemInt
GetDlgItemTextA
GetDoubleClickTime
GetFocus
GetKeyState
GetMenuItemCount
GetMenuItemInfoA
GetMenuStringA
GetMessageA
GetMessagePos
GetParent
GetPropA
GetScrollInfo
GetSubMenu
GetSysColor
GetSysColorBrush
GetSystemMetrics
GetWindow
GetWindowDC
GetWindowLongA
GetWindowRect
GetWindowTextA
GetWindowTextLengthA
GetWindowThreadProcessId
InflateRect
InsertMenuItemA
InvalidateRect
IsChild
IsClipboardFormatAvailable
IsDialogMessageA
IsDlgButtonChecked
IsMenu
IsWindow
IsWindowEnabled
IsWindowVisible
LoadAcceleratorsA
LoadBitmapA
LoadCursorA
LoadIconA
LoadImageA
LoadMenuA
LoadStringA
LoadStringW
MapWindowPoints
MessageBeep
MessageBoxA
ModifyMenuA
mouse_event
MoveWindow
OffsetRect
OpenClipboard
PeekMessageA
PostMessageA
PostQuitMessage
PtInRect
RedrawWindow
RegisterClassExA
RegisterWindowMessageA
ReleaseCapture
ReleaseDC
RemovePropA
ScreenToClient
ScrollWindowEx
SendDlgItemMessageA
SendMessageA
SetCapture
SetClassLongA
SetCursor
SetCursorPos
SetDlgItemInt
SetDlgItemTextA
SetFocus
SetMenu
SetMenuDefaultItem
SetMenuItemInfoA
SetPropA
SetRectEmpty
SetScrollInfo
SetScrollPos
SetWindowLongA
SetWindowPos
SetWindowsHookExA
SetWindowTextA
ShowCursor
ShowWindow
SystemParametersInfoA
TrackPopupMenuEx
TranslateAcceleratorA
TranslateMDISysAccel
TranslateMessage
UnhookWindowsHookEx
UnregisterClassA
UpdateWindow
WindowFromPoint
wsprintfA
wvsprintfA
```
</details>


#### VERSION.dll
<details>

```cpp
GetFileVersionInfoA
GetFileVersionInfoSizeA
VerQueryValueA
```
</details>


#### vorbisfile.dll
<details>

```cpp
ov_clear
ov_crosslap
ov_open_callbacks
ov_read
```
</details>


#### WINMM.dll
<details>

```cpp
timeBeginPeriod
timeEndPeriod
```
</details>


#### WS2_32.dll
<details>

```cpp
bind
closesocket
gethostbyaddr
gethostbyname
gethostname
getsockname
getsockopt
htonl
htons
inet_addr
inet_ntoa
ioctlsocket
ntohl
ntohs
recvfrom
select
sendto
setsockopt
socket
WSACleanup
WSAGetLastError
WSAStartup
```
</details>