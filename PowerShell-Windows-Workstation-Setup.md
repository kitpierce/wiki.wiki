# Registry Updates

## Taskbar Labels & Grouping
To set Windows to display the labels for an application unless the taskbar is full, set the `TaskbarGlomLevel` registry property.  Acceptable values for this item are:
* 0 - Never
* 1 - Only When Full
* 2 - Always

If this value is not set, the default behavior of '0' is applied.
```
Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name TaskbarGlomLevel -Value 1
Stop-Process -Name "Explorer" -Verbose -Force
```