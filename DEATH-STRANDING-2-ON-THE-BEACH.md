[cols="1,1"]
|===
|**Last Tested Version**
|0.9-pre12

|**Filename**
|`dxgi.dll`

|**OS**
|Win 11 24H2

|**GPU**
|RX 9070XT, 6700XT

|**Upscaler Inputs**
|DLSS, FSR 3.1, XeSS

|**FG Sources**
a|
* DLSSG via SL -> XeFG/FSR-FG
** Devs are currently feeding trash inputs into the DLSS-FG HUDless, so only XeFG and FSR4-FG are useable
* FSR3.1-FG -> XeFG/FSR-FG
** HUDless here isn't perfect, but is a lot better than the DLSSG one

|**Settings**
|-

|**Known Issues**
a|
* DLSS-FG HUDless is currently broken, so only XeFG and FSR4-FG are useable, FSR3-FG won't work properly
** Disable HUDless option under Advanced FG Options will help with smoothness, but HUD will ghost on FSR3-FG
* If DLSS inputs are causing noticeable shimmer, then use XeSS inputs instead.

|**Notes**
a|
* -

|**Reported By**
|TheRazerMD, Bayu
|=== 