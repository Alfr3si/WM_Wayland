# WM_Wayland

### These are elements of my enviroment in wayland

# sway

![sway](assets/sway.png)

# hyprland

![hypr](assets/hypr.png)

# niri

![niri](assets/niri.png)

# Install the following packages

- sway or hyprland or niri
- sddm
- waybar
- foot
- fuzzel
- kitty
- fastfetch
- pacman-contrib
- pipewire
- pipewire-pulse
- wireplumbler
- brightnessctl
- htop
- curl
- autotiling
- swww
- network-manager-applet
- xdg-desktop-portal
- xdg-desktop-portal-hyprland
- xdg-desktop-portal-wlr
- hyprlock
- bat
- mako

# install packages of AUR

- waypaper

# Tip

### Create ~/.config/systemd/user/swayidle.service. With the following contents:

```bash
    [Unit]
    PartOf=graphical-session.target
    After=graphical-session.target

    [Service]
    ExecStart=/usr/bin/swayidle -w timeout 300 'hyprlock' timeout 600 'swaymsg "output * power off"' resume 'swaymsg "output * power on"' before-sleep 'hyprlock'
    Restart=on-failure
```

### Then, run systemctl --user daemon-reload and add it to the niri session:

```bash
    systemctl --user add-wants niri.service swayidle.service
```
