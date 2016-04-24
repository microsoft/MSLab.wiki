# Howto

*  Download scripts and unpack it into empty folder

*  Right-click 1_Prereq.ps1 and run with PowerShell. Script will prepare folders and download DSC modules necessary for DC hydration.

>  **Tip** 
* You can copy iso file into OS folder and next script will not prompt you for OS media. You can copy tools into ToolsVHD folder and it will be added into tools.vhdx during next step. 
* You can also copy MSU/CAB files into packages folder under OSServer/OSClient. So you can have your lab always up-to-date or you can embed RSAT into Windows Client OS this way

*  After script finishes, right click 2_CreateParentDisks.ps1 and run with PowerShell. It will take ~20 minutes  to finish (at least it takes 20 minutes on my ultrabook with fast SSD and defender disabled) as DC is installed in the background. 

*  After script finishes, right click 3_Deploy.ps1 and run with PowerShell. You may need to modify variables.ps1 if you are running this on Windows 10, as Win10 does not support Shared VHDX.

*  If you don’t like the lab, just right click Cleanup.ps1 and run with PowerShell – it will remove all VMs and vSwitches with lab prefix… Modify Variables.ps1 and you are ready to deploy different lab using  3_Deploy.ps1 

# Different configurations
With this lab you can create different configurations - such as S2D Clusters with many nodes, or just PowerShell DSC lab. Open Variables.ps1 to see all possible examples.

#Howto in detail
## 1. Customize variables.ps1 (optional)
* Open Variables.ps1 in PowerShell ISE
![](https://github.com/Microsoft/ws2016lab/blob/master/Docs/Screenshots/Variables01.png)
* LabConfig variable needs to be edited before 2_CreateParentDisks.ps1. LABVMs variable are used during 3_Deploy.ps1
![](https://github.com/Microsoft/ws2016lab/blob/master/Docs/Screenshots/Variables02.png)