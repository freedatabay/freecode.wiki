Please read all guides in full prior to running any commands. Use at your own risk!



## Repair VM Path HyperV
Perform the following commands from PowerShell after triple checking the paths involved.
https://www.youtube.com/watch?v=ZblmPUl0l_U

Set-VHD "D:\path\Disk_CHECK2.avhdx" -ParentPath "D:\path\Disk_CHECK1.avhdx"
Set-VHD "D:\path\Disk_CHECK1.avhdx" -ParentPath "D:\path\Disk.vhdx"
