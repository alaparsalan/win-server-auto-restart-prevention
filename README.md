```
$ea='SilentlyContinue'; New-Item -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -Force | Out-Null; Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -Name 'NoAutoRebootWithLoggedOnUsers' -Type DWord -Value 1; Set-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -Name 'AUOptions' -Type DWord -Value 2; schtasks /Change /TN "\Microsoft\Windows\UpdateOrchestrator\Reboot" /Disable 2>$null; schtasks /Change /TN "\Microsoft\Windows\UpdateOrchestrator\Reboot_AC" /Disable 2>$null; try { Set-ActiveHours -StartHour 0 -EndHour 23 } catch {}; Restart-Service wuauserv -ErrorAction $ea; wmic recoveros set AutoReboot=False | Out-Null; Write-Host "✅ Auto-restart blocked (WU notify mode, reboot tasks disabled, active hours 0-23, crash autoreboot off)."
```
Verify it worked

powershell >

```
gpresult /h C:\gp.html
```
Open C:\gp.html and search “Windows Update” to confirm policy is applied.
Also check the tasks:

powershell
```
Get-ScheduledTask -TaskPath "\Microsoft\Windows\UpdateOrchestrator\" | Where TaskName -match "Reboot" | Select TaskName, State
```
(Optional) Undo script (one-liner)
powershell
```
Remove-ItemProperty -Path 'HKLM:\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU' -Name 'NoAutoRebootWithLoggedOnUsers','AUOptions' -ErrorAction SilentlyContinue; schtasks /Change /TN "\Microsoft\Windows\UpdateOrchestrator\Reboot" /Enable 2>$null; schtasks /Change /TN "\Microsoft\Windows\UpdateOrchestrator\Reboot_AC" /Enable 2>$null; wmic recoveros set AutoReboot=True | Out-Null; Write-Host "🔄 Restored defaults."
```
If you still see Event 1074 after this, it’ll usually name the exact process forcing the restart.
