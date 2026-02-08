**Automatic**

* Should be enough to run `Remove OptiScaler.bat`

**Manual**

* _Run `DisableSignatureOverride.reg` file if previously enabled, then delete `EnableSignatureOverride.reg`, `DisableSignatureOverride.reg`_ - _**LEGACY**_  

* Delete **renamed** `OptiScaler.dll` (for old versions, it's `nvngx.dll`), `OptiScaler.ini` files (if you used Fakenvapi and/or Nukem mod, then also delete `fakenvapi.ini`, `fakenvapi.dll`, `nvapi64.dll` and `dlssg_to_fsr3` files)  

* Delete `D3D12_Optiscaler`, `Licenses` folders

* If there was a `libxess.dll` file and you have backed it up, delete the new file and restore the backed up file. If you overwrote/replaced the old file, **DO NOT** delete `libxess.dll` file. If there was no `libxess.dll` before, it's safe to delete. Same goes for FSR files (`amd_fidelityfx`).  