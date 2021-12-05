# Enable crash dumps

## IGCIT Helper

Download latest **IGCIT Helper** release from [here](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/releases)

Under **Tools** -> **Crash Dumps**, select **Enable** (requires Admin rights)

![](images/obtainCrashDumps/igcithelperenablecdumps.png)

Press **Yes** to continue and set all the required settings

![](images/obtainCrashDumps/igcithelpercdumpsconfr.png)

## Command Prompt

---

A batch file is available to ease this process: [enableCrashDumpsGeneration.zip](files/enableCrashDumpsGeneration.zip)

Run **enableCrashDumpsGeneration.bat** as Admin

---

Open Windows start menu

![](images/startBtn.jpg)

Type **command prompt**

![](images/obtainCrashDumps/cmdpromtstart.jpg)

Open a command prompt as Administrator

![](images/obtainCrashDumps/cmdpromtadm.jpg)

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

# Generate crash dumps

## With IGCIT Helper (Recommended)

_IGCIT Helper_ will ask for Admin rights to perform the following actions

You need to clean the dump folders first to remove old and unwanted dumps

You can do this manually or with IGCIT Helper

Under **Tools** -> **Crash Dumps**, select **Clear Windows dump folders**

![](images/obtainCrashDumps/igcithelpercleardumps.png)

Press **Yes** to confirm and delete old dump files

![](images/obtainCrashDumps/igcithelpercdumpsconfr.png)

Now reproduce your issue, and, when it occurs and dumps are generated, run _IGCIT Helper_ and follow these instructions

Under **Tools** -> **Crash Dumps**, select **Extract dump files** (**internet connection required**)

![](images/obtainCrashDumps/igcithelperextdumps.png)

All dumps in your system will be extracted, except the memory dump (See [dumps locations table](#dumps-locations-table))

_IGCIT Helper_ will generate an encrypted compressed 7z archive

Wait for _IGCIT Helper_ to complete this operation

![](images/obtainCrashDumps/igcithelperextdwait.png)

If no errors occur, you should see a message like this:

![](images/obtainCrashDumps/igcithelperextdsucc.png)

The output archive is placed in the same directory where _IGCIT Helper_ resides

![](images/obtainCrashDumps/igcithelperextdarch.png)

Do **NOT** rename the archive and upload it to your issue, or, if its size is greater than 25Mb, upload it somewhere and paste the link

The **-decKey** file contains the key to decrypt your dumps archive

Do **NOT** upload the key file to your issue, nor its content!

**Note**:

If _TDR_ dump files (**WATCHDOG\*.dmp**) are not generated any more, do the following:

Under **Tools** -> **Crash Dumps**, select **Fix watchdog dumps generation**

![](images/obtainCrashDumps/igcithelpercdumpfwatch.png)

## Without IGCIT Helper

Reproduce your issue, and, when it occurs, look for the following locations: See [dumps locations table](#dumps-locations-table)

Compress all the logs and attach the archive (.zip) to your issue, or, if its size is greater than 25Mb, upload it somewhere and paste the link

**Note**:

If _TDR_ dump files (**WATCHDOG\*.dmp**) are not generated any more, run the following command and reboot:

```
reg delete HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\CrashControl\LiveKernelReports\WATCHDOG /f
```

---

## Dumps locations table

| Dump Type  | Location |
| ---------- | ---------- |
| User-mode Application Crash dump | C:\AppCrashDumps |
| Small memory dump file | %SystemRoot%\Minidump (default) |
| LiveKernelReports | %SystemRoot%\LiveKernelReports\WATCHDOG |
| Complete/active memory dump file | %SystemRoot%\MEMORY.DMP (default) |
| App-specific dumps | Location set by the application |