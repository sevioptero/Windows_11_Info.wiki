# Habilitar el antiguo menú contextual
```powershell
New-Item -Path "HKCU:\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" -Value "" -Force
```
Tras esto hay que cerrar sesión o reiniciar Explorer.exe.

Fuente: 
* [Disable "Show more options" context menu in Windows 11](https://www.elevenforum.com/t/disable-show-more-options-context-menu-in-windows-11.1589)
* [Enable the Legacy Explorer Context Menu in Windows 11 with PowerShell](https://blog.ironmansoftware.com/powershell-windows-11-context-menu/)
* [How to Get the Old Context Menus Back in Windows 11](https://www.howtogeek.com/759449/how-to-get-full-context-menus-in-windows-11s-file-explorer/)


# Personalización
* [Group Policy Settings Reference Spreadsheet for Windows 11 October 2021 Update (21H2)](https://www.microsoft.com/en-us/download/details.aspx?id=103506)
* [Personalizar la barra de tareas en Windows 11](https://docs.microsoft.com/es-es/windows/configuration/customize-taskbar-windows-11)
* [Personalizar el menú Inicio de Windows 11](https://docs.microsoft.com/es-es/windows/configuration/customize-start-menu-layout-windows-11)


