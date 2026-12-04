# NYXT-HYPRLAND

Why **[noctalia?](https://github.com/noctalia-dev/noctalia)** i found a lot of rice using quickshell as a resault of **Qt/QML framework** causing it too utilize too much resources causing low-entry device hard to reach on heavy rices dotfile or even optimized therefore that's why i chose noctalia-shell it's low footprint built on **C++** and **QtQuick/QML**



**For more seperate config modules with less ram usage please check**     [legacy](https://github.com/NYXTSYSTEM/NYXTHYPRLAND/tree/legacy)


## Dependencies

- **Window Manager**: [hyprland](https://github.com/hyprwm/Hyprland)
- **Compositor**: wayland
- **Terminal Emu**: [kitty](https://sw.kovidgoyal.net/kitty/)
- **Shell**: [noctlia](https://github.com/noctalia-dev/noctalia)
- **Display Manager**: [greetd](https://github.com/kennylevinsen/greetd)
- **noctalia-greetd**: [noctalia-greetd](https://docs.noctalia.dev/greeter/)

## Screenshots

![Desktop Screenshot](.config/screen/screen1.png)
![Desktop Screenshot](.config/screen/screen2.png)
![Desktop Screenshot](.config/screen/screen3.png)

## Installation

1. Clone this repository:
    ```bash
    git clone https://github.com/NYXTSYSTEM/NYXTHYPRLAND.git
    cd NYXTHYPRLAND
    ```   
2. **Install the required dependencies:** for my dots i use **Arch based** distro
    <br>
    **FOR OTHERS DISTRO PLEASE PROCESS WITH EACH DEPENDENCIES DOCS, WIKIS**
    </br>
    ```bash
    sudo pacman -Syu
    sudo pacman -S hyprland kitty zsh ttf-jetbrains-mono ttf-jetbrains-mono-nerd fastfetch noctalia
    ```
    **or** uses AUR helper **It's recommended to use **pacman** instead of an AUR helper because it's faster and more secure. Only use AUR helper when a package isn't in the official Arch repos.**
    ```
    yay -Syu --noconfirm
    yay -S hyprland kitty zsh ttf-jetbrains-mono ttf-jetbrains-mono-nerd fastfetch noctalia
    ```

    **for [noctalia-greetd](https://docs.noctalia.dev/greeter/) please process with the installation pages** or you can ignore it
3. Copy the config files to their respective locations:
    ```
    cp -r .config/* ~/.config/
    ```

4. **Reboot** and then you're good to go enjoy your new setup!

## Keybinds
* super + q = **Terminal**
* super + c = **kill active program**
* super + r = **launcher**
* super + i = **select wallpaper**
* super + u = **random wallpaper**
* super + , = **noctalia settings**
* super + p = **noctalia home**

- - -
 
## Disclaimer

I **DO NOT** own any of these wallpapers. 
<br> All rights are reserved to **[Kuro Games](https://www.kurogames.com/).** </br>

---


<div align="center"><p>

![GitHub last commit](https://img.shields.io/github/last-commit/NYXTSYSTEM/NYXTHYPRLAND)    ![GitHub commit activity](https://img.shields.io/github/commit-activity/w/NYXTSYSTEM/NYXTHYPRLAND)
</p>
</div>

---
