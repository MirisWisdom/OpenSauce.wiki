### OS_haloceded.exe

#### ADVAPI32.dll
<details>

```cpp
AccessCheck
AddAccessAllowedAce
AllocateAndInitializeSid
DuplicateToken
FreeSid
GetLengthSid
InitializeAcl
InitializeSecurityDescriptor
IsValidSecurityDescriptor
OpenProcessToken
OpenThreadToken
RegCloseKey
RegCreateKeyExA
RegOpenKeyExA
RegQueryValueExA
RegSetValueExA
SetSecurityDescriptorDacl
SetSecurityDescriptorGroup
SetSecurityDescriptorOwner
```
</details>


#### KERNEL32.dll
<details>

```cpp
CloseHandle
CompareFileTime
CompareStringA
CompareStringW
CopyFileA
CreateDirectoryA
CreateEventA
CreateFileA
CreateFileMappingA
CreateMutexA
CreateProcessA
CreateThread
DeleteCriticalSection
DeleteFileA
DuplicateHandle
EnterCriticalSection
ExitProcess
ExitThread
FillConsoleOutputAttribute
FillConsoleOutputCharacterA
FindClose
FindFirstFileA
FindNextFileA
FindResourceExA
FlushFileBuffers
FormatMessageA
FreeConsole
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
GetDiskFreeSpaceExA
GetEnvironmentStrings
GetEnvironmentStringsW
GetExitCodeThread
GetFileAttributesA
GetFileAttributesExA
GetFileSize
GetFileTime
GetFileType
GetLastError
GetLocaleInfoA
GetLocalTime
GetModuleFileNameA
GetModuleHandleA
GetNumberOfConsoleInputEvents
GetOEMCP
GetOverlappedResult
GetPriorityClass
GetProcAddress
GetStartupInfoA
GetStdHandle
GetStringTypeA
GetStringTypeW
GetSystemInfo
GetSystemTime
GetSystemTimeAsFileTime
GetTempPathA
GetThreadPriority
GetTickCount
GetTimeFormatA
GetTimeZoneInformation
GetVersionExA
GlobalAlloc
GlobalFree
GlobalLock
GlobalMemoryStatus
GlobalReAlloc
GlobalUnlock
HeapAlloc
HeapCreate
HeapDestroy
HeapFree
HeapReAlloc
HeapSize
InitializeCriticalSection
InterlockedExchange
IsBadCodePtr
LCMapStringA
LCMapStringW
LeaveCriticalSection
LoadLibraryA
LoadResource
LocalAlloc
LocalFree
LockResource
MapViewOfFile
MoveFileA
MultiByteToWideChar
QueryPerformanceCounter
QueryPerformanceFrequency
RaiseException
ReadConsoleInputA
ReadFile
ReadFileEx
ReleaseMutex
RemoveDirectoryA
ResumeThread
RtlUnwind
SetConsoleCtrlHandler
SetConsoleCursorInfo
SetConsoleCursorPosition
SetConsoleMode
SetConsoleTitleA
SetEndOfFile
SetEnvironmentVariableA
SetErrorMode
SetEvent
SetFileAttributesA
SetFilePointer
SetFileTime
SetHandleCount
SetLastError
SetPriorityClass
SetProcessAffinityMask
SetStdHandle
SetThreadPriority
SetUnhandledExceptionFilter
Sleep
SleepEx
SystemTimeToFileTime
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
WaitForSingleObjectEx
WideCharToMultiByte
WriteConsoleA
WriteConsoleOutputCharacterA
WriteFile
```
</details>


#### ole32.dll
```cpp
CLSIDFromString
StringFromGUID2
```

#### USER32.dll
<details>

```cpp
CloseClipboard
CreateDialogIndirectParamA
DestroyWindow
DispatchMessageA
FindWindowA
GetAsyncKeyState
GetClientRect
GetClipboardData
GetCursorPos
GetDesktopWindow
GetDoubleClickTime
GetKeyState
GetWindowPlacement
GetWindowRect
IsClipboardFormatAvailable
LoadStringA
MessageBoxA
MoveWindow
MsgWaitForMultipleObjects
OpenClipboard
PeekMessageA
SetForegroundWindow
SetWindowPos
ShowCursor
ShowWindow
wsprintfA
```
</details>


#### WININET.dll (Delay)
```cpp
InternetQueryOptionA
```


#### WINMM.dll (Delay)
<details>

```cpp
timeBeginPeriod
timeEndPeriod
```
</details>


#### WS2_32.dll (Delay)
<details>

```cpp
gethostbyname
gethostname
inet_addr
inet_ntoa
recvfrom
sendto
setsockopt
socket
WSAGetLastError
WSAStartup
```
</details>


#### WSOCK32.dll (Delay)
<details>

```cpp
bind
closesocket
connect
getsockname
htonl
htons
ioctlsocket
ntohl
ntohs
recv
select
send
shutdown
WSACleanup
__WSAFDIsSet
```
</details>