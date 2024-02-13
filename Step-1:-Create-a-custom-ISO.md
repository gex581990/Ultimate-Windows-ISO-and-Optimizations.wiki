## First we need to download everything required to make a custom ISO
[NTlite](https://www.ntlite.com/shop)- Tool to make custom Windows ISO's to debloat, customize your OS, alter online images, and remove any reinstalled bloat from an update. It's absolutely worth paying for the home edition, worth everything dollar. You can try the free version but I'm not sure how limited it is.

[My Ntlite config](https://github.com/gex581990/Windows-Optimizations/tree/main/NTLite%20Configs)- My configs were made with the goal of having the most debloated I could make the OS while also keeping compatibility in tact for gaming, general multi-tasking, VM's, and developing tools. Most debloated ISO's or configs are solely focused on gaming and break alot of OS features especially stuff like VM's, dev environments, or even stuff as simply as printing or using headphones. Some ISO's even break the start menu and Appx altogether making things really difficult. So I kept average useful stuff intact, somethings may be disabled but still intact just needing a setting changed. But even on high end systems my custom iso's alone make an enormous difference even before apply all my tweaks.

[A Windows ISO](https://www.microsoft.com/software-download/windows11)- I recommend choosing "English International" for the language cause that alone debloats some of the garbage they try to force on us

[The appraiserres.dll](https://github.com/gex581990/Windows-Optimizations/tree/main/Put%20this%20in%20Windows%2011%20iso%20Source%20folder)-This is an empty dll file meant to replace the one inside a Windows 11 ISO in the Sources folder. This is the newest way to bypass the ridiculous requirements for Windows 11 since Microsoft has mitigated other methods.

`Rufus`- program to put Windows ISO's onto a usb drive. Open up powershell and paste this in it to install it.
```
winget install -e --id Rufus.Rufus
```

Download this whole repository by clicking on the green code button and choosing zip file.



## Creating the ISO
First install Ntlite, when it opens click on Add and choose ISO image then point to the Windows ISO you downloaded. Then mount/load the version of Windows you plan on using (usually Home or Pro). Now import my preset and load it. You can go through and make changes if you are an advanced user but beware there is plenty of things that can break Windows or break something you don't intend to. I recommend just jumping straight to Post Setup. Now add the template "Disable Hibernate" and add the zip file of this repository (otherwise you gotta use  Internet Explorer or Edge to download it). Now create the iso. When it's complete open it like a zip file to see it's contents. Open the "sources" folder and copy over the appraiserres.dll from this repository and replace the old one which then bypasses requirements. If you don't and if your system doesn't meet the requirements you will be stuck in a loop and other methods to bypass requirements won't work.

## Putting Windows ISO on USB Drive
Open Rufus and make sure your USB drive is the device chosen. There are other features and settings on Rufus but they aren't necessary in this case so leave them as is. Now select the ISO you just created and click start and Rufus will then put the ISO on the drive.

Now you a ready to go to Step 2 Installing Windows.
