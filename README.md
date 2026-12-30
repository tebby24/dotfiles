# tebby24's arch linux dots

managed by [chezmoi](https://www.chezmoi.io/)

includes configuration for:
- openbox
- zsh
- alacritty
- tmux
- neovim 
- rofi
- fcitx5

setup for use with a single monitor

## setup a new computer
### install relevant packages
```shell
sudo pacman -Syu chezmoi git
```
```shell
chezmoi init tebby24
```
```shell
chezmoi apply -v
```

API keys and other secrets are not managed by chezmoi; see [secrets](#secrets--api-keys) below.

### enable LightDM at boot
```shell
sudo systemctl enable lightdm
```


### setup ssh key with github
must be performed for __each user__ on the machine
this is necessary to push dotfile changes to the remote repo

generate an ssh key
```shell
ssh-keygen -t ed25519 -C "enterted@gmail.com"
```

copy the public key to your clipboard
```shell
xclip -selection clipboard < ~/.ssh/id_ed25519.pub
```
navigate to https://github.com/settings/ssh/new

title the SSH key: _hostname (username)_

determine your machine's hostname with `cat /etc/hostname`

### configure keyd
enable and start keyd in systemd
```shell
sudo systemctl enable keyd --now
```

paste the following into `/etc/keyd/default.conf`:
```
[ids]
*

[main]

capslock = leftcontrol
leftcontrol = capslock

leftalt = leftmeta
leftmeta = leftalt
```

### configure natural scrolling
paste the following into `/etc/X11/xorg.conf.d/40-libinput-natural-scrolling.conf`
```
Section "InputClass"
    Identifier "Enable natural scrolling for all devices"
    MatchDriver "libinput"
    Option "NaturalScrolling" "true"
EndSection
Section "InputClass"
    Identifier "Touchpads"
    MatchIsTouchpad "on"
    MatchDriver "libinput"
    Option "NaturalScrolling" "true"
EndSection
```
log out and log back in

### write chezmoi config
create the configuration file
```shell
touch ~/.config/chezmoi/chezmoi.toml
```

fill in the config using the following template

```toml
[data]
network_interface = "wlan0"
wallpaper = "minami-ke.jpg"

[git]
autoCommit = true
autoPush = true

[edit]
apply = true
command = "nvim"
```

### secrets / API keys
`~/.config/secrets/` is **not managed by chezmoi**. It is kept out of the dotfiles repo so secrets are never committed and `chezmoi apply`/`update` never needs to unlock a password manager. Restore these files manually from Proton Drive on each machine.

Expected files (each contains only the key, with no quotes or extra text):

| File | Used by |
| --- | --- |
| `~/.config/secrets/google-ocr-key` | `scrot-ocr` |
| `~/.config/secrets/google-tts-key` | `gctts` |
| `~/.config/secrets/openrouter-tts-key` | `tts` |

Optionally, `~/.config/secrets/chinese-tools.env` is referenced by `dot_config/chinese-tools/config.toml`.

Create the directory and copy the files into it from Proton Drive, then restrict permissions:
```shell
install -d -m 700 ~/.config/secrets
# copy the key files from Proton Drive into ~/.config/secrets/
chmod 600 ~/.config/secrets/google-ocr-key \
           ~/.config/secrets/google-tts-key \
           ~/.config/secrets/openrouter-tts-key
```

The scripts print which file is missing, empty, or unreadable (and how to fix it) if a key has not been restored yet.
