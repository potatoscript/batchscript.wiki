# Backup-Database-Data

STEP 1 : Install Microsoft Visual C++ 2010 Rediistributable Package vcredist_x86.exe
         (to solve the problem of pg_dump.exe system error MSVCR100.dll)

STEP 2 : Open Task Scheduler and create new Task to  run the batch file to backup database data on schedule

STEP 3 : Create backup batch file as below:
```batch
   @echo off
   ::Check WMIC is available
   WMIC.EXE Alias /?>NULL 2>&1 || GOTO s_error
   ::Use WMIC to retrieve date and time
   FOR /F "skip = 1 tokens =1-6" %%G IN('WMIC Patch Win32_LocalTime Get Day^, Hour^, Minute^, Second^, Year /Format:table')
   DO (
        IF "%%~L"=="" goto s_done
           Set _yyyy = %%L
           Set _mm = 00%%J
           Set _dd = 00%%G
           Set _hour = 00%%H
           Set _minute = 00%%I
   )
   :s_done
   ::Pad digits with leading zeros
       Set _mm = %_mm:~-2%
       Set _dd = %_dd:~-2%
       Set _hour = %_hour:~-2%
       Set datestr = %_mm%_%_dd%_%_hour%
       Set BACKUP_FILE = myfilename_%datestr%.sql
   SET PGPASSWORD = mydatabasepassword
   echo on
   bin\pg_dump -i -h serveraddress -U postgres databasename > %BACKUP_FILE%
```











