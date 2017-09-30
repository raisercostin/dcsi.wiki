# Start a image
- add box
    `vagrant box add win10 "c:\Downloads\MSEdge - Win10_preview.box"`
- list local installed vagrant boxes
    `vagrant box list`
- bring a vagrant file locally
    `git clone https://github.com/jnyryan/vagrant-windows10 windows`
- start a vagrant box
    `cd windows;vagrant up`

# Options
- Virtual machines:
  - VirtualBox
  - Vagrant
  - HyperV (Windows)
  - VMware (Windows, Mac)
  - Parallels (Mac)

# Existing Images
- Where to find images:
  - windows: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/
    "Test Microsoft Edge and versions of IE8 through IE11 using free virtual machines you download and manage locally."
    The password to your VM is "Passw0rd!"

# Create Own Images
You can create your own images. VirtualBox can create them with the free version.

## Windows on Vagrant
- https://github.com/jnyryan/vagrant-windows10

## Windows
Some tutorials here:
- https://www.extremetech.com/computing/198427-how-to-install-windows-10-in-a-virtual-machine
- https://superuser.com/questions/961322/find-a-windows-10-iso-to-install-it-in-a-virtual-machine
