### OpenSauceDedi.dll

#### ADVAPI32.dll
<details>

```
RegCloseKey
RegOpenKeyExA
RegQueryValueExA
```
</details>


#### faultrep.dll
<details>

```
ReportFault
```
</details>


#### KERNEL32.dll
<details>

```
CloseHandle
CreateDirectoryW
CreateEventA
CreateFileA
CreateFileMappingA
CreateMutexA
CreateProcessA
DecodePointer
DeleteCriticalSection
DeleteFileW
DuplicateHandle
EncodePointer
EnterCriticalSection
FindClose
FindFirstFileA
FindFirstFileExA
FindFirstFileW
FindNextFileA
FindNextFileW
FindResourceA
FormatMessageA
GetCurrentDirectoryA
GetCurrentProcess
GetCurrentProcessId
GetCurrentThread
GetCurrentThreadId
GetFileAttributesA
GetFileAttributesExW
GetFileAttributesW
GetFileSize
GetFullPathNameA
GetLastError
GetModuleHandleA
GetOverlappedResult
GetProcAddress
GetSystemTimeAsFileTime
GetTickCount
GlobalAlloc
GlobalFree
GlobalReAlloc
InitializeCriticalSection
IsDebuggerPresent
IsProcessorFeaturePresent
LeaveCriticalSection
LoadLibraryW
LoadResource
LockResource
MapViewOfFile
MultiByteToWideChar
PulseEvent
QueryPerformanceCounter
QueryPerformanceFrequency
ReadFile
ReleaseMutex
SetEvent
SetFilePointer
SetLastError
SetThreadPriority
Sleep
TerminateProcess
UnmapViewOfFile
VirtualFree
VirtualProtect
WaitForMultipleObjects
WaitForSingleObject
WideCharToMultiByte
WriteFile
```
</details>


#### MSVCP120.dll
<details>

```
char const * __cdecl std::_Syserror_map(int)
char const * __cdecl std::_Winerror_map(int)
class std::basic_istream<char,struct std::char_traits<char> > & __cdecl std::ws(class std::basic_istream<char,struct std::char_traits<char> > &)
const std::basic_istream<char,struct std::char_traits<char> >::`vftable'
const std::basic_ostream<char,struct std::char_traits<char> >::`vftable'
private: static class std::locale::_Locimp * __cdecl std::locale::_Getgloballocale(void)
private: static class std::locale::_Locimp * __cdecl std::locale::_Init(bool)
protected: char * __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Pninc(void)
protected: virtual class std::basic_streambuf<char,struct std::char_traits<char> > * __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::setbuf(char *,__int64)
protected: virtual int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sync(void)
protected: virtual int __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::uflow(void)
protected: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::imbue(class std::locale const &)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::showmanyc(void)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::xsgetn(char *,__int64)
protected: virtual __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::xsputn(char const *,__int64)
protected: void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::setg(char *,char *,char *)
protected: void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Init(void)
protected: __thiscall std::basic_ios<char,struct std::char_traits<char> >::basic_ios<char,struct std::char_traits<char> >(void)
protected: __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::basic_streambuf<char,struct std::char_traits<char> >(void)
public: bool __thiscall std::codecvt_base::always_noconv(void)const
public: char __thiscall std::basic_ios<char,struct std::char_traits<char> >::widen(char)const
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
public: class std::basic_ostream<char,struct std::char_traits<char> > & __thiscall std::basic_ostream<char,struct std::char_traits<char> >::write(char const *,__int64)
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
public: static unsigned int __cdecl std::codecvt<char,char,int>::_Getcat(class std::locale::facet const * *,class std::locale const *)
public: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Lock(void)
public: virtual void __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::_Unlock(void)
public: virtual __thiscall std::basic_ios<char,struct std::char_traits<char> >::~basic_ios<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_iostream<char,struct std::char_traits<char> >::~basic_iostream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_istream<char,struct std::char_traits<char> >::~basic_istream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_ostream<char,struct std::char_traits<char> >::~basic_ostream<char,struct std::char_traits<char> >(void)
public: virtual __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::~basic_streambuf<char,struct std::char_traits<char> >(void)
public: void __thiscall std::basic_ios<char,struct std::char_traits<char> >::clear(int,bool)
public: void __thiscall std::basic_ios<char,struct std::char_traits<char> >::setstate(int,bool)
public: void __thiscall std::basic_ostream<char,struct std::char_traits<char> >::_Osfx(void)
public: __int64 __thiscall std::basic_streambuf<char,struct std::char_traits<char> >::sputn(char const *,__int64)
public: __thiscall std::basic_iostream<char,struct std::char_traits<char> >::basic_iostream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *)
public: __thiscall std::basic_istream<char,struct std::char_traits<char> >::basic_istream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *,bool)
public: __thiscall std::basic_ostream<char,struct std::char_traits<char> >::basic_ostream<char,struct std::char_traits<char> >(class std::basic_streambuf<char,struct std::char_traits<char> > *,bool)
public: __thiscall std::locale::id::operator unsigned int(void)
public: __thiscall std::_Lockit::_Lockit(int)
public: __thiscall std::_Lockit::~_Lockit(void)
struct _iobuf * __cdecl std::_Fiopen(char const *,int,int)
void __cdecl std::_Xbad_alloc(void)
void __cdecl std::_Xbad_function_call(void)
void __cdecl std::_Xlength_error(char const *)
void __cdecl std::_Xout_of_range(char const *)
__int64 const std::_BADOFF
```
</details>


#### MSVCR120.dll
<details>

```
abort
asctime_s
atof
atoi
bsearch_s
calloc
fclose
ferror
fflush
fgetc
fgetpos
fgets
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
getenv
isalnum
isalpha
isdigit
isprint
isspace
isxdigit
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
qsort
qsort_s
realloc
remove
rewind
setbuf
setvbuf
sprintf
sprintf_s
sscanf
sscanf_s
strcat_s
strchr
strcpy_s
strcspn
strerror
strftime
strncmp
strncpy
strnlen
strrchr
strspn
strstr
tolower
toupper
ungetc
void * __cdecl operator new(unsigned int)
void __cdecl operator delete(void *)
void __cdecl operator delete[](void *)
void __cdecl terminate(void)
vsprintf_s
_aligned_malloc
_amsg_exit
_atoi64
_beginthread
_calloc_crt
_close
_crt_debugger_hook
_CxxThrowException
_errno
_except1
_except_handler4_common
_fdopen
_fileno
_fseeki64
_getcwd
_get_osfhandle
_gmtime64
_initterm
_initterm_e
_invoke_watson
_libm_sse2_sqrt_precise
_localtime64
_localtime64_s
_lock
_lock_file
_lseeki64
_malloc_crt
_mkdir
_onexit
_pclose
_pipe
_popen
_purecall
_read
_snprintf
_snprintf_s
_splitpath_s
_stricmp
_strlwr_s
_strnicmp
_strtoi64
_time64
_unlock
_unlock_file
_vsnprintf
_vsnprintf_s
_wfopen
__clean_type_info_names_internal
__CppXcptFilter
__crtTerminateProcess
__crtUnhandledException
__CxxFrameHandler3
__dllonexit
__iob_func
__lconv_init
```
</details>


#### PSAPI.dll
<details>

```
GetModuleBaseNameA
```
</details>


#### SHELL32.dll
<details>

```
SHGetFolderPathA
```
</details>


#### SHLWAPI.dll
<details>

```
PathAppendA
PathCombineA
PathFileExistsA
```
</details>


#### USER32.dll
<details>

```
MessageBoxA
```
</details>


#### WS2_32.dll
<details>

```
accept
bind
closesocket
connect
gethostbyname
htonl
htons
inet_addr
inet_ntoa
ioctlsocket
listen
ntohl
ntohs
recv
select
send
setsockopt
shutdown
socket
WSACleanup
WSAGetLastError
WSAStartup
__WSAFDIsSet
```
</details>