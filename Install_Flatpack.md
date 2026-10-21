# How to install Ants3 using Flatpak

> [!NOTE]
> **Experimental feature:** Ants3 is now available as a Flatpak package, making installation quick and simple.

> [!NOTE]
> **Version note:** The Flatpak package may not always include the latest Ants3 release. For the newest features and fixes, build Ants3 from source.

Flatpak is a universal packaging format for Linux that bundles an application with its dependencies, so it installs and runs the same way on any distribution.

On Windows, Flatpak applications with a graphical interface, such as Ants3, can be run using the Windows Subsystem for Linux (more specifically, WSL 2 with WSLg).

## Installation on Ubuntu

### 1. Install Flatpak

```bash
sudo apt install flatpak
```

### 2. Install dependencies

```bash
flatpak install flathub org.kde.Platform//''6.9 org.kde.Sdk//6.9''
flatpak install flathub io.qt.qtwebengine.BaseApp//6.9
```
Note that only Step 1 should be conducted as a superuser (sudo)!

### 3. Download the Ants3 package

Download the Flatpak file: [ANTS3-dev-all.flatpak](https://drive.google.com/file/d/1TRejF3uJY4xenaELi_lFaE-0EX07_8_j/view?usp=sharing) (~1.7 Gb)

### 4. Install Ants3

Run this from the folder containing the downloaded file:

```bash
flatpak install --user ./ANTS3-dev-all.flatpak
```

### 5. Run Ants3

```bash
flatpak run org.lip.ANTS3
```

### Using JSROOT

To use JSROOT, do the following in Ants3:

1. IN GUI, open MainWindow
2. Click the Global button
3. Go to the Servers tab
4. Important! Clear the JSROOT text field, otherwise JSROOT will try to update, resulting in a block.
5. Start the server (ckick on the checkbox)

## Installation on Windows (via WSL)

Ants3 has a graphical interface, so it requires **WSL 2 with WSLg**. WSLg is included in current versions of Windows 10 and 11.

### 1. Install WSL 2

Open PowerShell **as Administrator** and run:

```powershell
wsl --install
```

Restart your computer when prompted. This installs WSL 2 and Ubuntu by default. For details, see Microsoft's [WSL installation guide](https://learn.microsoft.com/windows/wsl/install).

### 2. Open Ubuntu

Start **Ubuntu** from the Start menu and create a username and password when asked.

### 3. Follow the Ubuntu steps

Inside the Ubuntu terminal, follow all steps from [Installation on Ubuntu](#installation-on-ubuntu) above, from installing Flatpak to running Ants3.

The Ants3 window will appear on your Windows desktop.

### Additional notes

If WSL is already installed, wsl --install may only list available distributions. In that case users can run wsl --install -d Ubuntu.

Flatpak may need a WSL restart after installation. If flatpak run fails, running wsl --shutdown in PowerShell and reopening Ubuntu usually fixes it.

---

Flatpack package of Ants3 is developed and maintained by Francisco Neves (University of Coimbra / LIP-Coimbra)