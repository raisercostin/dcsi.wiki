# Start a image

## Windows 10 on VirtualBox via Vagrant
- download box from: https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/ . Select `vagrant` as the platform.
- add box: `vagrant box add win10 "c:\Downloads\MSEdge - Win10_preview.box"`
- list local installed vagrant boxes: `vagrant box list`
- bring a vagrant file locally: `git clone https://github.com/jnyryan/vagrant-windows10 windows`
- start a vagrant box: `cd windows;vagrant up`
- notes:
  - vagrant folder (the one where you cloned) is automatically shared with the windows. That is the perfect place to put kits.
  - Go to: `Oracle VM VirtualBox>Devices>Install Guest Additions` - and install the cd (to have better integration with guest system).
  - You might want to change the password from `Passw0rd!` to other one.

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
