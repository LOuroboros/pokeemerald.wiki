I don't intend for anyone to follow this guide. It's a public record of my own personal setup for the decomps that feels comfortable to me.

If you decide to follow it, do it at your own risk.

## Contents
1. [Installing WSL2 and Setting Up Ubuntu](#1-installing-wsl2-and-setting-up-ubuntu)
2. [Installing devkitPro-pacman and prerequisites for the decomps](#2-installing-devkitpro-pacman-and-prerequisites-for-the-decomps)
3. [Setting up basic alias shortcuts](#3-setting-up-basic-alias-shortcuts)
4. [Setting up Porymap for Linux on Windows](#4-setting-up-porymap-for-linux-on-windows)

## 1. Installing WSL2 and Setting Up Ubuntu
1) Open an instance of Windows PowerShell with Admin. rights and type in `wsl --install`. On newer versions of Windows, this'll install and enable WSL2 and its prerequisites automatically.

2) What that command doesn't do though is to update the Kernel that WSL uses. Normally, `wsl --update` would solve that, but when it doesn't, one can just download its latest version [from here](https://www.catalog.update.microsoft.com/Search.aspx?q=wsl), uncompress it *([I use 7zip](https://www.7-zip.org/download.html))* and install the .msi package normally.

***Note**: You don't want the package for arm64 architectures for obvious reasons. Pick the x64 package, i.e. `wsl_update_x64_8b248da7042adb19e7c5100712ecb5e509b3ab5f.cab`.*

3) Download the latest .appx package of Ubuntu directly from [Microsoft's Learn page](https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions). What I do is to download the .appx package of the latest version of Ubuntu, then open it with 7zip, then I grab all the files inside `CanonicalGroupLimited.UbuntuonWindows_2004.2021.825.0.AppxBundle\Ubuntu_2004.2021.825.0_x64.appx` and move them to a folder of my choice, normally `C:\Users\%USERNAME%\Documents\Ubuntu`.

*Yes, I don't use Windows' Documents folder for documents alone. Sue me.*

4) Open the ubuntu.exe file and go through the usual set up of adding a username and a password.

5) Once the system initializes, use `sudo apt update -y && sudo apt upgrade -y` to update all the packages in the system.

**NOTE**: If for some reason you get an error that ends in "E: Sub-process /usr/bin/dpkg returned an error code (1)", [check this](https://superuser.com/a/1804301).

6) Once the process ends, type in `sudo do-release-upgrade` to update your copy of Ubuntu to the latest Long-Term Support version, which at the time of writing is Ubuntu v22.04.1 specifically.

And when that ends, you'll be back in your Linux filesystem now with an up-to-date copy of Ubuntu 22.04.1, and WSL too.

You can check that with `lsb_release -a` and `uname -r` respectively.

## 2. Installing devkitPro-pacman and prerequisites for the decomps

Now that we have a nice copy of Ubuntu 22.04.1 LTS running, it's time to set up the decomps and their prerequisites.

1) type `wget https://apt.devkitpro.org/install-devkitpro-pacman && sudo bash install-devkitpro-pacman`. This will install [devkitPro Pacman](https://devkitpro.org/wiki/devkitPro_pacman).

2) Once dkp-pacman is installed, type `sudo dkp-pacman -S gba-dev -y` to install the GBA Development Package of devkitPro which contains devkitARM, a necessary toolset to use the decomps.

*The above is a blatant lie, you can skip this and later on install the `binutils-arm-none-eabi` package. I just don't because it's not compatible with copies of Pokeemerald that lack [this PR](https://github.com/pret/pokeemerald/pull/1460), where as devkitARM works with both, old and new copies alike.*

3) Once installed, either type in `source /etc/profile.d/devkit-env.sh` or just restart WSL by typing in `exit` and then doing a Win Key + R -> wsl.

4) Now it's type to install the other packages, so type in `sudo apt install -y build-essential git libpng-dev`.

5) Now it's time to clone and build agbcc, so `git clone https://github.com/pret/agbcc`, `cd agbcc` and then `./build.sh`.

6) Now we'll clone Pokeemerald. First we'll use `cd` to go back to the root of our Linux filesystem and then we'll type in `git clone https://github.com/pret/pokeemerald`.

7) Now we have to "install" Agbcc on the project, so we'll do `cd agbcc` and `./install.sh ../pokeemerald`

And finally we move back to Pokeemerald's folder and build a ROM by typing `cd ../pokeemerald` and invoking `make` to get ourselves a working copy of Pokeemerald! Yay!

## 3. Setting up basic alias shortcuts

Something I always do is to make my workflow more comfortable by introducing `alias` shortcuts to my .bashrc file.

To do that I just type in `cd`, then `nano .bashrc` and then I add my `alias`es and other stuff at the end of the file, like so:

```bash
# Go to root on startup
cd

# Custom terminal alias
PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u:\[\033[01;34m\]\w\[\033[00m\]\$ '

# Change the windows title to "Windows Subsystem for Linux"
case "$TERM" in
xterm*|rxvt*)
    PS1="\[\e]0;Windows Subsystem for Linux: \w\a\]$PS1"
    ;;
*)
    ;;
esac

# Useful Shortcuts
alias desktop='cd /mnt/c/Users/Lunos/Desktop'
```

And then many more `alias`es after `desktop`.

Some of my most used `alias`es are:

```bash
alias open='cmd.exe /C start '
alias openrom='open pokeemerald.gba'
alias maken='make -j$(nproc)'
alias diff='git diff'
alias ugc='ug -niI'
alias mergecon='ug -l -I "<<<<<<<"'
alias cherrypick='git cherry-pick'
alias getcomdate='git show -s --format=%cd'
alias getcomtitle='git log --oneline | grep -i'
alias hardres='git reset --hard'
alias rebase='git rebase -i'
```

I have more, but they're more tailored for my personal use strictly.

*Coincidentally, "ug" refers to [ugrep](https://github.com/Genivia/ugrep), which is the flavor of grep that I use.*

I also have... these ugly turds.

<details>
<summary>Behold... my demons!</summary>

# The ugliest alias ever seen in a Unix environment

`alias species='open include/graphics.h && open src/data/graphics/pokemon.h && open src/data/pokemon_graphics/front_pic_anims.h && open src/pokemon.c && open src/pokemon_animation.c && open src/data/pokemon_graphics/enemy_mon_elevation.h && open src/data/pokemon_graphics/front_pic_table.h && open src/data/pokemon_graphics/front_pic_coordinates.h && open src/data/pokemon_graphics/back_pic_table.h && open src/data/pokemon_graphics/back_pic_coordinates.h && open src/data/pokemon_graphics/footprint_table.h && open src/data/pokemon_graphics/palette_table.h && open src/data/pokemon_graphics/shiny_palette_table.h && open src/pokemon_icon.c && open include/constants/species.h && open src/data/text/species_names.h && open include/constants/pokedex.h && open src/data/pokemon/pokedex_text.h && open src/data/pokemon/pokedex_entries.h && open src/data/pokemon/pokedex_orders.h && open src/data/pokemon/base_stats.h && open src/data/pokemon/level_up_learnsets.h && open src/data/pokemon/level_up_learnset_pointers.h && open src/data/pokemon/tmhm_learnsets.h && open src/data/pokemon/tutor_learnsets.h && open sound/direct_sound_data.inc && open sound/cry_tables.inc && open src/data/pokemon/evolution.h && open src/data/easy_chat/easy_chat_words_by_letter.h'`

# The alternative to the ugliest alias ever seen in a Unix environment
`alias speciesexp='open include/graphics.h && open src/data/graphics/pokemon.h && open src/data/pokemon_graphics/front_pic_anims.h && open src/pokemon.c && open src/pokemon_animation.c && open src/data/pokemon_graphics/enemy_mon_elevation.h && open src/data/pokemon_graphics/front_pic_table.h && open src/data/pokemon_graphics/front_pic_coordinates.h && open src/data/pokemon_graphics/back_pic_table.h && open src/data/pokemon_graphics/back_pic_coordinates.h && open src/data/pokemon_graphics/footprint_table.h && open src/data/pokemon_graphics/palette_table.h && open src/data/pokemon_graphics/shiny_palette_table.h && open src/pokemon_icon.c && open include/constants/species.h && open src/data/text/species_names.h && open include/constants/pokedex.h && open src/data/pokemon/pokedex_text.h && open src/data/pokemon/pokedex_entries.h && open src/data/pokemon/pokedex_orders.h && open src/data/pokemon/base_stats.h && open src/data/pokemon/level_up_learnsets.h && open src/data/pokemon/level_up_learnset_pointers.h && open src/data/pokemon/teachable_learnset_pointers.h && open src/data/pokemon/teachable_learnsets.h && open sound/direct_sound_data.inc && open sound/cry_tables.inc && open src/data/pokemon/evolution.h && open src/data/easy_chat/easy_chat_words_by_letter.h'`
</details>

Anyway, enough going off-the-rails. I have a Pokeemerald project cloned, I can open its files in my default Windows text editor *(Sublime Text)* effortlessly using `open path/to/file` in my terminal. Only one thing is missing, and that is PoryMap.

## 4. Setting up Porymap for Linux on Windows

One can simply download its [latest pre-compiled Windows build](https://github.com/huderlem/porymap/releases), and that would be the end of it.

It can read the Linux filesystem of WSL, it opens WSL paths. It works.

However, reading files from the Windows filesystem that are located in the Linux filesystem is a painfully slow task [for reasons](https://github.com/microsoft/WSL/issues/4197#issuecomment-604592340).

So, is there an alternative? Yes, there is, and that is to compile the Linux version of Porymap and execute that.

[On Windows 11 this is painless thanks to WSLg](https://github.com/microsoft/wslg) which I think acts as an extension to WSL2, meaning no fuckery involved on the user's side. One can compile Porymap normally, boot it up using `./porymap`, and WSL will handle the rest on its own.

However, as expected of Microsoft and despite there being no realistic reason why it should be that way, it's not available on Windows 10.

So what can we do? We can use vcXsrv, which is [an open source](https://sourceforge.net/projects/vcxsrv/) [X Window System](https://en.wikipedia.org/wiki/X_Window_System) [display server](https://en.wikipedia.org/wiki/Windowing_system#Display_server).

It will act as a medium for us to open Linux programs with a GUI on our copy of Windows 10 pretty easily.

The first step is to [download it](https://sourceforge.net/projects/vcxsrv/files/latest/download) and install it.

Then we'll open it from our start menu or desktop shortcut and follow a simple configuration process.

Leave the Display Settings and the Client Settings as they are by default, and in the Extra Settings enable "Disable Access Control" before hitting Next and Finish. [We'll see the icon of vcXsvr on the systray](https://user-images.githubusercontent.com/4485172/200393840-e3110efe-7567-4c96-a0b5-7329c529faa1.png).

Now we need to finish the process by configuring a variable inside our .bashrc, so we go back to WSL and type in the commands `export DISPLAY=$(ip route list default | awk '{print $3}'):0` and `export LIBGL_ALWAYS_INDIRECT=1`.

If we go check our .bashrc, we'll see this at the end of it:

```bash
export DISPLAY=$(ip route list default | awk '{print $3}'):0
export LIBGL_ALWAYS_INDIRECT=1
```

Having done that we need to refresh WSL's awareness of that file by either restarting WSL or typing `source .bashrc`, and then we should be good to go.

Thanks to the fact that we updated to the latest LTS version of Linux Ubuntu earlier, now we have everything we need to compile Porymap without issues.

If we don't, we can simply type `sudo apt install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools`, but I don't remember having to do it myself in my current copy of WSL *(I had to set it up twice for reasons that are irrelevant to this tutorial.)* and I'm too lazy to reinstall everything just to check.

The rest is just cloning [Porymap](https://github.com/huderlem/porymap/) and [following the instructions in its INSTALL.md](https://github.com/huderlem/porymap/blob/master/INSTALL.md#ubuntu) *(starting at invoking `qmake`)*.

After we've built Porymap, we can start it up by typing in `./porymap`, and voilá.

Whenever you have it up and running, the instance of WSL in which you did it will become unusable as it prints terminal feedback from Porymap. You can just open a new window of WSL with Win Key + R -> wsl, no biggie.