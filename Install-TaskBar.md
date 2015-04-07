### Installing on the GNOME Shell Extensions website (Version 41)    
Visit [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) and click the On/Off button on the top left side to install TaskBar. Once installed you can use the On/Off button to activate/deactivate TaskBar.    
    
##### Uninstall:    
Visit [https://extensions.gnome.org/local/](https://extensions.gnome.org/local/) to see your installed extensions. Click the red uninstall (X) button next to TaskBar.    
    
***    
    
### Alternative installation from the GNOME Shell Extensions website (Version 42)    
Download the TaskBar zip file from [https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4820](https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4820) or [https://extensions.gnome.org/review/download/4820.shell-extension.zip](https://extensions.gnome.org/review/download/4820.shell-extension.zip)   
_Terminal_:    
`wget -O /tmp/taskbar.zip "https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4820"`    

Extract the zip file to the new folder TaskBar@zpydr in the extensions directory.    
_Terminal_:    
`unzip /tmp/taskbar.zip -d "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
    
Restart GNOME Shell (Alt-F2 + r).  
  
Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings).    
    
##### Uninstall:    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
    
Restart GNOME Shell (Alt-F2 + r).    
    
***    
    
### Installing from the GitHub website (Version 42 + new commits)   
Download the TaskBar zip file from [https://github.com/zpydr/gnome-shell-extension-taskbar/archive/master.zip](https://github.com/zpydr/gnome-shell-extension-taskbar/archive/master.zip)   
_Terminal_:    
`wget -O /tmp/taskbar.zip "https://github.com/zpydr/gnome-shell-extension-taskbar/archive/master.zip"`    

Extract the zip file to the new folder TaskBar@zpydr in the extensions directory.    
_Terminal_:    
`unzip /tmp/taskbar.zip -d "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
    
Restart GNOME Shell (Alt-F2 + r).  
  
Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings).    
    
##### Uninstall:    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
    
Restart GNOME Shell (Alt-F2 + r).    
    
***    
    