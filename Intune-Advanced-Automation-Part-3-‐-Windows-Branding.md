---

<a name="d8f6z"></a>
### Why, what? Why???
A little bit I honestly have hated Windows 10 visuals, that lockscreen with cave on a beach and dark blue wallpaper (before 1703 or so). Windows 7 had so nice blue solid coloring. <br />I also like the idea of branding Windows to company theme and logos, it gives something new and refreshing feeling when visiting different customers. Especially now when everyone is branding AzureAD and Intune Company Portals. This solution does not enforce graphics for end users, it only brings them as built-in and user is capable to change them - this is a huge difference to existing policies you already have in Group Policy or Intune Configuration Profiles which makes picture links being mandatory and locked.<br />For companies who has high security demands and you worry that your computers should not be recognizable for thieves - make sure you then don't display your domain name at login or your domain name has nothing to do with your organization name.
<a name="EclpV"></a>
### Prerequisites
To get entire workstation, you need;<br />Lockscreen picture - the picture you see first during entering login credentials. For this I recommend to use more graphics but make sure your important logo is not in the center, if you don't want user name and password box to overlay the logo. Contact your HR or marketing department and design and test this well.<br />Wallpaper picture - Also known as background image. For this, you should consider more restrained graphics, because users will see and use it all the time, you don't want to bring them too bright coloring or annoying pictures on entire screen.
<a name="dUG3t"></a>
### The package - how it works and what it does
You need to grab my [PS1 for Device](https://github.com/yannara/Intune/blob/main/Theme_Device.ps1?trk=article-ssr-frontend-pulse_little-text-block) and [PS1 for User](https://github.com/yannara/Intune/blob/main/Theme_User.ps1?trk=article-ssr-frontend-pulse_little-text-block) samples which will;

- Theme_Device.ps1 will copy your lockscreen and wallpaper images to desired location of yours (go see and change the script location).
- Theme_Device.ps1 will set custom lockscreen location for you.
- Theme_User.ps1 will set custom wallpaper location for every user signed in.
- Theme_User.ps1 will alter start menu and taskbar color to match wallpaper color which gives extra nice overall look for desktop
<a name="Vs91l"></a>
### Attention!

- With Windows 11 new nice visual style you might not need this at all, so think this carefully.
- Remember that this will not enforce users to use this branding, they still can change their pictures to their dogs and cats
- I did use previously another solution for Wallpaper to replace C:\Windows\Web\Wallpaper\Windows\img0.jpg with my own image, but it has some downsides. I was lucky to find later that registery key which just changes the pointer location of wallpaper/background.

---

```powershell
#Create new folder for Theme pictures if not exist
New-Item -ItemType directory -Path C:\Yourfolder -ErrorAction SilentlyContinue
#Copy the file to folder
Copy-Item $PSScriptRoot\Your_Lockscreen_v1.0.jpg C:\Yourfolder
Copy-Item $PSScriptRoot\Your_Wallpaper_v1.0.jpg C:\Yourfolder
#Disable Lockscreen to blur
New-Item -Path "Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\System" -ErrorAction SilentlyContinue
New-ItemProperty -Path "Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\System" -Name DisableAcrylicBackgroundOnLogon -Value "1" -PropertyType DWord -Force -ErrorAction SilentlyContinue
#Set Lockscreen location 
New-Item -Path "Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization" -ErrorAction SilentlyContinue
New-ItemProperty -Path "Registry::HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\Personalization" -Name LockScreenImage -Value "C:\Yourfolder\Your_Lockscreen_v1.0.jpg" -PropertyType String -Force -ErrorAction SilentlyContinue
```
```powershell
#Set Custom Wallpaper in use
New-ItemProperty -Path "Registry::HKEY_CURRENT_USER\Control Panel\Desktop" -Name WallPaper -Value " C:\Yourfolder\Your_Wallpaper_v1.0.jpg" -PropertyType String -Force -ErrorAction SilentlyContinue
#Set Taskbar color to match wallpaper (v1.5 v2.8, v4.0)
New-ItemProperty -Path "Registry::HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize" -Name ColorPrevalence -Value "1" -PropertyType DWord -Force
#Automatically pick an color from wallpaper to windows menu (v1.7, v2.1 v2.8)
New-ItemProperty -Path "Registry::HKEY_CURRENT_USER\Control Panel\Desktop" -Name AutoColorization -Value "1" -PropertyType DWord -Force
```
