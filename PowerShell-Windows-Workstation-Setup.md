To set Windows to display the labels for an application unless the taskbar is full, set the 'TaskbarGlomLevel' registry property.
`### Set taskbar to combine items when full (or value 2 to never combine)`
`### Set-ItemProperty -Path HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced -Name TaskbarGlomLevel -Value 1`
`### Stop-Process -Name "Explorer"`