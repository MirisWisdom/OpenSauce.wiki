### OpenSauce.dll

#### CrashRpt1401.dll
<details>

```cpp
crAddFile2A
crAddPropertyA
crGenerateErrorReport
crGetLastErrorMsgA
crInstallA
crSetCrashCallbackA
crUninstall
```
</details>


#### d3dx9_43.dll
<details>

```cpp
D3DXCreateEffect
D3DXCreateEffectCompiler
D3DXCreateFontIndirectA
D3DXCreateTextureFromFileA
D3DXCreateTextureFromFileInMemoryEx
D3DXGetPixelShaderProfile
D3DXGetShaderVersion
D3DXMatrixMultiply
D3DXMatrixOrthoLH
D3DXMatrixTranslation
D3DXSaveSurfaceToFileA
```
</details>


#### faultrep.dll
<details>

```cpp
ReportFault
```
</details>


#### KERNEL32.dll
<details>

```cpp
CloseHandle
CreateDirectoryA
CreateFileA
CreateFileMappingA
CreateMutexA
CreateThread
DecodePointer
DeleteCriticalSection
DeleteFileA
EncodePointer
EnterCriticalSection
FindClose
FindFirstFileA
FindFirstFileExA
FindNextFileA
FindResourceA
FormatMessageA
FreeLibrary
GetCommandLineA
GetCurrentDirectoryA
GetCurrentProcess
GetCurrentProcessId
GetCurrentThreadId
GetExitCodeThread
GetFileAttributesA
GetFileSize
GetLastError
GetModuleHandleA
GetOverlappedResult
GetProcAddress
GetSystemDirectoryA
GetSystemInfo
GetSystemTimeAsFileTime
GetThreadContext
GetTickCount
GlobalAlloc
GlobalFree
GlobalLock
GlobalReAlloc
GlobalUnlock
InitializeCriticalSection
IsDebuggerPresent
IsProcessorFeaturePresent
LeaveCriticalSection
LoadLibraryA
LoadResource
LockResource
MapViewOfFile
OpenThread
OutputDebugStringA
QueryPerformanceCounter
QueryPerformanceFrequency
ReadFile
ReleaseMutex
RemoveDirectoryA
ResumeThread
SetFilePointer
Sleep
SuspendThread
UnmapViewOfFile
VirtualFree
VirtualProtect
WaitForSingleObject
WriteFile
```
</details>


#### MSVCP120.dll
<details> 

```cpp
_Thrd_current
_Thrd_equal
_Thrd_join
__int64 const std::_BADOFF
char const * __cdecl std::_Syserror_map(int)
char const * __cdecl std::_Winerror_map(int)
class std::basic_istream<char,struct std::char_traits<char> > & __cdecl std::ws(class std::basic_istream<char,struct std::char_traits<char> > &)
const std::basic_istream<char,struct std::char_traits<char> >::`vftable'
const std::basic_ostream<char,struct std::char_traits<char> >::`vftable'
private: static class std::locale::_Locimp * __cdecl std::locale::_Getgloballocale(void)
private: static class std::locale::_Locimp * __cdecl std::locale::_Init(bool)
protected: __thiscall std::basic_ios<char,struct std::char_traits<char> >::basic_ios<char,struct std::char_traits<char> >(void)
protected: __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::basic_streambuf<char,struct std::char_traits<char> >(void)
protected: char * __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Pninc(void)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::showmanyc(void)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::xsgetn(char *,__int64)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::xsputn(char const *,__int64)
protected: virtual class std::basic_streambuf<char,struct std::char_traits<char> > * __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::setbuf(char *,__int64)
protected: virtual int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sync(void)
protected: virtual int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::uflow(void)
protected: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::imbue(class std::locale const &)
protected: void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Init(void)
protected: void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::setg(char *,char *,char *)
public: __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sputn(char const *,__int64)
public: __thiscall std::_Lockit::_Lockit(int)
public: __thiscall std::_Lockit::~_Lockit(void)
public: __thiscall std::_Pad::_Pad(void)
public: __thiscall std::_Pad::~_Pad(void)
public: __thiscall std::basic_iostream<char,struct std::char_traits<char> >::basic_iostream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *)
public: __thiscall std::basic_istream<char,struct std::char_traits<char> >::basic_istream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *,bool)
public: __thiscall std::basic_ostream<char,struct std::char_traits<char> >::basic_ostream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *,bool)
public: __thiscall std::locale::id::operator unsigned int(void)
public: bool __thiscall std::codecvt_base::always_noconv(void)const
public: char __thiscall std::basic_ios<char,struct std::char_traits<char> >::widen(char)const
public: char const * __thiscall std::ctype<wchar_t>::widen(char const *,char const *,wchar_t *)const
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(bool &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(class std::basic_istream<char,struct std::char_traits<char> > & (__cdecl*)(class std::basic_istream<char,struct std::char_traits<char> > &))
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(double &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(float &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(int &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(long &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(short &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(unsigned int &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(unsigned long &)
public: class std::basic_istream<char,struct std::char_traits<char> > & __thiscall std::basic_istream<char,struct std::char_traits<char> >::operator>>(unsigned short &)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::flush(void)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(bool)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(class std::basic_ostream<char,struct std::char_traits<char> > & (__cdecl*)(class std::basic_ostream<char,struct std::char_traits<char> > &))
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(double)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(float)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(int)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(long)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(short)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(unsigned int)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(unsigned long)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::operator<<(unsigned short)
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::put(char)
public: class std::locale __thiscall std::basic_ios<char,struct std::char_traits<char> >::imbue(class std::locale const &)
public: class std::locale __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::getloc(void)const
public: int __thiscall std::basic_istream<char,struct std::char_traits<char> >::get(void)
public: int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sbumpc(void)
public: int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sgetc(void)
public: int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sputc(char)
public: int __thiscall std::codecvt<char,char,int>::in(int &,char const *,char const *,char const * &,char *,char *,char * &)const
public: int __thiscall std::codecvt<char,char,int>::out(int &,char const *,char const *,char const * &,char *,char *,char * &)const
public: int __thiscall std::codecvt<char,char,int>::unshift(int &,char *,char *,char * &)const
public: static class std::locale::id std::codecvt<char,char,int>::id
public: static class std::locale::id std::ctype<wchar_t>::id
public: static unsigned int __cdecl std::codecvt<char,char,int>::_Getcat(class std::locale::facet const * *,class std::locale const *)
public: static unsigned int __cdecl std::ctype<wchar_t>::_Getcat(class std::locale::facet const * *,class std::locale const *)
public: virtual __thiscall std::basic_ios<char,struct std::char_traits<char> >::~basic_ios<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_iostream<char,struct std::char_traits<char> >::~basic_iostream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_istream<char,struct std::char_traits<char> >::~basic_istream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_ostream<char,struct std::char_traits<char> >::~basic_ostream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::~basic_streambuf<char,struct std::char_traits<char> >(void)
public: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Lock(void)
public: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Unlock(void)
public: void __thiscall std::_Container_base0::_Orphan_all(void)
public: void __thiscall std::_Pad::_Launch(struct _Thrd_imp_t *)
public: void __thiscall std::_Pad::_Release(void)
public: void __thiscall std::basic_ios<char,struct std::char_traits<char> >::clear(int,bool)
public: void __thiscall std::basic_ios<char,struct std::char_traits<char> >::setstate(int,bool)
public: void __thiscall std::basic_ostream<char,struct std::char_traits<char> >::_Osfx(void)
public: wchar_t const * __thiscall std::ctype<wchar_t>::narrow(wchar_t const *,wchar_t const *,char,char *)const
struct _iobuf * __cdecl std::_Fiopen(char const *,int,int)
void __cdecl std::_Throw_Cpp_error(int)
void __cdecl std::_Xbad_alloc(void)
void __cdecl std::_Xbad_function_call(void)
void __cdecl std::_Xlength_error(char const *)
void __cdecl std::_Xout_of_range(char const *)
```
</details>


#### MSVCR120.dll
<details>

```cpp
abort
asctime
asctime_s
atof
atoi
bsearch_s
ceil
fclose
ferror
fflush
fgetc
fgetpos
floor
fopen
fopen_s
fprintf
fputc
fread
free
fseek
fsetpos
ftell
fwrite
isalnum
isalpha
isdigit
isspace
iswprint
malloc
memchr
memcpy
memcpy_s
memmove
memset
printf_s
public: bool __thiscall type_info::operator==(class type_info const &)const 
public: char const * __thiscall type_info::name(struct __type_info_node *)const 
public: virtual __thiscall type_info::~type_info(void)
qsort_s
rand
realloc
remove
rewind
setvbuf
sprintf
sprintf_s
srand
sscanf
sscanf_s
strcat_s
strchr
strcpy_s
strcspn
strerror
strncmp
strncpy
strncpy_s
strnlen
strrchr
strstr
swprintf_s
tolower
towupper
ungetc
vfwprintf
void * __cdecl operator new(unsigned int)
void __cdecl operator delete(void *)
void __cdecl operator delete[](void *)
void __cdecl terminate(void)
vsprintf_s
wcstombs
_aligned_malloc
_amsg_exit
_atoi64
_calloc_crt
_crt_debugger_hook
_CxxThrowException
_errno
_except1
_except_handler4_common
_fseeki64
_ftelli64
_getcwd
_initterm
_initterm_e
_invoke_watson
_libm_sse2_cos_precise
_libm_sse2_pow_precise
_libm_sse2_sqrt_precise
_localtime64
_localtime64_s
_lock
_lock_file
_malloc_crt
_mkdir
_onexit
_purecall
_snprintf_s
_splitpath_s
_stricmp
_strlwr_s
_strnicmp
_time64
_unlock
_unlock_file
_vscprintf
_vsnprintf
_vsnprintf_s
_vswprintf_c_l
__clean_type_info_names_internal
__CppXcptFilter
__crtTerminateProcess
__crtUnhandledException
__CxxFrameHandler3
__dllonexit
__lconv_init
```
</details>


#### PSAPI.dll
<details>

```cpp
GetModuleBaseNameA
```
</details>


#### SHELL32.dll
<details>

```cpp
SHGetFolderPathA
```
</details>


#### SHLWAPI.dll
<details>

```cpp
PathAppendA
PathCombineA
PathFileExistsA
```
</details>


#### USER32.dll
<details>

```cpp
CloseClipboard
EmptyClipboard
GetClipboardData
MessageBoxA
OpenClipboard
SetClipboardData
ShowCursor
```
</details>


#### WS2_32.dll
<details> 

```cpp
closesocket
connect
gethostbyname
htonl
htons
inet_addr
ioctlsocket
ntohs
recv
select
send
setsockopt
shutdown
socket
WSAGetLastError
WSAStartup
__WSAFDIsSet
```
</details>