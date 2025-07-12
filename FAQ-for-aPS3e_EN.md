FAQ

 General Questions

 1. Where is the game? I downloaded aPS3e, but I can't find the games!
> aPS3e is only an emulator, it does not come with any games. You must provide your own legally obtained game files.

 2. aPS3e supports those file formats?
> Currently you can backup your PS3 game discs to PKG/ISO or folder formats, all of which are supported by aPS3e. Please note that you can only backup your purchased PS3 games, any other actions are against copyright laws.

 3.Where can I get PS3 games in PKG/ISO or folder format.
> You must legally own the PS3 game in order to make a digital copy of this game. aPS3e can only run legal copies of the game. So if you find a game at NoPayStation that you do not own, please do not download it.

 4. Where can I get PS3 firmware?
> You have to own your own PS3 console to dump it yourself, if you need technical support you can search for "ps3 firmware" for help.

 5. Where can I get third party drivers?
>  Please search "turnip vulkan driver" in google.

 6. What is the difference between aPS3e and aPS3e Premium?
> There is currently no difference between the two except for the icon. Maybe there will be changes in the future.

 7. Is there a difference between the apk version on github and the Google version?
> There is no difference between the APK version and the aPS3e on the Play Store, and there won't be any difference in the future. The APK version is provided only to serve users who cannot use the Play Store.

 8. My antivirus engine reports that the aPS3e APK has a virus!
> If your APK is from an unknown source, beware. Be sure to get the aPS3e app from the Google Play Store or the address provided on the official website https://aenu.cc/aps3e/. Any other domains (e.g. aps3e.org aps3e.com, aps3eapk.com ...etc.) are irrelevant to us. In particular, we have received reports that aPS3e is misreported by ikarus, and we are still following up on this issue, but all antivirus software except ikarus is working fine. If you have any doubts, you can stop using aPS3e temporarily until the problem is fixed. Again, aPS3e is open source and has passed the strict audit of Google Play Store, it is a legal and safe free app.

 9. Does aPS3e have ads?
> There is no version of aPS3e that contains ads. If the aPS3e you downloaded displays ads, please delete it, as it has been hacked. Apart from voluntary donations for aPS3e Premium, there are no paid options for the aPS3e project.


***


 Use related

 1. I can't install the firmware / aPS3e can't find my firmware! I must have downloaded it!
> Rename the firmware you obtained to " PS3UPDAT.PUP" and use the main menu > Install Firmware > Point to PS3UPDAT.PUP.

 2.How to install third party driver?
> Main menu, Settings > Video Settings > (at the bottom of the menu) Vulkan > tick "Use Custom Driver" > "Custom Driver Library Path" to select the driver file.

 3. Why is my "Use custom driver" option not ticked?
> Unfortunately, your hardware does not support third-party drivers. The only solution is to replace the hardware.

 4. PKG does not run after installation!
> You may also need to install the RAP file (Main Menu:Install RAP/PKG file). It is also possible that the game is not yet supported, please be patient.

 5. How do I run the game in ISO format?
> Place the ISO file in a directory. Open main menu>Set iso directory>Select the directory where the ISO file is located>Main menu:Refresh list>Run the game.The ISO game may need to be installed, or converted if it is an undecrypted ISO. Refer to 6.

 6.As soon as I run my ISO file, it says Undecrypted Unable to Support.
> If you have a legal copy, you can try to use a conversion tool to convert the ISO to folder format, please search for yourself.

 7.Where do I put the folder format game?
> Place the games in folder format into the Android\data\aenu.aps3e\files\aps3e\config\games directory, and run it when the game icon appears after the Main Menu: Refresh List.

 8.How to use the game upgrade and DLC?
> Currently, games in PKG and folder format support direct installation of PKG upgrades or DLC. games in ISO format do not support installation of DLC or upgrades at this time.

 9.How to use cheats?
> Currently aPS3e doesn't support cheats. We will add this feature as soon as possible.

 10.How to use real-time save/load?
> Currently, aPS3e only supports in-game save/load and does not support real-time save/load.

 11.There are missing characters in the system UI display.
> Please use custom font. Main Menu, Settings > Other Settings > (bottom of menu) Font File Selection > Custom > Point to the location of the font file.

 12. Does aPS3e support joysticks?
> aPS3e supports external gamepad, if you find that the buttons are not automatically recognised by aPS3e, you can enter the "Main Menu: Key Mapping" to set it.

 13.How to add custom settings for games?
 > Long press the game in the game selection interface, a pop-up menu will appear, edit the custom configuration.



***


 Error related

 1. I can't run aPS3e! It's not that I can't run the game, but I can't run the emulator itself.
 > This issue only occurs on some Snapdragon 6xx devices, so please wait for a solution as the developer does not have any devices on hand for testing.

 2. When I run the game it gets stuck at buffer completion and I can't continue.
>  This issue only occurs on armv9/armv9.2 architectures (except for Snapdragon 8E) and requires a change in the settings to
 Core settings> use LLVM CPU, just select cortex-x1 or cortex-a55.

 3. The game runs very slowly, how can I run it smoothly?
>  The current Android hardware is not good enough to run the big games on PS3 smoothly, if you want to improve the game performance, you can try to change different third-party drivers, or repeatedly fine-tune the settings of aPS3e. If these means have no effect, then you can only update your hardware or wait for future updates.


 4. aPS3e can't running *** game/crashes while running, please solve it!
>  Ok, please be patient and wait for a subsequent update to detect any improvements. If you have time, please submit your findings at https://github.com/aenu1/aps3e/issues. Note, please be sure to submit your hardware information, Android version, aPS3e version, 3rd party driver version, and the name or number of the game. Without the above information, we will not be able to look further into the bug you submitted and the issue will be closed.

 5. I would like to add *** features!
>  Please go to https://github.com/aenu1/aps3e/issues to submit your suggestion. We are limited in our ability to accommodate them right away, but there may be an opportunity.

 6. aPS3e in the Play Store shows incompatibility with my device, help me!
> You can try to install the APK version from github, https://github.com/aenu1/aps3e/releases. attentation, Google will automatically determine whether your hardware meets the minimum requirements of aPS3e, and the probability is that your device will not be able to run aPS3e properly.

 7.I saw many videos that aPS3e can run a certain game, but my phone can't? What is the best hardware to run aPS3e?
> Currently there are a lot of GPU bugs on mobile, please use a custom driver or wait for a later solution.

 8. After update from Playstore, the games I used to be able to play no longer work properly!
> You can uninstall the Playstore version, obtain the old version of the apk from github, and wait for future updates.