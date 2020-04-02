## The Problem

The CForth embedded targets - ESP8266, ESP32, various ARM chips, etc - are set up to use Linux-style "Makefile" build environments.  If you are running Linux, everything is fine.  But what if you need to build under Windows?

There are several Linux-under-Windows solutions, all of which can be made to work with some amount of effort.  I'll outline them and then tell you which one I use.

* **Run Linux in a virtual machine**.  You can run Linux in a virtualization environment like VMware or VirtualBox.  This works fine, but there are some annoyances. It can be tricky to setup the virtualization environment.  Sharing files between the host filesystem and the virtualized Linux filesystem is possible, but each different VM environment has its own way of doing it and maintaining that setup can be a pain.  Starting up the VM can take awhile. The VM can be a resource hog.
* **Use MinGW/MSYS or Cygwin** That works too, but setting up it up and maintaining it can be irritating. I used to use that approach, and I ended up having several different installations for compiling different targets.  It was hard to keep track of which MinGW installation worked for which target.
* **Use Docker** You can run a Linux image inside Docker. In many respect this is largely equivalent to the VM case, but with an added layer on top of it, so Docker suffers from all of the problems of a VM and adds some of its own.  If you are already using Docker for something else, this might be a good approach because you already know how to deal with Docker's special challenges (a whole new set of commands to manage Docker, problems with persistence of files created in the Docker environment, techniques to access host files, etc). One special Docker problem is that it can't access USB serial ports, so to download compiled images to embedded targets, you have to use a separate command from outside the Docker environment.
* **Use WSL** WSL - i.e. Windows Subsystem for Linux - is Microsoft's attempt to make nice with the Linux community.  They have done a pretty good job of it.  WSL lets you run a Linux distro under Windows, but in an efficient manner. Instead of running a Linux kernel inside a container, Linux application programs make the usual Linux kernel system calls to the WSL layer and they get translated into Windows services.  There are similar mappings to Windows filesystem services with decent performance. There are a few things that don't quite work, but most things do work, reasonably fast. Startup is essentially instantaneous.  When you first open a WSL shell, boom, it comes right up.  And it doesn't chew up a lot of memory like VMs and containers do.  You do have to install a Linux distro inside the WSL system, but the process is streamlined and it pretty much Just Works.

## Residual Problems with WSL

WSL does not fully support arbitrary USB devices - but it does support USB serial ports, so you can compile CForth for embedded targets and then download over a serial port, all in the same environment.  I.e. your Makefile can have a "compile and download" target.  Under WSL, USB serial ports have names like /dev/ttyS2, so if your target device is connected to Windows COM2, WSL sees it as /dev/ttyS2.  This feature seems to work well.

The remaining problem is that WSL does not directly support 32-bit Linux executables (but there is a solution, see below). When you are cross-compiling CForth for an embedded target, the C compilation is generally not a problem because gcc cross compilers that are 64-bit executables are readily available - and in fact the norm these days.  The issue is that the CForth build process involves not only C compilation of a target executable, but also an intermediate step that builds a Forth dictionary image.  For 32-bit embedded systems, that dictionary image has 32-bit cells.  To build the dictionary, a 32-bit Forth system that runs on the host is created, then it loads Forth code into its dictionary, then writes that out to a file that is bound to the embedded target kernel.

Since WSL cannot directly run 32-bit binaries, this would be a deal breaker, but fortunately there is a way around it...

## The Fix

The way to trick WSL into running 32-bit binaries is to use qemu - a program that emulates the instruction sets of many different processors.  You might think that this is going right back to the problems with virtualization, but it turns out that, in practice, the qemu trick works great with none of the annoyances of full system-level virtualization.  The only program that runs under qemu is the 32-bit host Forth that creates the dictionary image.  That program is small, and since it is just extending a Forth dictionary which is inherently a very fast process, the run time for this substep is insignificant - less than half a second. qemu can be hooked into the Linux "binfmt" system so you don't have to do anything special to run the 32-bit executable - you just type its name the same as with any other app. The Makefiles just work.

## The Recipe

Here's how to [set up WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) .  I use the Debian distro because it has all I want and not much unnecessary stuff (Ubuntu is good too, but it includes a lot of desktop/UI stuff that you don't need when you already have Windows GUI stuff).

After you have set that up, you can use the usual "sudo apt install ..." recipes to add whatever packages you end up needing.  To get the qemu stuff setup so you can run the 32-bit Forth to create target dictionaries, do this inside WSL:

`sudo apt update`
`sudo apt install qemu-user-static`
`sudo update-binfmts --install i386 /usr/bin/qemu-i386-static \`
 `--magic '\x7fELF\x01\x01\x01\x03\x00\x00\x00\x00\x00\x00\x00\x00\x03\x00\x03\x00\x01\x00\x00\x00' \`
 `--mask '\xff\xff\xff\xff\xff\xff\xff\xfc\xff\xff\xff\xff\xff\xff\xff\xff\xf8\xff\xff\xff\xff\xff\xff\xff'`
`sudo service binfmt-support start`
`sudo dpkg --add-architecture i386`
`sudo apt update`
`sudo apt install -y libc6:i386 libncurses5:i386 libstdc++6:i386 zlib1g:i386 zlib1g-dev:i386`

The instructions for setting up qemu came from [](https://thesofproject.github.io/latest/developer_guides/tech/compile_wsl.html) .  Many thanks to the "Sound Open Firmware" project for providing those instructions.  (Sound Open Firmware has no relation to the Open Firmware software that I developed; it's just a coincidence.)