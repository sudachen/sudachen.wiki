# Install PwoerShell

**Question**

How to install pwoershell fast and yeasy

**Answer**

Simplest way is to download last release from the https://github.com/PowerShell/PowerShell/releases and extract. You also need add folder where ps is extracted to the PATH environment.

Be aware it doesn't contain main folder and extracts all exactly to the extracting location.

# WARNING: Unable to find module repositories.

**Problem**

Get-PSRepository says there is no repositories

**Solution**

Run `Register-PSRepository -Default`   
It installs default nuget repositoy

