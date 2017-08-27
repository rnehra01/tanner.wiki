## MySQL Emulator
Previously, Tanner supports SQL Injection using SQLITE but since MySQL is widely used so it is badly needed in my opinion. Also with MySQL, Time-based Blind SQLI can be emulated which can't be done in SQLITE based emulator.
It is implemented using `aiosql` library using the same approach used in [SQLITE emulation](https://github.com/mushorg/tanner/wiki/Google-Summer-of-Code-2016-Work-Product-Submission#sql-injection-emulation) previously.
1. Emulator [PR#133](https://github.com/mushorg/tanner/pull/133)
2. Tests [PR#142](https://github.com/mushorg/tanner/pull/142)

## Command Execution Emulator
This emulator emulates [Command Execution/Injection](https://www.owasp.org/index.php/Command_Injection) vulnerability.It is implemented using docker considering it's safety features. I used Busybox as default docker image which provides a nice Linux shell, file system and most importantly very light in size.
Attack is identified using the regex `.*(alias|cat|cd|cp|echo|exec|find|for|grep|ifconfig|ls|man|mkdir|netstat|ping|ps|pwd|uname|wget|touch|while).*` and then injected in the `busbox` docker image to get commmand injecion results.
1. Emulator [PR#144](https://github.com/mushorg/tanner/pull/144)
2. Docs [PR#145](https://github.com/mushorg/tanner/pull/145)
3. Tests [PR#150](https://github.com/mushorg/tanner/pull/150)

## Base Emulator Architecture
The previous base emulator doesn't specify a standard way of adding new emulator and the addition of each new emulator make it messier. So I designed a new architecture. This architecture follows `find and emulate` approach where each emulator has a scan method which is called by base emulator against each `GET`, `POST` parameter, and `cookie` value. The parameter which is affected gets emulated by calling the corresponding emulator's handle method which returns the payload along with injection page.
1. Architecture [PR#149](https://github.com/mushorg/tanner/pull/149)
2. Cookie support for attacks [PR#152](https://github.com/mushorg/tanner/pull/152)
3. Payload Injection page [PR#155](https://github.com/mushorg/tanner/pull/155)

## Padding Oracle Emulator
I'm thinking of implementing padding oracle emulator through cookies but Tanner doesn't support attacks through cookies, so first I implemented this feature. But then I was a little confused about confused what cookie should I set which can be attacked. It becomes a difficult task as we don't have an authentication mechanism which uses cookies. Currently, it has been left on hold.
1. Issue [#154](https://github.com/mushorg/tanner/pull/149)

## LFI Emulator
Previously LFI emulator doesn't support proc emulation proc emulation. So to fix it and make LFI emulator more efficient LFI emulator is reimplemented using docker.
1. [PR#158](https://github.com/mushorg/tanner/pull/158)

## Tanner API
It involves improving the functionality of tanner api by adding more methods to it. The following new functionalities were added: 
* Get a session info from its `sess-uuid`
* Get all the sessions using the filters `ip`, `time-duration`, `user-agent` , `owner-type`, `attack_type`
* Get stats of a snare using its `snare-uuid`
A new API server is formed to make it accesible only from localhost.
1. API functions [PR#166](https://github.com/mushorg/tanner/pull/166)
2. API docs [PR#169](https://github.com/mushorg/tanner/pull/169)
3. New API Server [PR#177](https://github.com/mushorg/tanner/pull/177)
4. Tests [PR#180](https://github.com/mushorg/tanner/pull/180)

## Tanner UI
It involves building a UI for tanner so that data captured by the honeypot can be shown in a better way. The following pages were developed : 
* Page showing list of all snares connected to the Tanner
* Page showing stats of a particular snare
* Page showing list of session affiliated to a snare with custom filters
* Page showing detailed info about a session

Jinja template along with aiohttp server is used for development.
1. UI code [PR#173](https://github.com/mushorg/tanner/pull/173)
2. Docs [PR#178](https://github.com/mushorg/tanner/pull/178)

## PHP Code Injection Emulator
It emulates PHP code injection vuln. Usually, this type of vuln is found where user input is directly passed to functions like `eval`, `assert`. To mimic the functionality, user input is converted to the following code `<?php eval('$a = user_input'); ?>` and then passed to [phpox](https://github.com/mushorg/phpox) to get php code emulation results.
1. Code [PR#183](https://github.com/mushorg/tanner/pull/183)

## Snare-Tanner Communication
It provides a defined format of how Tanner's response should be structured so that snare can parse it easily. This is the new response structure. This also added the functionality to return payload in headers.
```
Case 1 (where you need to return the page normally)
detection = {
		type : 1
        }
Case 2 (inject payload in the page)
detection = {
		type : 2,
payload = {
		page : ‘/vuln.php’,
		value : ‘<script>alert(1)</script>’
		headers : {
				new_header : ‘new_header_value’
			     }
	      }
        }
Case 3 (where input cause some error so return related to the type of error produced 
  e.g if input takes more time than expected then return 50X) 
detection = {
		type : 3,
                payload = {
		                  status_code : 500/504
                                 } 
       }

```
1. Tanner Code [PR#184](https://github.com/mushorg/tanner/pull/184)
2. Snare code [PR#68](https://github.com/mushorg/snare/pull/68)

## CRLF Emulator
It emulates [CRLF vuln](https://www.owasp.org/index.php/CRLF_Injection). The attack is detected using `\r\n` pattern in the input. The parameter which looks suspicious is injected as a header with parameter name as header name and param value as header value.
1. Code [PR#186](https://github.com/mushorg/tanner/pull/186)
2. Tests [PR#195](https://github.com/mushorg/tanner/pull/195)
3. Docs [PR#194](https://github.com/mushorg/tanner/pull/194)

## Other
1. Make emulator set flexible. Now user can select which vulns Tanner will emulate using config file easily. [PR#175](https://github.com/mushorg/tanner/pull/175)
2. Fix session’s attack type attribute bug [PR#168](https://github.com/mushorg/tanner/pull/168)
3. The databases (used in SQLI) and dockers (used in LFI and CMD EXEC) remain in the system even after shutdown. It deletes these unwanted things. [PR#171](https://github.com/mushorg/tanner/pull/171)
4. Add an option in config so that user can specify the size of poolsize used for Redis connection. [PR#176](https://github.com/mushorg/tanner/pull/176)