## Initial checks

> [!IMPORTANT]
> **If you can't open the in-game menu overlay:**
> 
> * Please check that you have installed OptiScaler in the **correct folder** (where the proper game exe is located)
>   * for _**Unreal Engine**_ games, look for the _**win_shipping.exe**_ in one of the subfolders, generally **`<path-to-game>\Game-or-Project-name\Binaries\Win64 or WinGDK\`**, _**ignore** the `Engine` folder_  
>   * **Example paths** - _`Expedition 33\Sandfall\Binaries\Win64`, `Jedi Survivor\SwGame\Binaries\Win64`, `Cyberpunk 2077\bin\x64`, `HITMAN 3\Retail`, `Warhammer 40,000 DARKTIDE\binaries`, `The Witcher 3\bin\x64_dx12`_
> 
> * Check that you have enabled DLSS2+, XeSS or FSR2+ from game options and are opening the overlay **while in-game, not inside game settings**
>   * Some games tend to disable upscalers in Settings menus or inventories _(e.g. Remedy games, RDR2)_, so it's crucial to check while walking around in the game world
> 
> * If you are using **RTSS** (MSI Afterburner, CapFrameX), please try **shutting it down** first. When using **OptiFG**, please disable RTSS for best compatibility.
>   * If closing RTSS helps, then please check below - [**In-Game Menu**](#in-game-menu)
> 
> * If you see the Opti splash message in the bottom left, but can't open the Overlay with Insert (or Alt + Insert), then **try changing the shortcut key**
>   * `ShortcutKey=` in **OptiScaler.ini**, default (auto) is **0x2D** (which corresponds to VK_INSERT/Insert key)
>   * If you want to use e.g. Home button, that would be **0x24** (VK_HOME/Home key) - set `ShortcutKey=0x24`
>   * For all keycode values, you can check this link - [**Virtual-Key Codes**](https://learn.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes)

---

## Table of Contents

* [**In-Game Menu**](#in-game-menu)  
* [**All Games crashing**](#all-games-crashing)  
* [**EGS games crashing with FG**](#egs-games-crashing-with-fg)
* [**OptiFG, Steam Input, Overlays Disabled and Controller not working**](#optifg-steam-input-overlays-disabled-and-controller-not-working)  
* [**Output Scaling greyed out**](#output-scaling-greyed-out)  
* [**Upscale Ratio Override issues**](#upscale-ratio-override-issues)  
* [**Resource Barriers**](#resource-barriers)  
* [**Exposure Texture**](#exposure-texture)  
* [**XeSS issues**](#xess-issues)  
* [**XeFG issues**](#xefg-issues)  
* [**Intel Arc spoofing issues**](#intel-arc-spoofing-issues)  
* [**Performance Issues**](#performance-issues)  
* [**Display Resolution Motion Vectors**](#display-resolution-motion-vectors)  
* [**Graphical Corruption and Crashes**](#graphical-corruption-and-crashes)  
* [**Shader Compilation error on Linux**](#shader-compilation-error-on-linux)  
* [**DirectX 11 with DirectX 12 Upscalers**](#directx-11-with-directx-12-upscalers)  
* [**Legacy In-game Menu**](#legacy-in-game-menu)  

---

## In-Game Menu
* If you are using RTSS (MSI Afterburner, CapFrameX), please **enable Use MS Detours API hooking** in RTSS Setup/Settings (and try updating RTSS also if possible).
* **XeFG** usually requires **disabling Inject Reflex Markers** to work properly.

![image](https://github.com/optiscaler/OptiScaler/assets/35529761/8afb24ac-662a-40ae-a97c-837369e03fc7)

> [!TIP]
> * If Opti overlay is instantly disappearing after trying Insert a few times, maybe try **`Alt + Insert`** ([reported workaround](https://github.com/optiscaler/OptiScaler/issues/484) for alternate keyboard layouts).
> * For some games (e.g. Dying Light 2), **mouse doesn't work in the overlay**, so **keyboard navigation** is required - Arrow keys, Tab and Space
> * Sometimes pressing **Esc** to pause the game unlocks the mouse input in the overlay  

## All Games crashing

We've identified some apps which seem to inject in all processes, conflicting with OptiScaler and thus causing the games to crash, generally on boot.

> [!WARNING]
> **Problematic apps:**
> * Windhawk
> * MacType

> [!NOTE]
> **FIX**  
>  
> **Starting from OptiScaler 0.9-final, Opti already automatically blocks these apps from hooking into games!**  
> * ~~Either **disable the afformentioned problematic apps**, or add crashing games to the **app's Exclusion List**~~
> * ~~_Probably easier just to turn off the apps_~~

## EGS games crashing with FG

EGS/EOS Overlay has been identified to cause crashes when using Frame Generation options through OptiScaler.  
  
_Solution was to either set `DisableOverlays=true` in OptiScaler.ini or manually rename the EOS DLLs._

> [!NOTE]
> **Starting from Opti 0.9, we're automatically blocking EGS/EOS Overlay when FG Inputs/Outputs are selected in OptiScaler.**

## OptiFG, Steam Input, Overlays Disabled and Controller not working
> [!NOTE]
> **IMPORTANT NOTES**
> * Due to compatibility issues, Optiscaler automatically disables overlays when OptiFG is enabled (Steam, RTSS, Ubisoft, EA App, Overwolf).  
> * _This seems to include **Steam Input**, which gets blocked too which can mess with controller layouts. If you're having **issues with your controller**, try setting `DisableOverlays=false` in `Optiscaler.ini`._  

## Output Scaling greyed out

* This generally happens on Unreal Engine games as the game sends Dilated Motion Vectors which aren't supported by Output Scaling.

> [!NOTE]
> **Solution**
> * To unlock OS, disable Dilated MVs through Engine.ini - check [Wiki link](https://github.com/optiscaler/OptiScaler/wiki/Unreal-Engine-Tweaks)

## Upscale Ratio Override issues

* Some games don't support DLAA/Native AA since they were never configured for it. That's when overriding the Upscale Ratio to 1.0 causes a problem.
* **Problem** - overriding to Upscale Ratio 1.0 disables the upscaler and OptiScaler says _"Please activate XeSS/DLSS/FSR"_

> [!NOTE]
> **Solution**
> * These games require **atleast 1.01 ratio override!**
> * _For games that check the ratio each frame, if you're overriding from the Opti Overlay, it is recommended to first write 1.1, then add the 0 in-between to get 1.01, in order to avoid the upscaler disabling itself._
> * If you want to override through OptiScaler.ini, check here for [overriding all presets](https://github.com/user-attachments/assets/82a5f950-fb25-44a9-898f-60ef289296b8) or [overriding per-preset](https://github.com/user-attachments/assets/ee685898-a85b-45eb-b935-9b375b293bd4)

## Resource Barriers
* The Unreal Engine DLSS plugin is known to send DLSS resources in the wrong state.  
* Normally OptiScaler checks engine info from NVSDK and automatically enables necessary fixes for Unreal Engine games, but some games do not report engine info correctly.  
* This problem usually manifests itself as colored areas at the bottom of the screen or dark/black blocks at top right corner of the screen.
---
<details>
<summary><b> Click here for screenshot examples </b></summary>

![christmas lights](https://github.com/optiscaler/OptiScaler/blob/master/images/christmas.png)<br>*Deep Rock Galactic*
  
![rdna4_fun](https://github.com/user-attachments/assets/ee1fe9f7-021d-4b22-85a8-86d52ffbf35f)<br>*Ghostrunner 2*

</details>

---
> [!NOTE]
> Workaround is to set `ColorResourceBarrier=4` from `OptiScaler.ini` or select `RENDER_TARGET` for `Color` at `Resource Barriers (Dx12)` from the in-game menu.

## Exposure Texture
* Sometimes games exposure texture format is not recognized by upscalers. 
* Most of the time manifests itself as crushed colors (especially in dark areas) or white screens instead of normal rendering with XeSS (like Jedi Survivor). 
---
<details>
<summary><b> Click here for screenshot examples </b></summary>

![exposure](https://github.com/optiscaler/OptiScaler/blob/master/images/exposure.png)<br>*Shadow of the Tomb Raider*

</details>

---
> [!NOTE]
> In most cases, enabling `AutoExposure=true` in `OptiScaler.ini` or selecting `Auto Exposure` in `Init Parameters` from the in-game menu should fix these issues.

## XeSS issues
### Black/garbled/white screen, crashes or degraded performance over time
* Some users have reported that when using XeSS upscaler backend, the result is a black/garbled screen with UI or crashes (in Guardians of the Galaxy e.g.). 

**For Unreal Engine games, only UE XeSS -> Opti XeSS/FSR4 work!**
* _Regarding XeSS inputs, since Unreal Engine plugin does not provide depth, replacing in-game XeSS breaks other upscalers (e.g. Redout 2 as a XeSS-only game), but you can still apply RCAS sharpening to XeSS to reduce blurry visuals._

> [!NOTE]
> * Try **turning on Auto Exposure** if it's disabled as some games require AE enabled for XeSS to work properly.
> * If the game crashes with XeSS, or performance degrades over time (e.g. **GTX 1600 series**, [example](https://github.com/optiscaler/OptiScaler/issues/468#issuecomment-2935149409)), please try setting these options in `OptiScaler.ini`

```ini
; Building pipeline for XeSS before init
; true or false - Default (auto) is true
BuildPipelines=false

; Creating heap objects for XeSS before init
; true or false - Default (auto) is false
CreateHeaps=false
```
* OUTDATED WITH NEWER XESS - In some cases downloading the latest version of [DirectX Shader Compiler](https://github.com/microsoft/DirectXShaderCompiler/releases) and extracting `dxcompiler.dll`, `dxil.dll` from `bin\x64\` next to the game exe file resolved this issue.

## XeFG issues
* XeFG requirements and issues are already explained in their own section in the **FG Options** Wiki entry.
  * [Frame Generation Options](https://github.com/optiscaler/OptiScaler/wiki/Frame-Generation-Options#xefg-requirements)

## Intel Arc spoofing issues
* Intel Arc GPUs seem to present weird colour "rainbow" artifacts in some games when spoofing to Nvidia (e.g. Robocop Rogue City, STALKER 2). 
* Also check [below](#graphical-corruption-and-crashes) for more UE5 issues
---
<details>
<summary><b> Click here for screenshot examples </b></summary>

![Intel Arc spoofing issue](https://github.com/user-attachments/assets/aa7e5660-14ae-488f-9dde-eb711908648f)


</details>

---
> [!NOTE]
> **Solution** 
> * Either disable spoofing with `Dxgi=false` in OptiScaler.ini and use FSR or XeSS inputs
> * Or use [OptiPatcher](https://github.com/optiscaler/OptiPatcher) if that game is supported

## Performance Issues
* In general XeSS is heavier than FSR for GPUs, so it's expected to be have lower performance even on Intel Arc GPUs.
* As a result of spoofing to an Nvidia card to enable DLSS, some games would use an Nvidia-optimized codepath which may result in lower performance on other GPUs.
  * **AMD/Intel users** can always take a look at [OptiPatcher](https://github.com/optiscaler/OptiPatcher) - an **ASI Plugin for OptiScaler** for exposing DLSS/DLSS-FG inputs without spoofing in **supported games**.

## Display Resolution Motion Vectors
* Sometimes games would set the wrong `DisplayResolution` init flag, resulting in excessive motion blur. 
* Setting or resetting `DisplayResolution` would help resolve this issue.
---
<details>
<summary><b> Click here for screenshot examples </b></summary>

![mv wrong](https://github.com/user-attachments/assets/e10f3e2e-c2a8-4167-a474-8a128e8870dd)<br>*Deep Rock Galactic*

</details>

---

## Graphical Corruption and Crashes
* As mentioned above, spoofing an Nvidia card can cause games to use special codepaths that can cause graphichal corruptions. 
* Screenshot below is from a pre-UE 5.3 game where these blue texture corruptions used to be seen - The Talos Principle 2, Black Myth Wukong, Ranch Simulator...
> [!NOTE]
> * If possible disable spoofing and use FSR or XeSS inputs on these situations, or use [OptiPatcher](https://github.com/optiscaler/OptiPatcher) on supported games.
---
<details>
<summary><b> Click here for screenshot examples </b></summary>

![talos principle 2](https://github.com/optiscaler/OptiScaler/blob/master/images/talos.png)<br>*Talos Principle 2*

</details>

---
* And crashes, especially when raytracing is enabled.

## Shader Compilation error on Linux
* If you are using OptiScaler with Linux and you have problems with `RCAS`, `Reactive Mask Bias` or `Output Scaling`, you will probably notice this message in your logs.
```
CompileShader error compiling shader : <anonymous>:83:26: E5005: Function "rcp" is not defined.
```
> [!NOTE]
> * To solve this problem you can use `Precompiled Shaders` option from menu or install `d3dcompiler_47` with `WineTricks`/`ProtonTricks`. OptiScaler uses custom shaders for these features and depends on this compiler file to compile these shaders at runtime. 

## DirectX 11 with DirectX 12 Upscalers
* These implementations use a background DirectX 12 device (D3D11on12) to be able to use DirectX 12-only upscalers. There is an up-to 10-15% performance penalty for this method, but allows many more upscaler options. 

## Legacy In-game Menu
* Please try opening menu while you are in-game (while 3D rendering is happening)

* On some system and game combinations, opening the old in-game menu may cause the game to crash or cause graphical corruption (especially in Unreal Engine 5 games).

<details>
<summary><b> Click here for screenshot examples </b></summary>

![Banishers](https://github.com/optiscaler/OptiScaler/blob/master/images/banishers.png)<br>*Banishers: Ghosts of New Eden*

</details>

* In games that use Unity Engine, legacy in-game menu will be upside down.

<details>
<summary><b> Click here for screenshot examples </b></summary>

![barrel roll](https://github.com/optiscaler/OptiScaler/blob/master/images/upsidedown.png)<br>*Sons of Forest*

</details>
