## How to obtain crash dumps

A batch file is available to ease this process: [enableCrashDumpsGeneration.zip](files/enableCrashDumpsGeneration.zip)

Run **enableCrashDumpsGeneration.bat** as Admin.

---

#### Enable crash dumps

Open Windows start menu

![](images/startBtn.jpg)

Type **command prompt**

![](images/enableCrashDumps/cmdpromtstart.jpg)

Open a command prompt as Administrator

![](images/enableCrashDumps/cmdpromtadm.jpg)

Run the following commands

```
reg add "HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\Windows Error Reporting" /v "Disabled" /t REG_DWORD /d "0x1" /f
reg add "HKEY_CURRENT_USER\Software\Microsoft\Windows\Windows Error Reporting" /v "Disabled" /t REG_DWORD /d "0x1" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v "DumpFolder" /t REG_EXPAND_SZ /d "C:\AppCrashDumps" /f
reg add "HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps" /v "DumpType" /t REG_DWORD /d "0x2" /f
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CrashControl\LiveKernelReports" /v "DeleteLiveMiniDumps" /t REG_DWORD /d "0x0" /f
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CrashControl" /v "FilterPages" /t REG_DWORD /d "0x1" /f
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CrashControl" /v "CrashDumpEnabled" /t REG_DWORD /d "0x1" /f
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management" /v "PagingFiles" /t REG_MULTI_SZ /d "C:\pagefile.sys 17400 17400" /f
```

Reboot your device to apply the changes

---

### Generate crash dumps

Reproduce your issue, and, when it occurs, look for the following locations:

| Dump Type  | Location |
| ---------- | ---------- |
| User-mode Application Crash dump | C:\AppCrashDumps |
| Small memory dump file | %SystemRoot%\Minidump (default) |
| LiveKernelReports | %SystemRoot%\Windows\LiveKernelReports\WATCHDOG |
| Complete/active memory dump file | %SystemRoot%\MEMORY.DMP (default) |
| App-specific dumps | Location set by the application |

Compress all the logs and attach the archive (.zip) to your issue

**Note**:

If _TDR_ dump files (**WATCHDOG\*.dmp**) are not generated any more, run the following command and reboot:

```
reg delete HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CrashControl\LiveKernelReports\WATCHDOG /f
```
