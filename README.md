# PowerShell SHA-256 Hash Checker

A simple PowerShell script that verifies the SHA-256 hash of a downloaded file.
The script automatically detects the current user's Downloads folder on any drive, so you can run it immediately without changing directories or editing paths.

Because PowerShell 5.1 limits certain COM and file access functions in non-administrative sessions, this script must be run with **Administrator privileges** to work correctly.

---

## Features

* Designed for **Windows PowerShell 5.1** and newer
* Automatically detects the logged-in user's Downloads folder (on any drive or profile)
* Accepts either a file name or a full file path
* Compares the file's calculated SHA-256 with a known vendor hash
* Displays a clear **"Verified"** or **"Mismatch"** result
* No installation, renaming, or navigation required

---

## Usage

1. Open **Windows PowerShell as Administrator**

   * Right-click the **Start** button
   * Choose **Windows PowerShell (Admin)**

2. Copy and paste the entire script into the PowerShell window.

3. Press **Enter** to run it.

4. When prompted:

   * Enter the file name (for example, `ExampleInstaller.msi`) or paste the full path
   * Paste the expected SHA-256 hash from the vendor’s website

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

* Must be run in **PowerShell (Admin)** for proper access in version 5.1
* No file navigation or setup is required — the script automatically detects the Downloads folder
* Runs entirely offline — performs no network connections
* Supports only **SHA-256** verification
* Compatible with PowerShell Core (6 and later) — can run without admin privileges

---

## Compatibility

* **Windows PowerShell 5.1** (built into Windows 10 and 11)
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
