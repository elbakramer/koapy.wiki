Ubuntu 기준

```console
sudo apt update
sudo apt install wine wine32 winetricks zenity
WINEARCH=win32 WINEPREFIX=$HOME/.wine32 winecfg
WINEPREFIX=$HOME/.wine32 winetricks cjkfonts
curl -LO https://download.kiwoom.com/web/openapi/OpenAPISetup.exe
WINEPREFIX=$HOME/.wine32 wine OpenAPISetup.exe
```