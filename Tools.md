See also http://raisercostin.org/bliki/MyDevelopmentTools
- https://web.archive.org/
# Physical
- keyboard
- mouse
- dual monitor
- chair - https://lifehacker.com/5941523/five-best-office-chairs
  - IKEA Markus
  - Henry Miller
- fast computer
  - memory: 24G
  - SSD
  - procesor: i7 (not i3 or i5 - they lack proper virtualization)
# Environment

## Installing OS

Use some of these:
- rufus - http://rufus.akeo.ie/
- windows media creator - https://www.microsoft.com/en-gb/software-download/windows10
- etcher - https://github.com/resin-io/etcher
- macrium
- easy2boot - www.easy2boot.com/
- YUMI & UUI - www.pendrivelinux.com

## Firmware: BIOS & UEFI
Use BIOS (or BIOS legacy mode for UEFI firmware) not UEFI.
~~Best is to use UEFI~~ (Unified Extensible Firmware Interface) but is still having quircks. BIOS is old __but stable__.
More about it and recommendations at the end at https://www.happyassassin.net/2014/01/25/uefi-boot-how-does-that-actually-work-then/
(!) Advices:
- Prepare firmware
  - enable legacy BIOS (disable UEFI)
    - You'll need to disable secure boot
- UEFI/BIOS must be configured before a OS is installed
- Booting from SDCARD slots doesn't work so you must use a card reader plugged via USB port if you want to use sdcards.
- You cannot have multi UEFI boot since UEFI expects the partition to be exploded.
  "However, E2B can 'switch in' partitions so that the USB drive will then contain a completely different partition such as a FAT32 partition containing EFI boot files. In this way, a single E2B USB drive can contain dozens of partition image files (.imgPTN files) which can each contain UEFI payloads and can be booted via UEFI (or MBR booted). See my blog article here for a more detailed explanation.
  - http://www.easy2boot.com/add-payload-files/adding-uefi-images"

### BIOS Booting
- Use yumi

### UEFI Booting
- The bootable disk
  - Type USB: USB Stick or SDCARD+CARD READER
    - a partition style
      - [ ] master boot record (MBR)
      - [ ] not GUID partition table (GPT)
      - [x] MBR Partition scheme for BIOS and UEFI
    - File system must be FAT32 (that means FAT32 LBA - 0x0C)
    - Rufus created MBR + ESP partition type (0xEF) with no free space available. (
  - UEFI disk has a GPT - (GUID Partition table)
     - rufus - to properly format & make bootable flash drive - http://rufus.akeo.ie/
     - how to use rufus - https://www.itprotoday.com/management-mobility/easily-create-uefi-windows-10-usb-bootable-sticks
     - how to make it GPT(UEFI) bootable - manually - https://www.itprotoday.com/windows-8/q-how-do-i-create-bootable-usb-stick-can-install-uefi-system
  - The UEFI disks should be presented in UEFI firmware prefixed with "UEFI: ..." otherwise they probably are detected the usual legacy BIOS way.
- https://askubuntu.com/questions/737779/how-to-create-a-dual-boot-mode-pen-drive-which-can-support-both-uefi-mode-and-le

## OS
- windows
- linux
  - ubuntu - usable (unity GUI)
  - mint (ubuntu) - usable (simple wiundows like GUI) + commercial apps
  - debian - stability
  - fedora - cutting edge
  - arch - from scratch
  - resources
    - summary - https://lifehacker.com/5889950/how-to-find-the-perfect-linux-distribution-for-you
    - https://distrowatch.com/
- osx

## Windows Administration
Various/toolsets
- [nirsoft](http://www.nirsoft.net/utils)
- [Windows Sysinternals](https://docs.microsoft.com/en-us/sysinternals/)

Performance Debug
- [shellexview](http://www.nirsoft.net/utils/shexview.html) - disable/enable contextual menu items

Cleanup
- CCLeaner
- [DiskCleanup](https://www.computerhope.com/jargon/d/diskclea.htm)

Analyze Space
- WinDirStat

PUP - Potentially Unwanted Program (AntiMalware, anti bloatware)
- Windows XP, 7, Vista, 8
  - ComboFix - https://www.bleepingcomputer.com/download/combofix/
- Windows 10
  - ADWCleaner - recby combofix - https://combofix.org/adwcleaner-download.php
  - https://www.pcmag.com/article/351494/how-to-fix-the-most-annoying-things-in-windows-10

## Shell
- tmux - start persistent shell sessions. you can reconnect to them tmux (https://gist.github.com/MohamedAlaa/2961058)
  - screen - the old alternative
- htop - monitor processors - http://hisham.hm/htop/
- bmon - monitor network
- sensors

# File
# Source
# Information
## Diagrams
- https://www.yworks.com/products/yed - yEd is a powerful desktop application that can be used to quickly and effectively generate high-quality diagrams. yEd is freely available and runs on all major platforms: Windows, Unix/Linux, Mac OS X and [online](https://www.yworks.com/yed-live/).

# Collaboration
# Infrastructure
# Language
# Concepts as Tools

---
# IDE 
  - eclipse jee neon 4.6
    - plugins
       - MouseFeed - (keypromoter for eclipse) - suggest keys to learn for mouse actions
       - csveditor - https://raw.githubusercontent.com/SegFaultError/CsvEdit/master/csvedit.update/
       - UML diagrams (class, sequence) - http://www.objectaid.com/
       - checkstyle - http://eclipse-cs.sourceforge.net/#!/custom-config
         - config https://github.com/google/styleguide
       - Enhanced Class Decompiler (can use: JD, Jad, FernFlower, CFR, Procyon)
         - https://marketplace.eclipse.org/content/enhanced-class-decompiler
         - https://ecd-plugin.github.io/ecd/
         - old: https://www.eclipse.org/community/eclipse_newsletter/2017/february/article8.php
            - why was removed (contained a backdoor): https://0x10f8.wordpress.com/2017/08/07/reverse-engineering-an-eclipse-plugin
    - docs
      - https://www.eclipse.org/eclipse/news/4.6/
      - Tips And Tricks
  - intellij
    - plugins
       - KeyPromoterX - (MouseFeed for intelij) - suggest keys to learn for mouse actions (helps becoming productive by using only keyboard) - https://github.com/halirutan/IntelliJ-Key-Promoter-X
      
# Build 
  - [[Intro to Maven]] - maven-3.5.0
  - plugins
    - checkstyle - http://maven.apache.org/plugins/maven-checkstyle-plugin/plugin-info.html

# Code Review Tools
  - [google style configs](https://github.com/google/styleguide/)
  - checkstyle
    - http://checkstyle.sourceforge.net/
    - google checkstyle config - https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml
    - maven checkstyle

# SCM 
  - linux
    - sudo apt-get install git
  - windows
    - git-2.13.0 - https://github.com/git-for-windows/git/releases/download/v2.13.0.windows.1/Git-2.13.0-64-bit.exe
    - tortoisegit-2.4.0.2 - https://download.tortoisegit.org/tgit/2.4.0.0/TortoiseGit-2.4.0.2-64bit.msi
  - osx
    - SourceTree - GUI for git, for windows too - https://www.sourcetreeapp.com/
    - GitKraken - GUI for git, for Windows and Linux too - https://www.gitkraken.com/

# Text Editors 
  - sublime text - https://www.sublimetext.com/
  - windows
    - notepad++ https://notepad-plus-plus.org/download/
  - linux
    - micro
      - https://github.com/zyedidia/micro (sources project)
      - https://micro-editor.github.io/
      - install with
        ```
        curl https://getmic.ro | bash
        sudo mv micro /usr/bin/
        sudo update-alternatives --install /usr/bin/editor editor /usr/bin/micro 10
        sudo update-alternatives --config editor
        ```
    - alternatives: vi, emacs, mcedit, nano, pico, joe

# Shell
  - windows 
    - cmder - http://cmder.net/
  - linux 
    - bash 
  - osx 
    - bash 

# Remote
## Remote Desktop
- https://wiki.x2go.org/doku.php/doc:newtox2go
  - download: https://code.x2go.org/releases/binary-win32/x2goclient/releases/4.1.0.0-2017.03.11/x2goclient-4.1.0.0-2017.03.11-setup.exe
## Shell 
  - windows 
    - mobaxterm - http://mobaxterm.mobatek.net/
      - ssh 
    - puttytray - https://puttytray.goeswhere.com/
      - ssh 
    - winscp
      - file transfer (covered by Total Commander as well)
  - linux
    - ssh

# OFM - orthodox file manager 
  - windows 
    - totalcmd - https://www.ghisler.com/download.htm
    - FAR - http://farmanager.com/download.php?l=en
    - mc (Midnight Commander port for windows) - https://sourceforge.net/projects/mcwin32/
  - linux        
    - mc (Midnight Commander)
  - java 
    - trolcommander
  - osx
    - [Commander One](https://itunes.apple.com/us/app/commander-one-dual-pane-file-manager/id1035236694?mt=12)
    - mc (Midnight Commander port for osx) - http://louise.hu/poet/tag/mc/

# Package manager 
  - windows 
    - chocolatey 
  - osx 
    - brew+cask 
  - ubuntu 
    - apt-get
  - centos, redhat, oracle
    - yum

# Virtualization
  - docker
    - containers
      - on windows is running in a VM and depends on Hyper-V (sort of light virtual environment)
  - kubernetes
    - container cluster manager
  - vagrant
    - vm manager and provisioning 
  - virtualbox
    - free virtual machine (not compatible with Hyper-V on Windows)
  - Microsoft Hyper-V (Windows 8/10 Pro only)

# Language 
  - java 
    - jdk8u131 - Java SE Development Kit
      - [~ oracle.com &gt; Technetwork &gt; Java &gt; Javase &gt; Downloads &gt; Jdk8-downloads-2133151 ](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
    - decompilers (JD, Jad, FernFlower, CFR, Procyon)
      - http://jd.benow.ca/
    - profilers
      - jprofile - preffered for hot spots detection
      - yourkit

# Working with API:
  - curl
    - linux: `apt install curl` (ubuntu), `yum install curl` (Redhat, Oracle, Centos)
    - windows: installed with cmder
  - postman - chrome addon
  - SoapUI - https://www.soapui.org/downloads/soapui.html

# Security
- keystore explorer, truststore, keystore, certificates, pki, sign, cacerts - http://keystore-explorer.org/
- openssl

# Launcher
- windows
  - wox - http://getwox.com
- osx
  - built in

# Infrastructure
- network
  - https://portswigger.net/burp/
- servers
  - build
    - github tools- https://github.com/marketplace/
    - travis
    - jenkins
  - code quality
    - codacy
    - codecov
# Colaboration
  - github's wiki
  - slack
  - google drive
  - scm (git)
    - public
    - private
  - others
    - doodle.com - collaborative scheduling
    - roweb static pages

# Creating documentation
- wiki
- google: docs, sheets, slides
- markdown editors
  - https://stackedit.io (also integrates with google drive)
  - https://app.classeur.io
- mindmapping
  - offline
    - Freemind
  - online
    - free
      - http://minditxyz.herokuapp.com
      - https://mind42.com	
      - https://irisdesk.io (collaborative, beta, buggy)
    - free, open source
      - https://app.wisemapping.com/c/maps/3/try (can be installed on premise)
      - http://app.mindmapmaker.org
- diagrams, flowcharts
  - yED - http://www.yworks.com/downloads#yEd
- recording screen
  - https://obsproject.com/
- create logos/business cards (export vectorial image to eps)
  - adobe illustrator (native .ai file)
  - adobe photoshop (native .psd file)

# Specialized
## JSON
- JSON viewer - http://jsonviewer.stack.hu/
- JSON cheatsheet - https://www.cheatography.com/mackan90096/cheat-sheets/json/

## Oracle XML Object types to XSD
- https://it.toolbox.com/blogs/lewiscunningham/generate-xml-schemas-for-your-data-061306
  - `select DBMS_XMLSCHEMA.GENERATESCHEMA( 'HR', 'EMP_DATA' ) from dual` - (!) schema and object are case sensitive