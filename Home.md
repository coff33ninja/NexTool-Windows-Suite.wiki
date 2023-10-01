# NexTool GUI Application Wiki

## Overview

NexTool is a powerful GUI application developed to simplify the setup, configuration, and management of various software utilities. With intuitive navigation and an extensive feature set, NexTool offers a seamless experience from start to finish.

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Initial Setup using PowerShell](#Initial-Setup-using-PowerShell)
- [NexTool Installation Script](#nextool-installation-script)
- [Usage Guide](#usage-guide)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)
- [Closing Notes](#closing-notes)
- [Contributing](#contributing)

## Features

- **Centralized Dashboard:** Access all functionalities from a unified interface.
- **Software Management:** Streamlined installations for popular software utilities.
- **System Configuration:** Advanced configuration options for networking and security.
- **Maintenance Tools:** Comprehensive set of tools for system upkeep and optimization.
- **Real-time System Information:** View essential system details right from the main dashboard.
- **In-built Terminal:** Get live updates and feedback through the embedded terminal.

## Setup Instructions

### Prerequisites

1. PowerShell with elevated privileges (Run as Administrator).
2. Active internet connection to download required packages and tools.
3. Ensure execution policies allow the script to run. You can set this with: `Set-ExecutionPolicy RemoteSigned`.

## Initial Setup using PowerShell

The PowerShell script automates the environment setup, ensuring that NexTool and its dependencies are correctly installed and configured for use on a Windows system. Here's a quick breakdown of the steps:

1. **Logging**: Sets up transcript logging and rotates old logs.
2. **Environment Preparation**: Checks for required flags and execution policies.
3. **Directory Setup and Permissions**: Ensures certain directories exist and have necessary permissions.
4. **Package Management**: Checks and installs several tools using Chocolatey and other download methods.
5. **Environment Reset**: Refreshes the environment variables post installations.
6. **Python Package Installation**: Upgrades pip and installs necessary Python packages.
7. **Winget Compatibility Check**: Checks if the current Windows version is compatible with `winget`.
8. **NexTool Download**: Attempts to download `NexTool.py` from several sources.
9. **NexTool Execution**: Runs the `NexTool.py` using Python.
10. **Cleanup**: Post execution, it cleans up certain directories.
11. **Execution Policy Reset**: Resets the execution policies to default post-script execution.

### Installation Steps

1. There are multiple ways to execute the setup script:

   a. **Directly from the Web**:

      Execute the following command in an elevated PowerShell window:

      Method 1 - Using net.webclient for downloading and executing
      ```powershell
      iex (new-object net.webclient).DownloadString('https://raw.githubusercontent.com/coff33ninja/NexTool-Windows-Suite/master/AdminLaunchOption.ps1')
      ```

      Method 2 - Using Invoke-WebRequest with its alias iwr 
      ```powershell
      iwr -useb https://raw.githubusercontent.com/coff33ninja/NexTool-Windows-Suite/master/AdminLaunchOption.ps1 | iex
      ```

      Method 3 - Using Invoke-RestMethod with its alias irm 
      ```powershell
      irm https://raw.githubusercontent.com/coff33ninja/NexTool-Windows-Suite/master/AdminLaunchOption.ps1 | iex
      ```

   b. **Local Execution**:

      - Download the provided PowerShell script (`NexTool-Setup.ps1`).
      - Right-click on the downloaded file and choose "Run with PowerShell".

3. The script will automatically handle the setup:
   - It checks and installs Chocolatey if not present.
   - Installs or updates essential tools like `aria2`, `wget`, `curl`, and `powershell-core`.
   - Ensures Python is installed and sets up required Python packages.
   - Downloads and sets up Winget if not present.
   - Downloads the NexTool Python script and prepares it for execution.

4. After the script execution completes, it will launch the `NexTool.py` Python script.

**Note**: The script creates temporary directories (`C:\NexTool` & `C:\PS`) during its operation, which will be cleared out once the setup is complete.

For users who prefer an executable, a `PS2EXE` version of the script is available in the [Releases](https://github.com/coff33ninja/NexTool-Windows-Suite/releases) section of our GitHub repository.

For issues during installation, refer to the "Feedback & Issues" section and report any problems you encounter.


### Navigating the Dashboard

1. **Main Menu**: Here, you'll find categories like `System`, `Configuration`, `Software Management`, `Maintenance`, and more. Clicking on each category will take you to its sub-menu.
2. **Sub-Menu**: Depending on the main menu item selected, you'll see a list of related functionalities. Some options might lead to a further detailed sub-menu.
3. **Action Execution**: Select the desired utility or configuration option to initiate the process. Real-time updates will be displayed in the terminal.

### Troubleshooting

- **Issue**: NexTool hangs at "Executing action for Office Installations."
  - **Solution**: Ensure a stable internet connection. Restart the application and try again.

(More troubleshooting scenarios will be added once more issues are opened.)

## FAQ

- **Q**: What operating systems does NexTool support?
  - **A**: NexTool is primarily designed for Windows operating systems.

- **Q**: How can I request additional functionalities or report issues?
  - **A**: Please raise an issue or feature request on our GitHub repository.

## Closing Notes

As the NexTool package continues to evolve and receive updates, rest assured that this wiki will be meticulously maintained to reflect those changes. It's worth noting that the insights and refinements made to NexTool stem from real-world applications — every test, every tweak, and every adjustment has been influenced by hands-on experiences with real devices. This commitment to practicality and relevance ensures that as issues are encountered in real-world scenarios, they are addressed promptly, making NexTool ever more robust and dependable. Your feedback and engagement are invaluable in this journey.

## Contributing

We value contributions! If you'd like to help improve NexTool:

1. Fork the repository.
2. Make your changes or improvements.
3. Submit a pull request.
"""