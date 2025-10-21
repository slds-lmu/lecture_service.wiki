# Lecture Service Setup Guide for Windows with WSL

This guide provides step-by-step instructions for setting up the lecture service environment on Windows using WSL (Windows Subsystem for Linux).

## Prerequisites

- Windows 10/11 with WSL capability
- Administrator access to your Windows machine
- Internet connection

## Step 1: Install WSL

1. Open PowerShell as Administrator
2. Enable WSL feature:
   ```powershell
   wsl --install
   ```
3. Restart your computer when prompted

## Step 2: Install Ubuntu WSL Distribution

The `wsl --install` command automatically installs Ubuntu as the default distribution. However, if you need to install Ubuntu specifically or if the automatic installation didn't work:

1. **Check available distributions**:
   ```powershell
   wsl --list --online
   ```

2. **Install Ubuntu specifically**:
   ```powershell
   wsl --install -d Ubuntu
   ```

3. **If installation hangs at 0.0%**, try downloading first:
   ```powershell
   wsl --install --web-download -d Ubuntu
   ```

4. **Set Ubuntu as default** (if not already):
   ```powershell
   wsl --set-default Ubuntu
   ```

### Alternative: Manual Installation (if Microsoft Store is not accessible)

If you cannot access the Microsoft Store, you can manually install Ubuntu using the official Microsoft download links:

1. **Download Ubuntu from Microsoft's official links**:
   - Visit: https://learn.microsoft.com/en-us/windows/wsl/install-manual#downloading-distributions
   - Download Ubuntu (x64, arm64) or your preferred Ubuntu version to your Downloads folder
   - This will download an `.appx` file (e.g., `Ubuntu2204-221101.AppxBundle`)

2. **Convert Appx to tar.gz and import**:
   - Rename the `.appx` file to `.zip`:
     ```powershell
     Copy-Item "Ubuntu2204-221101.AppxBundle" "Ubuntu2204-221101.zip"
     ```
   
   - Extract the AppxBundle:
     ```powershell
     Expand-Archive -Path "Ubuntu2204-221101.zip" -DestinationPath "Ubuntu2204-extracted"
     ```
   
   - Extract the main Ubuntu package:
     ```powershell
     Copy-Item "Ubuntu2204-extracted\Ubuntu_2204.1.7.0_x64.appx" "Ubuntu_2204.1.7.0_x64.zip"
     Expand-Archive -Path "Ubuntu_2204.1.7.0_x64.zip" -DestinationPath "Ubuntu-final"
     ```
   
   - Import into WSL:
     ```powershell
     wsl --import Ubuntu C:\WSL\Ubuntu "C:\Users\[YOUR_USERNAME]\Downloads\Ubuntu-final\install.tar.gz"
     ```

4. **Set Ubuntu as default**:
   ```powershell
   wsl --set-default Ubuntu
   ```

## Step 3: Create a Regular User Account

1. Start WSL Ubuntu:
   ```powershell
   wsl
   ```

2. Create a new user (replace `username` with your preferred username):
   ```bash
   adduser username
   ```
   - Enter a password when prompted
   - Fill in user information or press Enter for defaults

3. Add the user to sudo group:
   ```bash
   usermod -aG sudo username
   ```

4. Switch to the new user:
   ```bash
   su - username
   ```

## Step 4: Install R using rig

1. Install rig (R installer):
   ```bash
   curl -Ls https://github.com/r-lib/rig/releases/download/latest/rig-linux-$(arch)-latest.tar.gz | sudo tar xz -C /usr/local
   ```

2. Install R using rig:
   ```bash
   rig add release
   ```
   - Enter your password when prompted
   - This installs the latest R version

3. Verify R installation:
   ```bash
   R --version
   rig list
   ```

## Step 5: Clone the Lecture Service Repository

**Note**: Only follow steps 2-3 if you haven't already cloned the repository. If you already have the lecture_service repository, simply navigate to its location and skip the cloning.

1. Navigate to your preferred directory for git repositories:
   ```bash
   cd /mnt/c/Users/[YOUR_USERNAME]/[YOUR_DIRECTORY]
   ```
   (Replace `[YOUR_DIRECTORY]` with your chosen folder, e.g., `Documents`, `Projects`, `Git`, etc.)

2. Clone the repository:
   ```bash
   git clone https://github.com/slds-lmu/lecture_service.git
   ```

3. Navigate to the repository:
   ```bash
   cd lecture_service
   ```

## Step 6: Install R Dependencies

1. Install R packages:
   ```bash
   Rscript scripts/install_r_deps.R
   ```

2. Install TinyTeX for LaTeX support:
   ```bash
   Rscript -e "tinytex::install_tinytex()"
   ```

## Step 7: Configure TinyTeX PATH

1. Add TinyTeX to your PATH:
   ```bash
   echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
   ```

2. Reload your shell configuration:
   ```bash
   source ~/.bashrc
   ```

3. Verify TinyTeX is accessible:
   ```bash
   tlmgr --version
   ```

## Step 8: Test the Installation

1. Run the make install command:
   ```bash
   make install
   ```

2. If you encounter PATH issues, you can also run:
   ```bash
   PATH="$HOME/bin:$PATH" make install
   ```

## Step 9: Verify Everything Works

1. Start R:
   ```bash
   R
   ```

2. Test the lese package:
   ```r
   library(lese)
   ```

## Troubleshooting

### Issue: "tlmgr: command not found"
**Solution**: Make sure TinyTeX is in your PATH:
```bash
export PATH="$HOME/bin:$PATH"
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
```

### Issue: "sudo: password required"
**Solution**: Make sure you're using the correct password for your user account.

### Issue: "find: 'lecture_*/slides/*': No such file or directory"
**Solution**: This is normal if you haven't cloned lecture repositories yet. The make install command will still work for the main installation.

### Issue: Permission denied errors
**Solution**: Make sure you're running commands as your regular user, not as root.

## Support

If you encounter issues not covered in this guide, refer to:
- [Lecture Service Wiki](https://github.com/slds-lmu/lecture_service/wiki)
- [R rig documentation](https://github.com/r-lib/rig)
- [TinyTeX documentation](https://yihui.org/tinytex/)
- [Microsoft WSL Installation Guide](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Microsoft WSL Basic Commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)

---

**Note**: Replace `[YOUR_USERNAME]` with your actual Windows username throughout this guide.
