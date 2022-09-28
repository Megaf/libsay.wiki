`article up to date up to libsay version 1.3-202209.28.193000`

# Install Instructions

## Adding libsay to your shell

* In this instruction we are going to install
the **libsay** to the directory **~/.local/lib**.
* All commands are run with user privs.
* Simply copy each `command` and paste it on your terminal.
* The **.bashrc** file is a list of commands your system runs when you login.

**Instructions**

1. To help us out, let's set some variables first.
 1. `install_dir="$HOME/.local/lib"` # Install location for libsay.
 2. `download_dir="/tmp"` # Download destination.
 3. `download_url="https://github.com/Megaf/libsay/releases/latest/download/libsay"` # libsay's url.
2. Download the latest release for libsay.
 1. `wget "$download_url" -O "$download_dir/libsay"`
3. Create a directory where **libsay** will be installed to:
 1. `mkdir -p "$install_dir"`
4. Copy libsay to your **libs** directory.
 1. `cp "$download_dir/libsay" "$install_dir"/`
5. "Install" libsay to your **.bashrc** file.
 1. Make a backup of the **.bashrc** file.
     1. `cp -a ~/.bashrc ~/.bashrc.backup`
 2. Add source libsay to the end of .bashrc.
     1. `echo "source $install_dir/libsay" >> ~/.bashrc`
6. [Check Usage in the wiki to learn how to use libsay!](https://github.com/Megaf/libsay/wiki/Usage)

## Adding libsay to your project

**Instructions**

* In this instruction we are going to install
the **libsay** to the directory **Your_Project/libs**.
* All commands are run with user privs.
* Simply copy each `command` and paste it on your terminal.
* Please replace **Your_Projects** with the full "PATH" of your Project.

1. To help us out, let's set some variables first.
 1. `install_dir="/Your_Projects/libs"` # Install location for libsay.
 2. `download_url="https://github.com/Megaf/libsay/releases/latest/download/libsay"` # libsay's url.
2. Create a directory where **libsay** will be installed to:
 2. `mkdir -p "$install_dir"`
3. Download the latest release for libsay to your projects libs directory.
 1. `wget "$download_url" -O "$install_dir/libsay"`
4. Add libsay to your your project.
 1. Add the following source line to the beginning of your projects.
     1. `source ./libs/libsay`
5. [Check Usage in the wiki to learn how to use libsay!](https://github.com/Megaf/libsay/wiki/Usage)

You are all set! Now you can use libsay's commands and functions!

For more information [Check the Wiki!](https://github.com/Megaf/libsay/wiki)
