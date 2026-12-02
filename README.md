# Disclaimer

- Windows Sandbox is not available for the home versions of Windows 10 or 11.

- This guide uses images off a Windows 11 operating system and does have any reference images for Windows 10. The commands provided will work on Windows 10.

# Check for your system requirements

### Command-line Interface (CLI) 

Copy and paste this command in either PowerShell or Command Prompt:

```
systeminfo | findstr /B /C:"OS Name" /B /C:"OS Version"
```

The result should show a row that has contains the operating system version.

```
OS Name:                       Microsoft Windows 11 Pro
```

### Graphical user interface (GUI)

You can either right click the Windows logo in the task bar or type up settings in search to get to the settings app. 

Once in the settings app on the left hand side there is a button called 'System' then you go to 'Activation'.

Use the images below as reference points to help.

![Settings](./Settings.png)

![Windows 11 Pro](./Windows%2011%20Pro.png)


# How to get to the Windows Features menu

After confirming what version of the Windows Operating System you are running. Type the following in the search button:
```
Turn Windows features on or off
```

A list will appear containing many enabled/disable features in your Windows operating system. You will need to locate "Windows Sandbox" and ensure the box on the left side of it is either blue or been ticked.

After enabling Windows Sandbox you will need to restart your system.

![Task Bar](./Task%20Bar.png)

![Windows Features](./Windows%20Features.png)

# Testing if Windows Sandbox is on your system

To test Windows Sandbox is installed go to the search bar and type
```
Windows Sandbox
```

The default configuration should have 4gb (4096mb) ram and has no features like protected client or a file path to your system.

![Default](./Default.png)

# How to configure an .wsb file for your Windows Sandbox

Open notepad and copy and paste:
```
<Configuration>

</Configuration>
```

Your changes have to be within the opening/closing tags

To explore the many different configuration you can create please go to the link below:

https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file

Ensure the file is saved as <kbd>.wsb</kbd>

# How to use your configuration

The way to open your configuration is by finding the <kbd>.wsb</kbd> file and press open with and select 'Windows Sandbox'.

![Open](./Open.png)


# My configuration 

Below is a file location you can give to Sandbox, however your files names may not be the same or in the same storage device.

```
<Configuration>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>C:\Sandbox config\Files for sb</HostFolder>
      <SandboxFolder>C:\Files</SandboxFolder>
      <ReadOnly>false</ReadOnly>
    </MappedFolder>
  </MappedFolders>
</Configuration>
```

**Note: this is not in the custom configuration below**

[Press here for a custom configuration](https://github.com/CharlesCS0/Windows-Sandbox-Guide)

# Links

My configuration - https://github.com/CharlesCS0/Windows-Sandbox-Guide

Microsoft - System Requirements - https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-install

Microsoft - Enable/Disable/change features - https://learn.microsoft.com/en-us/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-configure-using-wsb-file

Video - https://www.youtube.com/watch?v=v7crnKhSLws
