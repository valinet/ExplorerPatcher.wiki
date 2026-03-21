**ExplorerPatcher's taskbar implementation**, or ExplorerPatcher's reimplemented taskbar, is our custom implementation of the Windows 10 taskbar mostly based on the code present in Windows 11 22H2. It makes the full Windows 10 taskbar on Windows 11 experience available in 25921+ (Windows 11 24H2), with some perks.

## Perks
* Snap Groups (respects your settings)
* Virtual Desktop Switcher (always on when the taskbar is docked to the bottom)
* Windows 11 Start, Search, and Task View animated icons (change Start button style to Windows 11)
* Windows 11 21H2-early 22H2 style for the tray overflow
* End Task

## Supported Windows versions

<table>
  <thead>
    <tr>
      <th colspan=2>Version</th>
      <th>Build</th>
      <th>Channel</th>
      <th>Support</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td rowspan=14>Windows 10</td>
      <td>1507</td>
      <td>10240</td>
      <td rowspan=14>Release<br>Release Preview</td>
      <td rowspan=3 align=center>❌ Not supported</td>
    </tr>
    <tr>
      <td>1511</td>
      <td>10586</td>
    </tr>
    <tr>
      <td>1607</td>
      <td>14393</td>
    </tr>
    <tr>
      <td>1703</td>
      <td>15063</td>
      <td rowspan=3 align=center>✅ ep_taskbar.0.dll<br>⚠️ No EP support, use <a href="https://github.com/Reabstraction/ep_taskbar_loader">ep_taskbar_loader</a> Windhawk mod</td>
    </tr>
    <tr>
      <td>1709</td>
      <td>16299</td>
    </tr>
    <tr>
      <td>1803</td>
      <td>17134</td>
    </tr>
    <tr>
      <td>1809</td>
      <td>17763</td>
      <td rowspan=8 align=center>✅ ep_taskbar.0.dll<br>✅ EP support</td>
    </tr>
    <tr>
      <td>1903</td>
      <td>18362</td>
    </tr>
    <tr>
      <td>1909</td>
      <td>18363</td>
    </tr>
    <tr>
      <td>2004</td>
      <td>19041</td>
    </tr>
    <tr>
      <td>20H2</td>
      <td>19042</td>
    </tr>
    <tr>
      <td>21H1</td>
      <td>19043</td>
    </tr>
    <tr>
      <td>21H2</td>
      <td>19044</td>
    </tr>
    <tr>
      <td>22H2</td>
      <td>19045</td>
    </tr>
    <tr>
      <td rowspan=20>Windows 11</td>
      <td>21H2</td>
      <td>22000</td>
      <td>Release<br>Release Preview<br>Beta<br>Dev</td>
      <td align=center>➖ ep_taskbar.1.dll<br>Available upon request</td>
    </tr>
    <tr>
      <td rowspan=3>22H2</td>
      <td>&lt; 22621.1343</td>
      <td>Release<br>Release Preview<br>Beta</td>
      <td align=center>❌ Not supported</td>
    </tr>
    <tr>
      <td>22621.1343+</td>
      <td>Release<br>Release Preview</td>
      <td rowspan=4 align=center>✅ ep_taskbar.2.dll</td>
    </tr>
    <tr>
      <td>23403-23620</td>
      <td>Dev</td>
    </tr>
    <tr>
      <td rowspan=2>23H2</td>
      <td>22631</td>
      <td>Release<br>Release Preview</td>
    </tr>
    <tr>
      <td>22635</td>
      <td>Beta</td>
    </tr>
    <tr>
      <td rowspan=3></td>
      <td>25115-25309</td>
      <td>Dev</td>
      <td rowspan=2 align=center>➖ ep_taskbar.3.dll<br>Available upon request</td>
    </tr>
    <tr>
      <td>25314-25915</td>
      <td rowspan=3>Canary</td>
    </tr>
    <tr>
      <td>25921-26040</td>
      <td align=center>➖ ep_taskbar.4.dll<br>Available upon request</td>
    </tr>
    <tr>
      <td rowspan=4>24H2</td>
      <td>26052-26090</td>
      <td rowspan=11 align=center>✅ ep_taskbar.5.dll</td>
    </tr>
    <tr>
      <td>26100</td>
      <td>Release<br>Release Preview</td>
    </tr>
    <tr>
      <td>26120</td>
      <td>Dev</td>
    </tr>
    <tr>
      <td>26200-26257</td>
      <td>Canary</td>
    </tr>
    <tr>
      <td rowspan=2>25H2</td>
      <td>26200</td>
      <td>Release<br>Release Preview</td>
    </tr>
    <tr>
      <td>26220</td>
      <td>Dev</td>
    </tr>
    <tr>
      <td>26H2</td>
      <td>26300</td>
      <td>Dev</td>
    </tr>
    <tr>
      <td rowspan=3>26H1</td>
      <td>27686-27982</td>
      <td>Canary</td>
    </tr>
    <tr>
      <td>28000</td>
      <td>Release</td>
    </tr>
    <tr>
      <td>28020</td>
      <td>Canary</td>
    </tr>
    <tr>
      <td>TBD</td>
      <td>29531-Present</td>
      <td>Canary</td>
    </tr>
  </tbody>
</table>

## Confirmed compatible tweak software

* [TranslucentTB](https://github.com/TranslucentTB/TranslucentTB)
* [T-Clock Redux](https://github.com/White-Tiger/T-Clock)
* [TaskbarX](https://github.com/ChrisAnd1998/TaskbarX)
* Some [Windhawk](https://windhawk.net/) mods - see below

## Incompatible tweak software

* [7+ Taskbar Tweaker](https://github.com/m417z/7-Taskbar-Tweaker)

## Windhawk mods support

### Compatible

* [Taskbar Volume Control](https://windhawk.net/mods/taskbar-volume-control)
* [Taskbar Clock Customization](https://windhawk.net/mods/taskbar-clock-customization)
* [Taskbar auto-hide when maximized](https://windhawk.net/mods/taskbar-auto-hide-when-maximized)
* [Middle click to close on the taskbar](https://windhawk.net/mods/taskbar-button-click)
* [Taskbar auto-hide speed](https://windhawk.net/mods/taskbar-auto-hide-speed)
* [Disable grouping on the taskbar](https://windhawk.net/mods/taskbar-grouping)
* [Taskbar Thumbnail Reorder](https://windhawk.net/mods/taskbar-thumbnail-reorder)
* [Alt+Tab per monitor](https://windhawk.net/mods/alt-tab-per-monitor)
* [Click on empty taskbar space](https://windhawk.net/mods/taskbar-empty-space-clicks)
* [Disable Taskbar Thumbnails](https://windhawk.net/mods/taskbar-thumbnails)
* [Alt+Tab window delayer](https://windhawk.net/mods/alt-tab-delayer)
* [Primary taskbar on secondary monitor](https://windhawk.net/mods/taskbar-primary-on-secondary-monitor)
* [Cycle taskbar buttons with mouse wheel](https://windhawk.net/mods/taskbar-wheel-cycle)
* [Cycle through taskbar windows on click](https://windhawk.net/mods/taskbar-left-click-cycle)
* [Taskbar minimize/restore on scroll](https://windhawk.net/mods/taskbar-button-scroll)
* [Taskbar Auto-Hide Instant Show](https://windhawk.net/mods/taskbar-autohide-instant-show)
* [Taskbar Scroll Actions](https://windhawk.net/mods/taskbar-scroll-actions)
* [Taskbar classic context menu](https://windhawk.net/mods/taskbar-classic-menu)
* [Taskbar keyboard-only auto-hide](https://windhawk.net/mods/taskbar-auto-hide-keyboard-only)
* [Taskbar auto-hide per monitor](https://windhawk.net/mods/taskbar-auto-hide-per-monitor)
* [Open pinned items with double click](https://windhawk.net/mods/pinned-items-double-click)
* [Alt+Tab: Hide ghost windows](https://windhawk.net/mods/alt-tab-hide-ghost-windows)
* [Hide running indicator for Windows 10](https://windhawk.net/mods/taskbar-hide-running-indicator-w10)
* [Taskbar hung windows rearrangement fix](https://windhawk.net/mods/taskbar-hung-rearrangement-fix)
* [Taskbar: no minimize on click](https://windhawk.net/mods/taskbar-no-minimize)
* [Taskbar Fade](https://windhawk.net/mods/taskbar-fade)

_\* In order for the mod to work with ExplorerPatcher, the "Customize the old taskbar on Windows 11" option must be enabled in the mod settings._

Mods not listed above may not be compatible with ExplorerPatcher's taskbar implementation.

## Languages
English (United States), Chinese (Simplified), Chinese (Traditional), Dutch, French, German, Hungarian, Indonesian, Italian, Japanese, Korean, Lithuanian, Polish, Portuguese (Brazil), Romanian, Russian, Spanish (Mexico), Spanish (Spain), Turkish, Ukrainian

Future update: All 43 Windows 11 languages

## ⚠️ Warning - Read thoroughly before using

* **Please DO NOT use the reimplemented taskbar on WORK machines. Also DO NOT use on machines with mission-critical purposes.**
  * **This is only intended for PERSONAL machines where program errors are tolerable. If you are using this on a non-PERSONAL machine, you are doing so at your own risk.**
  * **We will NOT be responsible for any damages caused.**
* Being a reimplementation, this does not cover all features of the original taskbar. Some missing features are:
  * Languages other than those mentioned above
  * Assigned Access
* Due to tight integration with `explorer.exe`, a Windows update can break the reimplemented taskbar until a fix is released.
* Crashes can happen at any time, in any moment, and under any condition. Please be prepared for this.
* Other taskbar tweaking software other than the ones listed above are not guaranteed to work.
* If any of the problems become an annoyance, we suggest to immediately switch back to the default taskbar implementation until a fix is released.

If you encounter any issues especially behavioral differences from the original taskbar, [Issue reports in here](https://github.com/valinet/ExplorerPatcher/issues) would be appreciated.
  * When doing so, please let us know your Windows version in `winver` (e.g. 22621.1992) and reproduction steps.
  * Please make sure that the issue does not happen with the original taskbar.

We thank you for your understanding.

## FAQ

### Help! My screen is black!
  
We are sorry that our taskbar or ExplorerPatcher is malfunctioning on your Windows installation. To recover your system back to a working state, please follow these steps:
* Open Task Manager by pressing Ctrl+Shift+Esc.
* Select "Run new task" at the top bar (on the new Task Manager) or "File" > "Run new task" (on the old Task Manager).
* Enter `explorer.exe`.
* While holding Ctrl+Alt+Shift, press Enter and keep holding Ctrl+Alt+Shift until you see the taskbar.
  
This will start explorer.exe without ExplorerPatcher doing its job, allowing you to take necessary actions such as reverting the Taskbar style to the default one or uninstalling ExplorerPatcher.

If possible, please report your issue with complete details (OS version, tweak software installed, etc.) in the [Issues section](https://github.com/valinet/ExplorerPatcher/issues) and we will get back to you when we have the chance.

### Why is 7+ Taskbar Tweaker not compatible with this?

7+ Taskbar Tweaker taps directly into the memory and code of the Windows 10 taskbar that resides in explorer.exe, not in any other place. 7+ Taskbar Tweaker needs to be updated to support this, however, the author of this program has decided to migrate its tweaks into [Windhawk](https://windhawk.net/) mods. Please use Windhawk and install the relevant supported mods (listed above) to achieve your desired tweaks.

### Where can I find the source code for this?

Due to legal reasons, unfortunately we cannot put the source code for ExplorerPatcher's taskbar implementation available for everyone to use.

### Any .pdb files for ExplorerPatcher's taskbar DLLs?

[Here](https://github.com/ExplorerPatcher/ep_taskbar_releases/releases/latest).