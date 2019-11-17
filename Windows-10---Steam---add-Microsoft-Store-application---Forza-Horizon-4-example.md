There are many tutorials how to add any application to the Steam client. Here I will summarize steps that worked for me, and it should for most of the Microsoft Store apps. This is an easy version how to identify and setup it (not for programmers). You may need to manually hit enter after application closes to return to the steam client.

Here I will use Forza Horizon 4 game as an example.

# 1. Identify application details
## 1. Open list of applications
1. Win+R and type:
1. `shell:AppsFolder`
1. press enter

That should bring your Menu folder with various apps and files listed in the Windows Explorer window.

## 2. Create shortcut (you can remove it later)
1. Choose your application (Forza Horizon 4 in my case)
1. Right click on it
1. From context menu choose "create shortcut"
1. When prompted, press Yes

In the desired folder (most likely Desktop) you will have a shortcut to the Forza Horizon 4.

## 3. Identify package name
1. Navigate to the folder with the shortcut
1. Right click on it
1. From context menu choose "Properties" 
1. Note down "Target element"
In my case it is something that starts with "Microsoft.SunriseBaseGame..."

## 4. Get starting point in your application
1. Hit Win+R
1. Type
`powershell`
1. Press enter
1. In new (blue) window type following command:
 `Get-AppxPackage -Name "Microsoft.SunriseBaseGame*" | Select {$_.PackageFamilyName  + "!" + (Get-AppxPackageManifest $_).Package.Applications.Application.Id }`
1. Press enter and copy last line returned by the command, in my case it is:
`Microsoft.SunriseBaseGame_8wekyb3d8bbwe!SunriseReleaseFinal`

Important notes:
* -Name parameter is double quoted string
* -Name may contain partial match (stars for wildcards)
* "Microsoft.SunriseBaseGame*" can be changed to any other application
* This example assumes that there is only one starting point in the application, there are rare cases where there are multiple of those (not covered by this article).

# 2. Create batch file
1. On disk create text file
1. Name it with an extension of ".bat", i.e. file name would be `start_fh4.bat`
1. In the notepad you need to enter following lines, save it and close it:

`echo off`

`cls`

`cmd /r start "" "shell:appsFolder\Microsoft.SunriseBaseGame_8wekyb3d8bbwe!SunriseReleaseFinal"`

`pause`

Important notes:
* First line contains `echo off` turns off command print (results are still visible)
* Second line contains `cls` that clears the screen (just nice to have)
* Third line runs another command line:
    * Switch "/r" closes this command after evaluation of the other command, otherwise process would hang in the inner command
    * "start" standard windows command to run different applications
    * Last string is a path to the shell application Folder (system folder alias), and starting string that we have from previous point
* Command "pause" is required to keep window open (Steam step)

# 3. Registering your application in Steam
1. Open the Steam client
1. Select on "Add non-Steam game..." (place and navigation to this menu differs a version to version of the Steam client)
1. On the new window, select "Browse"
1. On the new window:

    * In address bar please select path to your Windows System32 Directory (typically under system variable `%windir%\System32` )
    * select cmd.exe

5. By default cmd app would be selected, click to add selected and close the window
5. Navigate to your game library and select the newly added cmd
5. Right click on the cmd and select Properties from context menu
5. In the new window, change options to:
    * First one (name): to what ever you want, i.e. Start Forza Horizon 4
    * You can change the icon (must be from .exe file)
    * Click on advanced and in the new window type /K and path_to_the_batch_file, for example `/K "D:\FH4\forza.bat"`

# 4. Known Issues
## 1. Controllers not working properly on SteamLink

After you start your game you may need to reconnect controller to the PC rather than using connected to the SteamLink or use separate ones (i.e. Wheel connected to PC and controller to the SteamLink).

## 2. High-resolution screen and SteamLink performance issues

When your game setups graphics mode differently to the Steam games, then you may identify performance lag (i.e. high quality, 4K image is being sent to the SteamLink instead of tailored down). Workaround for it is to change the screen resolution before you start you application and change it back after game ends. To use that you can tune your script, example using QRES (links: [Binary](https://www.softpedia.com/get/Multimedia/Video/Other-VIDEO-Tools/QRes.shtml)  [Sources](https://sourceforge.net/projects/qres/files/latest/download)) application below.

`echo off`

`cls`

`qres /x:1920 /y:1080`

`cmd /r start "" "shell:appsFolder\Microsoft.SunriseBaseGame_8wekyb3d8bbwe!SunriseReleaseFinal"`

`pause`

`qres /x:3000 /y:2000`

