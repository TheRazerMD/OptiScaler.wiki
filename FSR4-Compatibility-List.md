## GPUs
* FSR4 is <ins>**officially**</ins> supported only on AMD Radeon RX 9000 GPUs and higher.

## APIs
* FSR4 doesn’t <ins>**officially**</ins> support Vulkan or DX11 yet. 
  * Starting from OptiScaler version 0.9, both can be used through a DX12 interop (select FSR3.X/4 w/Dx12 in OptiScaler's upscaler list).

## Games
* Since AMD's 25.9.1 drivers, FSR4 can be globally injected through the `AMD FSR Upscaling` toggle in Adrenalin, adding theoretical support for all FSR3.1 DX12 games that use signed DLLs.
  * To browse AMD's list of 200+ games with FSR4 support, click [here](https://www.amd.com/en/products/graphics/technologies/fidelityfx/supported-games.html).
  * To browse OptiScaler's list of 600+ games with FSR4 support, click [here](Compatibility-List).

## Issues
* For **already documented fixes and workarounds**, check the [general compatibility list](Compatibility-List) first (game titles are hyperlinked if existing).  
* For **Luma Unreal Engine**, check [Luma UE](Compatibility-List#luma-unreal-engine).  
* For **Linux specific** information, check [FSR4 Linux Setup](#fsr4-linux-setup).

### Table of Contents
* [FSR4 on Windows 10](fsr4-on-windows-10)
* [Image Quality](image-quality)
* [Black artifacts with FSR4.0.1+ in some games](black-artifacts-with-fsr401-in-some-games)
* [FSR4 shimmering on Unreal Engine DX11](fsr4-shimmering-on-unreal-engine-dx11)
---

### FSR4 on Windows 10
* [**PotatoOfDoom**](https://github.com/PotatoOfDoom) added experimental support for updating the DirectX 12 Agility SDK which should **help games crashing on Windows 10 with FSR4**.  
  * Set `FsrAgilitySDKUpgrade=true` in **OptiScaler.ini** (make sure you have copied the `D3D12_Optiscaler` folder from the OptiScaler archive into the game folder).
---

### Image Quality
**If you have image quality issues, please try changing `non-linear sRGB` & `Non-linear PQ` settings**  
* FSR4 doesn't officially support **Ultra Quality (UQ)** preset and may exhibit broken rendering, white screen flashes, flickering, artifacting, etc in some games.
  * Solution: either try the `Non-Linear colour space` toggle or stick to **Quality/Native AA**.  
![image](https://github.com/user-attachments/assets/6328dd19-274f-4be1-a2b5-acaea8cba102)
* **RDNA3 on Linux** will have broken visuals unless this command is set: `DXIL_SPIRV_CONFIG=wmma_rdna3_workaround`.
---

### Black artifacts with FSR4.0.1+ in some games
![image](https://github.com/user-attachments/assets/7fc9e247-94cf-4e5f-a2a3-e7df07b37ee0)
* **Presented with weird black artifacts on the top and bottom of your screen during movement, as shown in the image**  
* Seems to happen on some games when FSR 4.0.1+ uses a preset ratio above Quality (1.5), meaning Native AA (1.0) or Ultra Quality (1.3) may cause this issue.  
* Affected games: Horizon Forbidden West, Cyberpunk 2077, STALKER 2, STAR WARS Jedi: Survivor.  
**Workaround:**
  * Switch to a preset like Quality or lower.  
or  
  * Download the [FSR4.0.0](https://github.com/user-attachments/files/20740129/FSR.4.0.0.-.1.0.0.39849.zip) `amdxcffx64.dll` file and place it in the game folder. OptiScaler will use the local 4.0.0 DLL instead of the global driver's FSR4 for that particular game.  
  * To downgrade back to FSR 4.0.0 on OptiScaler 0.7.9+, you'll also have to remove the `amd_fidelityfx_upscaler_dx12.dll` and `amd_fidelityfx_framegeneration_dx12.dll` files from the OptiScaler archive and paste the FSR3.1.4 file from the FFX 1.1.4 SDK/OptiScaler 0.7.8 before pasting the FSR4.0.0 `amdxcffx64.dll`.
---

### FSR4 shimmering on Unreal Engine DX11 
* Shimmering seems to be related to **dilated motion vectors** when using **DLSS inputs** in **DX11**  
* To disable dilated motion vectors:
  * Add the following lines into the game's `Engine.ini` file:
```ini
[SystemSettings]
r.NGX.DLSS.DilateMotionVectors=0  
```
  * Check [PCGamingWiki](https://www.pcgamingwiki.com) in the `Configuration file(s) location` section to find out where your game's respective `Engine.ini` file exists.
  * If the **`Engine.ini` doesn't exist**, you'll have to **create it** and possibly make it **Read-Only** if the game deletes it on boot.
* **If you're using/forcing Native AA** (1.0 scaling), you can **disable Dilated MV** under `Advanced Init Flags` in OptiScaler overlay without editing the `Engine.ini` file.
  * This **_won't work for upscaling presets_** (e.g. Quality), as motion vectors will be broken due to mismatched resolution.

## Linux Setup
* _**FSR 4.1 requires [Proton GE 10-34](https://github.com/GloriousEggroll/proton-ge-custom/releases) or any other up-to-date Proton which contains the latest VKD3D, which added FSR 4.1/FFX SDK 2.2 support in order to work**_  
* _Also requires `Mesa 25.2+` for FSR4-FG to work and setting `Proton prefix` to **Windows 11** with Winecfg (might require per-game)_
  * To downgrade back to FSR 4.0.0 on OptiScaler 0.7.9+, you'll also have to remove the `amd_fidelityfx_upscaler_dx12.dll` and `amd_fidelityfx_framegeneration_dx12.dll` files from the OptiScaler archive and paste the FSR3.1.4 file from the FFX 1.1.4 SDK/OptiScaler 0.7.8 before pasting the FSR4.0.0 `amdxcffx64.dll`.
  
Setup guide is for Linux Proton with FSR4 
* Use [ProtonUp-QT](https://github.com/DavidoTek/ProtonUp-Qt) or similar to download and install a supported version of proton for steam games. When installing a new version with steam make sure that steam is closed or restart steam to access the installed version.
* Grab one of the following:
  * [Proton-EM](https://github.com/Etaash-mathamsetty/Proton) 10.0-2D+
  * [Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom) 10.4+
  * [proton-cachyos](https://github.com/CachyOS/proton-cachyos) 10.0-20250623+
  * Steam Proton Experimental Bleeding Edge
* Extract the proton into `~/.local/share/Steam/compatibilitytools.d/`, then either set this proton globally in steam as default or manually set game to use it.
* Env Vars/Settings (e.g Steam Launch Options) <br>
    RDNA4: `PROTON_FSR4_UPGRADE=1` <br>
    RDNA3: `PROTON_FSR4_UPGRADE=1` + `DXIL_SPIRV_CONFIG=wmma_rdna3_workaround`, and in OptiScaler.ini set`Fsr4Update=true`
* Make sure to be on Mesa 25.2.0 or newer.
* Setup OptiScaler as usual and all should work. :)