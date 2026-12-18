# Test 02: Encoded PowerShell (T1059.001, T1027)

## Why it matters
PowerShell can take a command in encoded form, so the command line looks like random text. Attackers use this to hide what a script does, and it's common in real intrusions.

## What I ran
On the Windows endpoint:

    $cmd = "Write-Output 'lab test 3'"
    $enc = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
    powershell.exe -NoProfile -ExecutionPolicy Bypass -EncodedCommand $enc

The encoded string decodes to `Write-Output 'lab test 3'`, which is harmless.

## What I found

**First attempt:** Wazuh only showed the generic "A process was created" alert (rule 67027). The process was logged, but nothing flagged it as suspicious. That's a gap in the default rules.

**Fix:** I enabled command-line logging for process creation (event 4688). Then I added a custom rule on the Wazuh server:

```xml
<group name="windows,powershell,">
  <rule id="100002" level="10">
    <if_sid>67027</if_sid>
    <field name="win.eventdata.commandLine" type="pcre2">(?i)-EncodedCommand|\s-enc\s</field>
    <description>Suspicious PowerShell: encoded command execution</description>
    <mitre>
      <id>T1059.001</id>
      <id>T1027</id>
    </mitre>
  </rule>
</group>
```

**Retest:** Rule 100002 fired at level 10.

## Analyst view
An encoded command is not automatically malicious. Admin scripts and some software use it too. Before escalating, I would check:
1. The parent process. Did it come from a normal tool, or from something like an Office document or a browser?
2. The user account and the time of day.
3. The decoded content. Here it's a harmless print statement. A real attack would usually download something or disable a security control.

## Limitations
- The rule is simple and matches on a flag. A real attacker could use other switches or obfuscation, so this is a starting point, not full coverage.
- Rule 100002 would likely produce false positives in a busy environment.
