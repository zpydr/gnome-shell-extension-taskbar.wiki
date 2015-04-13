[GNOME Shell Extensions Website (Version 43)](#gnome-shell-extensions-website-version-43)    
[GNOME Shell Extensions Website Alternative (Version 43)](#gnome-shell-extensions-website-alternative-version-43)    
[GitHub Repository (Version 43 + New commits)](#github-repository-version-43--new-commits)    
[Arch Linux User Repository (AUR) (Version 43 + New commits)](#arch-linux-user-repository-aur-version-43--new-commits)    
[Debian / Ubuntu Launchpad PPA Repository (Version 43 + New commits)](#debian--ubuntu-launchpad-ppa-repository-version-43--new-commits)    
    
***    
    
### GNOME Shell Extensions Website    
(Version 43)    
Visit [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) and click the On/Off button on the top left side to install TaskBar. Once installed you can use the On/Off button to activate/deactivate TaskBar.    
    
##### Uninstall:    
Visit [https://extensions.gnome.org/local/](https://extensions.gnome.org/local/) to see your installed extensions. Click the red uninstall (X) button next to TaskBar.    
    
***    
    
### GNOME Shell Extensions Website Alternative (Version 43)    
1. Download the TaskBar zip file from [https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4859](https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4859) or [https://extensions.gnome.org/review/download/4859.shell-extension.zip](https://extensions.gnome.org/review/download/4859.shell-extension.zip)   
_Terminal_:    
`wget -O /tmp/taskbar.zip "https://extensions.gnome.org/download-extension/taskbar@zpydr.shell-extension.zip?version_tag=4859"`    

2. Extract the zip file to the new folder TaskBar@zpydr in the extensions directory.    
_Terminal_:    
`unzip /tmp/taskbar.zip -d "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
_or for systemwide use_:    
`unzip /tmp/taskbar.zip -d /usr/share/gnome-shell/extensions/TaskBar@zpydr`    
    
3. Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
4. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings)    
_or via Terminal_:    
_List the enabled extensions_:    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_:    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Uninstall:    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
_or systemwide_:   
`rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr`    
    
Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
***    
    
### GitHub Repository (Version 43 + New commits)    
1. _Clone the repository once_:    
_Terminal_:    
`git clone https://github.com/zpydr/gnome-shell-extension-taskbar.git "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
_or for systemwide use_:    
`git clone https://github.com/zpydr/gnome-shell-extension-taskbar.git /usr/share/gnome-shell/extensions/TaskBar@zpydr`    
    
2. Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings)    
_or via Terminal_:    
_List the enabled extensions_:    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_:    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Update:    
_Terminal_:    
`git --git-dir="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr/.git" --work-tree="$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr" pull`    
_or systemwide_:    
`git --git-dir=/usr/share/gnome-shell/extensions/TaskBar@zpydr/.git --work-tree=/usr/share/gnome-shell/extensions/TaskBar@zpydr pull`    

##### Uninstall:    
_Terminal_:    
`rm -r "$HOME/.local/share/gnome-shell/extensions/TaskBar@zpydr"`    
_or systemwide_:   
`rm -r /usr/share/gnome-shell/extensions/TaskBar@zpydr`    
    
Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
***    
    
### Arch Linux User Repository (AUR) (Version 43 + New commits)    
1. Download and install TaskBar from the AUR:    
_Terminal_:    
`mkdir "$HOME/builds"`    
`wget -O "$HOME/builds/taskbar.tar.gz" "https://aur.archlinux.org/packages/gn/gnome-shell-extension-taskbar/gnome-shell-extension-taskbar.tar.gz"`    
`tar -C "$HOME/builds" -xvf "$HOME/builds/taskbar.tar.gz"`    
`cd "$HOME/builds/gnome-shell-extension-taskbar" && makepkg -s`    
`pacman -U gnome-shell-extension-taskbar-*-any.pkg.tar.xz`    
`rm "$HOME/builds/taskbar.tar.gz"`
    
2. Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
3. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings)    
_or via Terminal_:    
_List the enabled extensions_:    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_:    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Uninstall:    
_Terminal_:       
`pacman -Rs gnome-shell-extension-taskbar`    
`rm -rf "$HOME/builds/gnome-shell-extension-taskbar"`    
    
Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
***    
    
### Debian / Ubuntu Launchpad PPA Repository (Version 43 + New commits)    
1. Add the repository:    
_Terminal_:    
`add-apt-repository ppa:zpydr/gnome-shell-extension-taskbar`    
    
2. For Debian only:    
Edit the source list file (Example: Debian Wheezy):    
_Terminal_:    
`gedit /etc/apt/sources.list.d/zpydr-gnome-shell-extension-taskbar-wheezy.list`    
In deb and deb-src: Replace "trusty" with the debian release code name: wheezy    
Save and exit    
    
3. Update the sources list and install:    
`apt-get update`    
`apt-get install gnome-shell-extension-taskbar`    
    
4. Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
5. Enable TaskBar on the extension website [https://extensions.gnome.org/extension/584/taskbar/](https://extensions.gnome.org/extension/584/taskbar/) or with [gnome-tweak-tool](https://wiki.gnome.org/Apps/GnomeTweakTool) (Advanced Settings)    
_or via Terminal_:    
_List the enabled extensions_:    
`gsettings get org.gnome.shell enabled-extensions`    
_Add TaskBar to the list (Example)_:    
`gsettings set org.gnome.shell enabled-extensions "['netspeed@hedayaty.gmail.com', 'weather-extension@xeked.com', 'TaskBar@zpydr']"`    
    
##### Uninstall:    
_Terminal_:    
`apt-get remove gnome-shell-extension-taskbar`    
`add-apt-repository --remove ppa:zpydr/gnome-shell-extension-taskbar`    
`apt-get update`    
    
Restart GNOME Shell: [ Alt ]-[ F2 ] + [ r ]    
_or via Terminal_:    
`gnome-shell --replace &`    
    
***    
    