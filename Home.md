# Set-up

## Fedora

```
sudo dnf install libappindicator
```

## Arch Linux

On Arch Linux, it looks like we need these packages:

```shell-session
$ sudo pacman -S libindicator-gtk{2,3} lib32-libindicator-gtk{2,3} --needed
```

The extension works without them, but [some apps need them](https://github.com/ubuntu/gnome-shell-extension-appindicator/issues/195).