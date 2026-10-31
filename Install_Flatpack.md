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

Note that only Step 1 should be conducted as a superuser (no "sudo" and not running "sudo su" for the following steps!)

### 2. Enable the Flathub repository for Flatpak

```bash
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

### 3. Install dependencies

```bash
flatpak install flathub org.kde.Platform//''6.9 org.kde.Sdk//6.9''
flatpak install flathub io.qt.qtwebengine.BaseApp//6.9
```
### 4. Download the Ants3 package

Download the Flatpak file: [ANTS3-dev-2.1.0.flatpak](https://drive.google.com/file/d/1PPg0WtR22axQkqJu4eIi4AxJqeiA1_v-/view?usp=drive_link) (~1.7 Gb)

### 5. Install Ants3

Run this from the folder containing the downloaded file:

```bash
flatpak install --user ./ANTS3-dev-2.1.0.flatpak
```

### 6. Run Ants3

```bash
flatpak run org.lip.ANTS3
```

### If you plan to use JSROOT for high-quality visualisation of the geometry

After starting Ants3, do the following:

1. On the MainWindow, click the "Global" button (close to the center of the window)
3. Go to the "Servers" tab
4. Clear the "JSROOT" text field (otherwise JSROOT will try to auto-update, resulting in a block)
5. Start the server by clicking on the "Run ROOT HTTP server" checkbox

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