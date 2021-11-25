## Introduction to SuperPuTTY ##
SuperPuTTY is a Windows application used primarily as a window manager and multi session manager for the [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) SSH Client. It allows you to embed [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) terminal instances inside of a windows form providing a better tabbed interface when multiple connections are used. Additionally SuperPuTTY has support for using [pscp.exe](http://www.chiark.greenend.org.uk/~sgtatham/putty/) to transfer files to and from a remote host. Local terminal sessions can be started with MinTTY, as well as RDP, PowerShell and other terminal applications.

SuperPuTTY does not do any ssh or terminal management itself since PuTTY does an excellent job of this.

### License ###
Licensed under a liberal MIT/X11 License, which allows this program and source code to be used in both commercial and non-commercial applications. Complete text can be found in the [License.txt](https://github.com/jimradford/superputty/blob/master/License.txt) file included with the download.

### System Requirements ###
  * A PC running Windows (XP, Vista, Windows 7, Windows 8, Windows 10, Windows 11)
  * Running under Linux with Mono and or Wine is not supported due to the Windows proprietary hooks required for the application to run properly
  * The Microsoft .NET Framework 4.51 or newer
  * 32 and 64 bit operating systems are supported
  * The [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/) SSH Client

Optional
  * [KiTTY](https://sw.kovidgoyal.net/kitty/) GPU based terminal emulator
  * [Pscp](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) Putty Secure file transfer over SSH
  * [cygterm](https://github.com/yoshinrt/cygterm) Cygwin console
  * [VNC](https://www.realvnc.com/en/connect/download/viewer/) VNC Viewer
  * [RDP](https://docs.microsoft.com/en-us/windows-server/remote/remote-desktop-services/clients/remote-desktop-clients) Remote Desktop Protocol
  * [MinTTY](https://mintty.github.io/) Terminal Emulator for Cygwin
  * [PowerShell](https://docs.microsoft.com/en-us/powershell/) Local Console for Windows

### Quick Start ###

#### Download SuperPuTTY ####
Visit the [Releases](https://github.com/jimradford/superputty/releases) page to download the latest stable version of SuperPuTTY.

Source code can be downloaded from our [Git repository](https://github.com/jimradford/superputty).

More information on the source code and requirements can be found [in our Developers document](Developers.md).

#### Install SuperPuTTY ####
SuperPuTTY as of v1.4.0.7 is available with an installer, look for the file named 
`SuperPuttySetup-vx.x.x.x.msi` where the x's are replaced by the version number on the downloads page. This is the recommended way to install SuperPuTTY for most users.

SuperPuTTY is also available as a portable ZIP file, Simply unzip the files to a chosen location on your local disk. It is recommended to store it in a directory which maintains the version number of SuperPuTTY.  For example, the directory could be named  "C:\SuperPuTTY\SuperPutty-v1.4.0.7".

Depending on the version, the newly extracted files will look something like the following:
```
License.txt       
SuperPutty.exe         
README.txt        
SuperPutty.exe.config  
WeifenLuo.WinFormsUI.Docking.dll
log4net.dll
ReleaseNotes.txt  
SuperPutty.pdb         
themes
```
## Getting Started ##
## SuperPuTTY Interface ##
### Menus and Settings ###
  * **File Menu**
    * **Import Sessions** This allows you to import session configuration information from putty, puttyCM, older versions of SuperPuTTY or files exported by current versions of SuperPuTTY
    * **Export Sessions** Export all sessions currently configured to an .xml file for archival or for importing to another machine running SuperPuTTY
    * **Open Session** Opens a dialog box with a list of your sessions, double clicking on any session will star that session.
    * **Switch Session** Switch focus to another running sessions, can also be configured as a hot-key for switching under the Tools -> Options menu
    * **Edit Sessions in Notepad** Launches notepad with the raw xml session date for manual updates.
    * **Reload Sessions** Reloads the session database
    * **Save Layout** Saves the current window states and open sessions to the currently running Layout configuration
    * **Save Layout As** Saves the current window states and open sessions with a new name

  * **View Menu**
    * **Sessions** Opens the Sessions List Panel
    * **Layouts** Opens the Layouts List Panel
    * **Log Viewer** Opens the Log Viewer
    * **Toolbars**
      * **Quick Connection** Show or Hide the Quick Connection Toolbar
      * **Send Commands** Show or Hide the Send Commands Toolbar
    * **Status Bar** Show or Hide the Status Bar at the bottom of the window
    * **Menu Bar** `[F3]` Show or Hide the Menu Bar
    * **Always On Top** Forces application to stay in the foreground
    * **Fullscreen** `[F11]` Hides all toolbars, panels giving the maximum amount of screen space to any running sessions

  * **Tools Menu**
    * **PuTTY Configuration** Opens the putty configuration dialog allowing you to configure putty settings
    * **Toggle Command Mask** Enables masking characters with a `*` when input is entered into the Send Commands Toolbar
    * **Options** `[F2]` Open the SuperPutty configuration dialog which allows you to configure the behavior of the application
      * **General Tab** General Settings and external file locations
        * putty.exe location (required): The location on the local disk where putty.exe can be found. Alternatively this could be the location of the kitty ssh application
        * pscp.exe location: The location of the pscp.exe program used to transfer files to and from remote hosts
        * mintty.exe location: The location on the local filesystem of the mintty.exe application
        * Settings Folder (required): The local location you wish to store session and layout databases. Also contains the themes folder for customizing session icons.
        * Default Layout: The layout to load when the application starts which will restore any sessions and tab locations
      * **GUI Tab** Graphical user interface specific settings are configured here. Holding your mouse over any field will open a tooltip describing the settings purpose.
         * **Session Tree**
            * Font - Change the default font used in the session tree list
            * Search - Set the session tree search method
               * _CaseSensitive_ Forces searches to be case sensitive
               * _CaseInsensitive_ Forces searches to be non case sensitive
               * Regex Allows using a regular expression when searching for sessions
            * Options: 
               * Expand on Startup forces session tree view to be full expanded when SuperPuTTY opens
               * Show Lines between nodes in session list
               * Show Search allows you to make the search box visible or hidden
         * **Tabs and Docking**
            * Tab Text - Changes how the text on open tabs are displayed
               * Static Forces the tab to display the text specified under the session name
               * Dynamic Allows the terminal window to set the text displayed on the tab
               * Mixed ??
            * Switching - Set the method and order for hotkey switching between tabs
               * Visual: Left to Right, Top to Bottom
               * Open: In the order in which the tabs were opened
               * MRU: Most recently used, similar to ALT+TAB in Windows
            * Other: 
               * Restrict Content to Document Tabs ??
               * Restrict Floating Windows when checked does not allow tabs to be undocked
               * Ask for Confirmation when closing multiple tabs when checked will confirm you want to close open tabs when exiting the application
         * **Session Panel**
            * Enable New Session menu ?? 
         * **File Transfer Options**
            * **Home Directory Prefix** is the default path prepended to the username for remote hosts. For example: if your home directory path is "/home/user/jradford", we only know your username, so that allows you to tell SuperPuTTY where to initially load remote files from.
            * **Root Directory Prefix** is only used when the username is "root", most times it should be simply "/" since root's home directory is generally "/root" on most *nix systems.
         * **Misc**
            * Opacity sets the opacity of the SuperPuTTY application, The lower the number the more visible background windows will be
            * Minimize to Tray when checked forces SuperPuTTY to minimize to the tray area instead of the Windows Task Bar
            * Show Document Icons ??
            * Case Sensitive Search ??
      * **Shortcuts Tab** Here you can define shortcut keys to execute specific pre-defined functions in SuperPuTTY
      * **Advanced Tab** Control advance application settings
  * **Help Menu**
    * **Documentation** Opens the local documentation if installed, otherwise prompts you to load the online documentation (this)
    * **Diagnostics** Useful tools for developers, Log Window Locations will print the location of any open session windows to the log, Kill stray processes will kill any putty.exe instances running
    * **Check for updates** Check for a newer version of the SuperPuTTY application
    * **About SuperPuTTY** Brings up a dialog box with information on the SuperPuTTY application itself

### Hotkeys ###

The SuperPuTTY application allows you to define hotkeys to run a specific predefined task. By Default there are two preset hotkeys:
   * **F2** Open SuperPuTTY Options Dialog
   * **F11** Switch To/From Fullscreen mode

Other Hotkeys (cannot be changed by user)
   * **CTRL+SHIFT+8** Toggle command mask mode
   * **F3** Display or Hide the Menu Bar
   * **CTRL+S** Save current window layout to the active layout

Additional hotkeys can be configured to do certain tasks and can be found in the Tools->Options->Shortcuts menu option.

Predefined Task List
   * **CloseTab** closes the tab currently in focus
   * **NextTab** Causes the next tab to become focused, Order is determined by the order tabs were opened
   * **PrevTab** Causes the previous tab to become focused
   * **Options** Open the SuperPuTTY options dialog box
   * **FullScreen** switch the application to Full Screen Mode
   * **OpenSession**
   * **SwitchSession** Bring up the session selector window
   * **DuplicateSession**
   * **GotoCommandBar** sets the active control to the Command Bar command input field
   * **GotoConnectBar** sets the active control to the Connection bar host input field
   * **FocusActiveSession** resets the focus to the last active session
   * **OpenScriptEditor** open a dialog allowing you to load/save/edit and send the resulting multiline list 
of commands to active session windows
   * **RenameTab** Open a dialog allowing you to rename the active tab

### Windows and Toolbars ###

#### Sessions Toolwindow ####

#### Command Bar ####

If you need to specify a port for your connection, use the format `HOSTNAME:PORT` in the *Host* field.
#### Layout Toolwindow ####

#### Log Viewer ####
This opens a logging window useful for debugging or error reporting

### Command Line Arguments ###
SuperPutty can be started and controlled from the command line. This allows SuperPutty to be started from other applications. Starting _SuperPutty.exe --help_ from a command prompt will open a dialog showing valid command line arguments
### Command Bar ###
The command bar is used to send commands to open sessions. You can also mask any input in this box by enabling Toggle Command Mask `[CTRL+SHIFT+8]` All keystrokes are passed through. 

### File Transfers ###
### Layouts ###
## Scripting ##
A scripting language to automate tasks such as logging in is scheduled to be added to a future release.
### Script Reference ###
Coming Eventually
### Script Examples ###
Coming Eventually
## Logfile Configuration ##
By default SuperPutty is configured to create a logfile in %TEMP%/SuperPutty.log this can be modified or disabled all together by modifying the SuperPutty.exe.config file that is located in the installation folder of SuperPutty. See [Issue 830](https://github.com/jimradford/superputty/issues/830) for some examples. 

## Configuration File / Settings Storage ##
SuperPuTTY's main settings file is by default located where the USERPROFILE environmental variable is pointed. It is called `SuperPuTTY.settings`. You should not directly edit this file but instead use the Tools->Options (**F2** Key) to change settings.

If the SuperPutty.settings file does not exist it will be created in the USERPROFILE directory. It can be moved to the Folder where the SuperPutty.exe is located and will be loaded and saved to that location for a more portable solution.

From a Windows Command Prompt (`cmd.exe`) you can type the following command to view the folder location where the settings are located:

    C:\>echo %USERPROFILE%

Will show something similar to this:

    C:\Users\jradford

For advanced logging settings and application runtime settings there is a file called SuperPutty.exe.config in the application directory that allows runtime configuration of the SuperPuTTY Application. If you are familiar with Log4Net this is where the settings are. This file is for advanced users and in most cases will be left default.

## Passwordless Login via Private Key ##
You can use a private key to securely login to a remote device such as a server, router or switch without having to enter a password.

1. Use the [PuttyGen.exe](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) application to generate a public/private keypair
1. Click the Generate button and follow the instructions on the screen to generate a public and private keypair.
1. Optionally Set a passphrase by entering it in the Key passphrase field, and the confirm passphrase field (Note, if you do this you will be required to enter the passphrase every time you attempt to use this key to login to a remote device for added security).
1. Click the Save public key button and save the public key to a file on your computer.
1. Click the Save private key button and save the private key in a secure location on your computer. *Note: anyone with access to this file will be able to use it to gain access to any devices where you have installed the public key as described below.

### Install your Public Key on a Unix host ###
1. edit / create a file `~/.ssh/authorized_keys`
1. Add a single line to the file "`ssh-rsa <the string of your key>`"

Note: The Key typically starts with **AAAA** and ends with **==**. So the line you added might look something like the following: 
`ssh-rsa AAAAB3NzaC1yc2EAAAABJQAAAQEAz9P7Wi4HPWdB0zKY/E4b/ePJu408WzN/eW+BcUY0nUWMiHUDfHQyOUBCFtw/XwlQln6n9CKAF9fp8Xv6jqfqqicYvdUqzui/lflRBFZL+2Msg8M0tBni4uFfbfspRJD1fRL/LR8z0o9Cvt0cHitXZWpBie+b2+bknenL+Dy3KdevDtZSVTWO2zlHEht84TacaoslPSYrZUtIn5MMi3JWchZzsx5PF52XJCxq9hx7u3HUUKcJllOmoCQxLJeg3EDW04oHpNAmnh2bjTP8pCxRqJX9Tj+wJWy5SEhculEV1mJ+D1pbN5UgVe7Y2dgSM4eL0fX2rkBzs2fGHY6srxwW9Q==`

### Install your Public Key on a Cisco Router ###

### Configure your SuperPuTTY Session to use the private key ###
1. Create a new session, or edit an existing session
1. For the Login Username put the login username of the account on the remote device you will be logging into. If you leave this blank, the private key will still work, however you will be required to enter the correct username under which the public key is installed.
1. under Extra Arguments: `-i path\to\private_key.ppk` (the private key you saved in a previous step).

## Known Issues ##
  * Conflict with TeamViewer's QuickConnect Feature ([Issue 309](https://github.com/jimradford/superputty/issues/309))
> > "This issue is being caused by TeamViewer's QuickConnect feature that adds an additional button to every windows toolbar for easy sharing. Adding putty.exe to exception list under the advanced settings solves the problem for me." ([phil.pav](https://code.google.com/p/superputty/issues/detail?id=309#c5))

  * Click the Issues button on the top toolbar for other bug reports from users and developers

## External Articles ##
  * Using SuperPuTTY with [GNS3](http://www.gns3.com/) Video https://www.youtube.com/watch?v=ftl-daekJ8c
