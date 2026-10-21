# How to install Ants3 using Flatpak

Flatpak is a universal packaging format for Linux that bundles an application with its dependencies, so it installs and runs the same way on any distribution. On Windows, Flatpak applications with a graphical interface, such as Ants3, can be run using Windows Subsystem for Linux (more specifically, WSL 2 with WSLg).

On Ubuntu, the following steps have to be taken:

* Install Flatpak: 
sudo apt install flatpak

* Install dependencies:
flatpak install flathub org.kde.Platform//''6.9 org.kde.Sdk//6.9''
flatpak install flathub io.qt.qtwebengine.BaseApp//6.9

* Download Ants3 package:
new flatpak: https://drive.google.com/file/d/1TRejF3uJY4xenaELi_lFaE-0EX07_8_j/view?usp=sharing

* Install it:
flatpak install --user ./ANTS3-dev-all.flatpak

* Run Ants3:
flatpak run org.lip.ANTS3

Note that in order to be able to use JSROOT, go to MainWindow -> "Global" button -> "Servers" tab -> Clear "JSROOT" text field and start the server