# Test 01: Scheduled Task Creation (T1053.005)

## Why it matters
Attackers create scheduled tasks to run code again after a reboot or login. It's one of the most common ways to keep access on a machine.

## What I ran
On the Windows endpoint, in an Administrator PowerShell window:

    schtasks /create /tn "LabTest_T1053" /tr "notepad.exe" /sc once /st 23:59 /f

After checking the alert, I removed the task:

    schtasks /delete /tn "LabTest_T1053" /f

## What Wazuh showed
- Windows event 4698 ("a scheduled task was created") was forwarded to the Wazuh server.
- Wazuh rule 60228, "A scheduled task was created," fired.
- The event named the task `LabTest_T1053`, which confirmed it was my test.

## Analyst view
If you saw this alert in a real environment, you would check:
1. Who created the task, and whether they should be doing that.
2. What the task runs. Here it was `notepad.exe`. A real attacker might point it at a script or a download.
3. Whether the task is still there, and whether it runs at logon or on a schedule.

## Lab notes
Auditing was enabled for process and object events before the test. Without that, the event may not be logged.
