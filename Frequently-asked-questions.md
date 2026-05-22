## Help! My screen is black!
We are sorry that our taskbar or ExplorerPatcher is malfunctioning on your Windows installation. To recover your system back to a working state, please follow these steps:

1. Open Task Manager by pressing Ctrl+Shift+Esc.
2. Select "Run new task" at the top bar (on the new Task Manager) or "File" > "Run new task" (on the old Task Manager).
3. Enter explorer.exe.
4. While holding Ctrl+Alt+Shift, press Enter and keep holding Ctrl+Alt+Shift until you see the taskbar.

This will start explorer.exe without ExplorerPatcher doing its job, allowing you to take necessary actions such as reverting the Taskbar style to the default one or uninstalling ExplorerPatcher.

If possible, please report your issue with complete details (OS version, tweak software installed, etc.) in the [Issues section](https://github.com/valinet/ExplorerPatcher/issues) and we will get back to you when we have the chance.

## Why is 7+ Taskbar Tweaker not compatible with the new taskbar?
7+ Taskbar Tweaker taps directly into the memory and code of the Windows 10 taskbar that resides in explorer.exe, not in any other place. 7+ Taskbar Tweaker needs to be updated to support this, however, the author of this program has decided to migrate its tweaks into [Windhawk](https://windhawk.net/) mods. Please use Windhawk and install the relevant supported mods (listed above) to achieve your desired tweaks.

## My taskbar looks broken!
If you're on Windows 10, Windows 11 version 21H2, 22H2, or 23H2 and using the stock Windows 10 taskbar, and your taskbar looks like this:

![image](https://github.com/user-attachments/assets/f9673428-7178-43fb-8c4a-6f89fdc796b9)

is because you enabled "Classic theme mitigations," also known as "Enable advanced mitigations for correct rendering using classic theme," which alters how the taskbar is rendered for use with classic theme. When this option is activated, the system uses different metrics that are meant for use only with classic theme.
![Classic Theme](https://github.com/user-attachments/assets/8cef16ba-1319-4323-b1e6-dfcc78ac7828)

## I just installed ExplorerPatcher, but my taskbar stays the stock Windows 11 taskbar. How to change it to the Windows 10 one?
In 24H2, Microsoft removed the Windows 10 taskbar. ExplorerPatcher, which used to default to Windows 10 taskbar, now uses a custom implementation of the taskbar. However due to potential compatibility concerns in the future, we decided not to make this the default option. Please enable ExplorerPatcher's taskbar implementation using the following steps:

![Enable EP Taskbar](https://github.com/user-attachments/assets/bc876d92-a7d8-435a-9941-9167d5aff646)

## I can't find the properties button in the right click menu!

![Add Properties button back](https://github.com/user-attachments/assets/9d8f986a-74e8-4ad7-a2f3-d09b4aba6ead)

## How do I add labels to my Windows 10 taskbar?

![Add Taskbar labels](https://github.com/user-attachments/assets/d2f47cc8-e75a-4222-98c9-e48115294e79)

On newer Windows 11 builds, the options found on the Settings app also work with the re-implemented Taskbar

## How do I make my Windows 10 taskbar smaller?

![Small taskbar](https://github.com/user-attachments/assets/5de68185-c1df-4035-9e72-7e612e34d153)

## How do I remove the the system tray icons and the control center icon?

![System Tray Icons](https://github.com/user-attachments/assets/690680d5-76fd-446e-93b8-7edc3204e30c)

## How do I move/resize the Windows 10 taskbar?

![Move the taskbar](https://github.com/user-attachments/assets/df47e2ef-b935-4821-ac01-7aa43a6d2479)

## The "Pin to start" option in the 10 Start menu does not work!
If the Pin to start option does not work it means that Microsoft changed something in the code. This requires an update to ExplorerPatcher to fix it.

## The Search box disappears when opening the start menu or search!
Due to how Microsoft changed search in Windows 11. The code that the search box relied on to display correctly isn't there anymore so the search menu will always think that the search box is disabled, causing that the search box disappears when opening the start menu/search menu. 
The only alternative solution currently is to use the search icon or hide the search icon.

## The Windows 11 Command Bar (classic Address Bar) option does not work!
In newer builds of 22H2-23H2 and 24H2, Microsoft removed the toggle of 'Windows 11 Command Bar with the classic Address Bar' so the option in ExplorerPatcher would just revert back to the 'Windows 11 Command Bar (default)' option.

## The Windows 10 battery flyout does not open!
Microsoft changed the quick actions design on 25951+ which causes the battery flyout to crash/not open. (Fixed on [26100.8457.70.1](https://github.com/valinet/ExplorerPatcher/releases/tag/26100.8457.70.1))

## The "Windows NT" window switcher (Alt+Tab) style does not work!
In 24H2, Microsoft removed the legacy Windows NT window switcher so instead of showing the a classic themed menu it displays nothing. Selecting the option in ExplorerPatcher will revert it to the Windows 3.1 behavior (no Window Switcher UI).

## The ExplorerPatcher setup executable gets deleted by Windows Defender!

> [!CAUTION]
> <ins>**Microsoft and other major antivirus vendors have flagged ExplorerPatcher as "malware".**</ins> This is likely due to Microsoft's hatred against ExplorerPatcher, not because it contains a virus or such. Flags from Microsoft usually spread to other antivirus vendors.
>
> Please include the following files and folders in your antivirus' exclusion list to prevent issues due to antivirus detections:
> * `C:\Program Files\ExplorerPatcher`
> * `%APPDATA%\ExplorerPatcher`
> * `C:\Windows\dxgi.dll`
> * `C:\Windows\SystemApps\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy`
> * `C:\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy`
>
> For Defender, you can run the following script in PowerShell as an administrator:
> ```ps1
> Add-MpPreference -ExclusionPath "C:\Program Files\ExplorerPatcher"
> Add-MpPreference -ExclusionPath "$env:APPDATA\ExplorerPatcher"
> Add-MpPreference -ExclusionPath "C:\Windows\dxgi.dll"
> Add-MpPreference -ExclusionPath "C:\Windows\SystemApps\Microsoft.Windows.StartMenuExperienceHost_cw5n1h2txyewy"
> Add-MpPreference -ExclusionPath "C:\Windows\SystemApps\ShellExperienceHost_cw5n1h2txyewy"
> ```

## Failure to exclude ExplorerPatcher's files may result in inability to install/uninstall ExplorerPatcher and explorer.exe being unable to start.
If you do not trust this process, please refrain from using ExplorerPatcher and look for alternatives instead.

Microsoft, if you are reading this, please reconsider the detections as [there are a lot of users who trust this program and that risks from future EP developers are a thing.](https://www.youtube.com/watch?v=R50myh-AAe0)