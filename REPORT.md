# گزارش پروژه اول: پیاده‌سازی فراخوانی سیستمی getppid

## تغییرات فایل‌ها

| فایل | تغییر | دلیل |
|---|---|---|
| `kernel/syscall.h` | افزودن `SYS_getppid = 24` و افزایش `NSYSCALL` از 24 به 25 | شماره‌ی سیستم‌کال جدید؛ بدون بزرگ‌کردن `NSYSCALL` اندیس 24 از جدول `handlers` بیرون می‌زد |
| `kernel/syscall.c` | تعریف prototype `sys_getppid` و افزودن `[SYS_getppid] = sys_getppid` به جدول `handlers` | تا dispatcher شماره‌ی 24 را به هندلر مربوط نگاشت کند |
| `kernel/sysproc.c` | افزودن `sys_getppid` | خواندن `parent_pid` از رکورد پراسس جاری؛ اگر پراسسی نباشد `-1` |
| `user/user.h` | اعلان `int getppid(void);` | در دسترس‌بودن تابع برای برنامه‌های کاربر |
| `user/ulib.c` | افزودن wrapper `getppid` با `usyscall(SYS_getppid, ...)` | ارسال درخواست به هسته |
| `user/sh.c` | افزودن دستور `getppid` و خط راهنما در `help` | نمایش نتیجه در شل |

## مسیر درخواست

```text
شل: دستور getppid
  -> getppid()                    [user/ulib.c]
  -> usyscall(SYS_getppid,...)    a7 = 24، سپس ecall
  -> uservec                      ذخیره‌ی رجیسترها در trapframe
  -> usertrap()                   scause == ECALL_U ، sepc += 4
  -> syscall(tf)                  خواندن a7 و انتخاب handlers[24]
  -> sys_getppid(tf)              myproc()->parent_pid
  -> tf->a0 = نتیجه
  -> usertrapret / userret / sret
  -> برنامه‌ی کاربر نتیجه را از a0 می‌گیرد
```
## آزمایش

محیط: WSL2 (اوبونتو)، ساخت با `make` و اجرا با `make qemu`.

### خروجی اجرا در QEMU

```text
H4X[1]:/$ getppid
getppid: shell pid 2, parent pid 1
H4X[1]:/$ history
Active shell levels: 1
  level 1  shell pid 2
H4X[1]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    RUNNING  sh  1
H4X[1]:/$ shell
Entering shell level 2 (pid 3). Type exit to return.
Type 'help' for commands.
H4X[2]:/$ getppid
getppid: shell pid 3, parent pid 2
H4X[2]:/$ history
Active shell levels: 2
  level 1  shell pid 2
  level 2  shell pid 3
H4X[2]:/$ ps
PID  STATE      NAME       PPID
1    SLEEPING  init  0
2    SLEEPING  sh  1
3    RUNNING  sh  2
H4X[2]:/$ exit
Returned to shell level 1.
H4X[1]:/$ getppid
getppid: shell pid 2, parent pid 1
H4X[1]:/$ fork-demo
fork-demo: parent pid 2 created child pid 4
fork-demo: parent collected the child
H4X[1]:/$ help

H4X shell help
==============
Files and directories:
  ls [PATH]       list a directory
  cat FILE        print a text file
  mkdir PATH      create a directory
  rm PATH         remove an empty file/directory
  cd PATH         change directory
  pwd             print the current directory

Processes and time:
  ps              list processes
  sleep TICKS     pause this shell for timer ticks
  uptime          print elapsed timer ticks
  getppid         print the parent pid of this shell

Shell:
  echo TEXT       print text
  hello [NAME]    run the C hello example
  welcome         show the /welcome text file
  shell           open a nested shell
  history         show active shell levels
  fork-demo       demonstrate fork and wait
  help            show this help
  exit            leave the shell

Examples:
  ls /
  cat /welcome
  mkdir notes
  cd notes
  cd ..

H4X[1]:/$ exit
```

### نتیجه‌گیری

| وضعیت | خروجی `getppid` | تطبیق با `ps` / `history` |
|---|---|---|
| شل اصلی (PID 2) | parent pid 1 | PPID شل 2 برابر 1 (init) است |
| شل تودرتو (PID 3) | parent pid 2 | PPID شل 3 برابر 2 است |
| بعد از `exit` و بازگشت به شل اصلی | parent pid 1 | مانند قبل |

دستورهای قبلی شل (`help`، `ps`، `history`، `fork-demo`) همچنان درست کار می‌کنند.

### تست‌های خودکار

```text
$ make test
[H4X] build smoke test passed
[H4X] assignment hooks present

$ make qemu-smoke
sh scripts/smoke-qemu.sh
[H4X] QEMU smoke test passed
```tppid: shell pid 3, parent pid 2`
بعد از `exit`: دوباره `parent pid 1`.
با `ps` و `history` تطبیق داده شد (ستون PPID). `make test` و `make qemu-smoke` پاس شدند.
