## MySQL Emulator
Previously, Tanner supports SQL Injection using SQLITE but since MySQL is widely used so it is badly needed in my opinion. Also with MySQL, Time-based Blind SQLI can be emulated which can't be done in SQLITE based emulator.
It is implemented using `aiosql` library using the same approach used in [SQLITE emulation](https://github.com/mushorg/tanner/wiki/Google-Summer-of-Code-2016-Work-Product-Submission#sql-injection-emulation) previously.

## Command Execution Emulator
This emulator emulates [Command Execution/Injection](https://www.owasp.org/index.php/Command_Injection) vulnerability.This [emulator](https://github.com/mushorg/tanner/pull/144) is implemented using docker considering it's safety features. I used Busybox as default docker image which provides a nice Linux shell, file system and most importantly very light in size.
Attack is identified using the regex `.*(alias|cat|cd|cp|echo|exec|find|for|grep|ifconfig|ls|man|mkdir|netstat|ping|ps|pwd|uname|wget|touch|while).*` and then injected in the `busbox` docker image to get commmand injecion results.

## Base Emulator Architecture
The previous base emulator doesn't specify a standard way of adding new emulator and the addition of each new emulator make it messier. So I designed a [new architecture](https://github.com/mushorg/tanner/pull/149). This architecture follows find and emulate approach where each emulator has a scan method which is called by base emulator against each GET, POST parameter, and cookie value. The parameter which is affected gets emulated by calling the corresponding emulator's handle method which returns the payload along with injection page.

## Padding Oracle Emulator
I'm thinking of implementing padding oracle emulator through cookies but Tanner doesn't support attacks through cookies, so first I implemented this feature. But then I was a little confused about confused what cookie should I set which can be attacked. It becomes a difficult task as we don't have an authentication mechanism which uses cookies. Currently it has been left on hold.

## LFI Emulator
Preiously LFI emulator doesn't support proc emulation proc emulation. So to fix it and make LFI emulator more efficient [LFI emulator](https://github.com/mushorg/tanner/pull/158) is reimplemented using docker.