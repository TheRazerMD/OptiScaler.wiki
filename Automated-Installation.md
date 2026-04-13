> [!CAUTION]
> ***0a. Download the latest stable build of Optiscaler [from here](https://github.com/optiscaler/OptiScaler/releases/latest).***  
> 
> _We also have the Rolling/Nightly releases which might have some newer bleeding edge things_ - [_**Nightly builds**_](https://github.com/optiscaler/OptiScaler/releases/tag/nightly)
> 
> _**OptiScaler 0.9+ now comes bundled with latest Fakenvapi and Nukems dlssg-to-fsr3!**_  
>  
> _Example image_
>    
> ![image](https://github.com/user-attachments/assets/bdd6bc63-1729-4d53-872a-1ca482859a81)

> [!NOTE]
> _If you want to send a log file, set `LogLevel=0` and `LogToFile=true`, reproduce the issue and zip the log if it's too big._

## Automated

> [!TIP]
> **0b.** Please check the [**General Compatibility List**](https://github.com/optiscaler/OptiScaler/wiki/Compatibility-List) first for already documented fixes and workarounds - same for [**FSR4 Compatibility List**](https://github.com/optiscaler/OptiScaler/wiki/FSR4-Compatibility-List)

### **1.** Extract **all** of the Optiscaler files **by the main game exe**.  
> [!IMPORTANT]
> _(for _**Unreal Engine**_ games, look for the _**win_shipping.exe**_ in one of the subfolders, generally **`<path-to-game>\Game-or-Project-name\Binaries\Win64 or WinGDK\`**, **ignore** the `Engine` folder)_  
> 
> **Example paths** 
> * _`Expedition 33\Sandfall\Binaries\Win64`_, `Jedi Survivor\SwGame\Binaries\Win64`
> * `Cyberpunk 2077\bin\x64`, `HITMAN 3\Retail` 
> * `Warhammer 40,000 DARKTIDE\binaries`, `The Witcher 3\bin\x64_dx12`

### **2.** Run the appropriate `setup.bat` script for automating the renaming process. BAT install should work for the vast majority of cases.  
> [!TIP]
> **2a.** For **AMD/Intel**, about using **DLSS Inputs** - it is necessary to select **Yes** if you intend to use Nukem mod, if you want Reflex->AL2 conversion, and especially if the game has only DLSS
> * Selecting **No** to DLSS Inputs should **modify Optiscaler.ini** and change `Dxgi=auto` to **`Dxgi=false`**.
>   * _This disables Dxgi spoofing_
>  
> * If **AMD/Intel** selected, BAT will look for **OptiPatcher compatibility** and will ask if you want to download it if support confirmed.
>   * **OptiPatcher** - an Opti plugin used for unlocking DLSS/DLSS-FG inputs, avoids spoofing and performance overhead in supported games. More info available on [OptiPatcher Github](https://github.com/optiscaler/OptiPatcher)
>     * _All patches are made for the latest game version at the time of committing!_
>     * _BAT automatically downloads the latest OptiPatcher.asi from Github, moves it to the `plugins` folder, and sets `LoadAsiPlugins=true` in OptiScaler.ini_
>     * _(OP) in Opti Overlay title means patching is successful and game version is supported_

> [!IMPORTANT]
> * If you get **`Access denied`** error during the install, it's most likely a permissions issue regarding your game folder.
> * If `OptiScaler.dll` exists, please manually rename to a supported filename (e.g. dxgi/winmm.dll) and you are done, no need to run the setup BAT again _(unless you want to disable spoofing too, for that just check above)_

> [!NOTE]
> _For FSR2/3-only games that **don't have DLSS** (e.g. The Callisto Protocol or The Outer Worlds: Spacer's Choice Edition), you have to **provide the `nvngx_dlss.dll`** in order to use DLSS in Optiscaler - download link e.g. [TechPowerUp](https://www.techpowerup.com/download/nvidia-dlss-dll/)_  
> * _If DLSS is still crashing, try using OptiScaler as `d3d12.dll`_

### **3.** If the batch file wasn't successful, please check the [Manual](Manual-Installation) steps.  

---

> [!NOTE]
> * Pressing **`Insert`** should open the Optiscaler **Overlay** in-game with all of the options (_`ShortcutKey=` can be changed in the config file_). 
> * Pressing **`Page Up`** shows the performance stats overlay in the top left, and can be cycled between different modes with **`Page Down`** (_keybinds customisable in the overlay_).  
> * If Opti overlay is instantly disappearing after trying Insert a few times, maybe try **`Alt + Insert`** ([reported workaround](https://github.com/optiscaler/OptiScaler/issues/484) for alternate keyboard layouts).
> * For some games (e.g. Dying Light 2), mouse doesn't work in the overlay, so keyboard navigation is required - Arrow keys, Tab and Space  
>  
> * Added enable/disable **FG shortcut key** - default is **`End`** _(customisable, Keybinds in Overlay, `FGShortcutKey` in INI)_  

For more info, please check [Readme - How it works?](https://github.com/optiscaler/OptiScaler?tab=readme-ov-file#how-it-works)  

> [!TIP]
> ## RTSS
> * If you are using RTSS (MSI Afterburner, CapFrameX), please **enable Use MS Detours API hooking** in RTSS Setup/Settings (and try updating RTSS also if possible).  
> * **XeFG** usually requires **disabling Inject Reflex Markers** to work properly.  
>  
> ![image](https://github.com/optiscaler/OptiScaler/assets/35529761/8afb24ac-662a-40ae-a97c-837369e03fc7)

---
> [!TIP]
> *[1] Linux users should add renamed dll to overrides:*
> ```
> WINEDLLOVERRIDES=dxgi=n,b %COMMAND% 
> ```

> [!IMPORTANT]
> **Please don't rename the ini file, it should stay as `OptiScaler.ini`**.

> [!NOTE]
> ### OptiScaler supports these filenames:
> * dxgi.dll 
> * winmm.dll
> * d3d12.dll  
> * dbghelp.dll  
> * version.dll
> * wininet.dll
> * winhttp.dll
> * OptiScaler.asi _(needs [Ultimate ASI Loader x64](https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases) or similar)_


---

> [!NOTE]
> ### _Example of correct installation_
>  
> ![Installed](https://github.com/user-attachments/assets/dc6cd0d8-99de-48ec-ae8c-310d6bf9fa2e)

---
---
---
---
---

## ARCHIVE

> [!IMPORTANT]
> * **From 0.7.8**, selecting **Yes** to **DLSS Inputs** (as AMD/Intel) no longer creates a `nvngx.dll`, since FakeMichau managed to workaround that. One less step required now if you were doing it manually.   
> * With the changes mentioned above, spoofing working properly means `nvngx replacement: Exists` will be mentioned in the Opti Overlay, and that's the important part, `nvngx.dll: Doesn't Exist` is irrelevant if nvngx replacement exists.

> [!TIP]
> If **AMD/Intel** and **DLSS inputs** aren't visible even after selecting **Yes** during Install, game requires adding [**Fakenvapi**](https://github.com/optiscaler/OptiScaler/wiki/Fakenvapi)

> [!CAUTION]
> ### If you need **Nukem** or **Fakenvapi**, now check their respective pages:
> * [**NukemFG mod**](https://github.com/optiscaler/OptiScaler/wiki/Nukem's-dlssg%E2%80%90to%E2%80%90fsr3)
> * [**Fakenvapi**](https://github.com/optiscaler/OptiScaler/wiki/Fakenvapi)

> * d3d12.dll _(from 0.7.7 nightlies)_  
> * dbghelp.dll _(from 0.7.7 nightlies)_  

~_For **AMD/Intel**, it usually fails at locating the `nvngx_dlss.dll` (devs put it in an unexpected place). In that case, it's enough to follow **Step 3** from Manual install._~  

> [!NOTE]
> ### _Example of correct AMD/Intel installation (with additional Fakenvapi and Nukem mod)_
>  
> ![Installation](https://github.com/user-attachments/assets/977a2a68-d117-42ea-a928-78ec43eedd28)