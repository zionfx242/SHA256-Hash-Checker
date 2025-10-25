# PowerShell SHA-256 Hash Checker

A safe and simple PowerShell script that verifies the SHA-256 hash of a downloaded file.
The script automatically detects the current user's Downloads folder (on any drive) and allows you to type the file name and expected hash for quick verification.

Because PowerShell 5.1 limits certain COM and file access functions in non-administrative sessions, this script must be run with **Administrator privileges** to work correctly.

---

## Features

* Designed for **Windows PowerShell 5.1** and newer
* Automatically detects the logged-in user's Downloads folder (even on alternate drives or network-mapped profiles)
* Allows either a file name or full file path input
* Compares the file's calculated SHA-256 with a known vendor hash
* Displays a clear **"Verified"** or **"Mismatch"** result

---

## Setup Instructions

1. Download the script as a `.txt` file (for example, `Verify-Hash.txt`).

2. Rename it to:

   ```
   Verify-Hash.ps1
   ```

   (Right-click the file → Rename → change `.txt` to `.ps1`)

3. Right-click **Start** → select **Windows PowerShell (Admin)**.

4. Navigate to the folder where the script is saved (usually Downloads):

   ```powershell
   cd $env:USERPROFILE\Downloads
   ```

5. Run the script:

   ```powershell
   .\Verify-Hash.ps1
   ```

6. When prompted:

   * Enter the file name (for example, `ExampleInstaller.msi`) or paste the full path.
   * Paste the expected SHA-256 hash from the vendor's website.

**Example:**

```
Enter the file name (e.g. setup.msi) OR a full path: ExampleInstaller.msi
Enter the expected SHA256 hash: ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890
```

**Output:**

```
File:     C:\Users\ExampleUser\Downloads\ExampleInstaller.msi
Expected: ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890
Actual:   ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890ABC123DEF4567890

Hash verified successfully — file is authentic.
```

---

## Notes

* Run PowerShell **as Administrator** for full functionality in version 5.1.
* The script operates entirely offline; it performs no network requests.
* Supports only **SHA-256** verification for file integrity.
* If only a file name is given, the script will recursively search under your Downloads folder.
* PowerShell Core (6 and later) can run this script without administrator privileges.

---

## Compatibility

* **Windows PowerShell 5.1** (Windows 10/11 built-in)
* **PowerShell Core 6+** (cross-platform version, `pwsh`)
* Works on both **32-bit** and **64-bit** systems

---

## License

This project is licensed under the **MIT Non-Commercial License (MIT-NC)**.
See the [LICENSE](LICENSE) file for details.

---

## Credits

Developed by **Zion Godet**
For educational and IT administrative use — safe, read-only PowerShell scripting.