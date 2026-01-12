# **Installation and Troubleshooting - CrealityPrint (Flatpak)**

This guide will help you install and troubleshoot **CrealityPrint** (Flatpak version) on your Linux system (tested on Ubuntu 24.04.3 LTS and CrealityPrint V7.0).

## **Step 1: Installing CrealityPrint via Flatpak**

### 1.1. **Prerequisites**

Ensure you have **Flatpak** installed on your system. If you do not have Flatpak installed, use the command below to install it:

* **On Ubuntu/Debian and derivatives**:
```bash
sudo apt update
sudo apt install flatpak

```


* **On Fedora**:
```bash
sudo dnf install flatpak

```


* **On Arch Linux**:
```bash
sudo pacman -S flatpak

```



### 1.2. **Install CrealityPrint**

After installing Flatpak, download the latest `.flatpak` file for **CrealityPrint**:

1. Download the **CrealityPrint-Linux-flatpak_VX.X.X-Release_x86_64.flatpak** file from the official page or a trusted source.
2. Install the file with the command:
```bash
flatpak install --user /path/to/CrealityPrint-Linux-flatpak_VX.X.X-Release_x86_64.flatpak

```



Replace `/path/to/CrealityPrint-Linux-flatpak_VX.X.X-Release_x86_64.flatpak` with the actual location where you downloaded the file.

---

## **Step 2: Common Troubleshooting**

During the installation or execution of CrealityPrint, you may encounter some common errors related to GTK and Flatpak execution. Here are some solutions to fix these issues.

### 2.1. **Error: Failed to load module "canberra-gtk-module"**

This error occurs when the system cannot load the GTK sound-related module. To fix this, install the necessary GTK packages:

1. **Install the missing packages:**
* **For Debian/Ubuntu-based distributions**:
```bash
sudo apt install libcanberra-gtk-module libcanberra-gtk3-module

```


* **For Fedora/Red Hat-based distributions**:
```bash
sudo dnf install libcanberra-gtk3

```


* **For Arch Linux**:
```bash
sudo pacman -S libcanberra

```





This step will resolve the "Failed to load module 'canberra-gtk-module'" error.

---

### 2.2. **Error: "gtk_window_resize: assertion 'height > 0' failed"**

This error is related to window resizing and may be caused by a graphical interface (GTK) issue or incompatibility with the **Wayland** display server.

**Solution:**

1. **Force the application to run using X11** (if you are using Wayland):
Run the command below to run **CrealityPrint** using the **X11** display server, which may fix interface errors:
```bash
WAYLAND_DISPLAY= flatpak run io.github.crealityofficial.CrealityPrint

```


2. **Install additional GTK dependencies**:
If the problem persists, try installing or updating the necessary GTK libraries:
```bash
sudo apt install libgtk-3-0 libglib2.0-0

```



---

### 2.3. **Error: "gtk_cell_layout_get_cells: assertion 'GTK_IS_CELL_LAYOUT (cell_layout)' failed"**

This error usually occurs due to a graphical interface layout issue, which can be fixed by installing GTK packages and checking system permissions.

**Solution:**

1. **Check Flatpak permissions**:
If the application does not have sufficient permissions to access important directories, you can grant additional permissions with the following command:
```bash
flatpak override --user --filesystem=home io.github.crealityofficial.CrealityPrint

```


This ensures that **CrealityPrint** has full access to the home directory.
2. **Reinstall the Flatpak**:
If the problem continues, try reinstalling **CrealityPrint** using Flatpak:
```bash
flatpak uninstall io.github.crealityofficial.CrealityPrint
flatpak install --user /path/to/CrealityPrint-Linux-flatpak_VX.X.X-Release_x86_64.flatpak

```



---

### 2.4. **Errors related to `runtime org.gnome.Platform/x86_64/47**`

If you encounter the error **"requires runtime org.gnome.Platform/x86_64/47"** when trying to run the application, it indicates that the necessary **GNOME runtime** is not installed.

**Solution:**

1. **Install the GNOME runtime**:
You can install the necessary **GNOME runtime** with the command below:
```bash
flatpak install flathub org.gnome.Platform/x86_64/47

```


2. After installing the runtime, try running the application again:
```bash
flatpak run io.github.crealityofficial.CrealityPrint

```



---

## **Step 3: Running CrealityPrint**

After resolving the issues, you can run **CrealityPrint** with the following command:

```bash
flatpak run io.github.crealityofficial.CrealityPrint

```

If the application was installed correctly, it should start without issues.

---

## **Step 4: Uninstalling CrealityPrint (if necessary)**

If, for any reason, you need to uninstall **CrealityPrint**, you can do so with the following command:

```bash
flatpak uninstall io.github.crealityofficial.CrealityPrint

```

This will remove the application and its associated files.

---