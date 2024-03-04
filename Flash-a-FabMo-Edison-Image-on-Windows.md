_This document describe the steps for flashing a stock FabMo image on your machine. Please read and follow carefully the next instructions._

**/!\ This Operation will erase any apps you had installed, and reinstall stock settings.**

#Requirements
What you will need to perform the update:
- a Computer Running Windows
- the latest **`1.8.0`** FabMo image file available **[here](https://drive.google.com/file/d/0B5S7sMQs5whAbVZaQlRKUTdlTTg/view?usp=drive_link&resourcekey=0-NgPTOeW6D_4iLR6WPWLLLw)**
- your FabMo card  
![fabmo_card](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/fabmo_card.jpg)
- a short micro USB type A cable (the same as almost every Smartphone/Camera/Tablet have. Smaller than 1ft/30cm would be great)  
![usb_cable1](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/usb_cable1.jpg)
![usb_cable2](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/usb_cable2.jpg)

# Instructions
1. First,If you haven't done it yet, Take out the FabMo card of your machine. Unplug your machine from the power , and open the electronic enclosure.
  Remove the controller card from the interface board, and unplug the ribbon cable, and the USB cables.  
![fabmo_card_assembled](https://drive.google.com/file/d/0B5S7sMQs5whAbVZaQlRKUTdlTTg/view?usp=drive_link&resourcekey=0-NgPTOeW6D_4iLR6WPWLLLw)

2. Your card should now looks like that :  
![fabmo_card](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/fabmo_card.jpg)  

3. plug your short USB cable into the controller card port labelled "OTG"  
![otg_plug](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/otg_plug.jpg)  

_**/!\** if this is the first time you are flashing the image on your computer, you need to install the drivers. to do so, download the driver [HERE](http://downloadmirror.intel.com/24909/eng/IntelEdisonDriverSetup1.2.1.exe), install it and plug the usb cable on your computer, wait a minute, and remove it. you can now continue this tutorial._

4. **DO NOT PLUG INTO YOUR COMPUTER YET !** Wait until we tell you to do so.

5. Make sure you downloaded the FabMo image mentionned in the Requirement section on top of this post.

6. Unzip the FabMo image  
![unzip](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/unzip.png)  


7. Go to the folder named "toFlash_Win"

8. double click the "flash.bat" file.  
![flash_file](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/flash_file.png)  

  a black window should appear and display theses information :  
![console_start](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/console_start.png)  


9. Now plug the FabMo Card into your computer. The script will automatically find your card and flash it. It should start displaying the process of the flash.  
![console_flashing](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/console_flashing.png)  
The operation can take up to 5 minutes. the window will display a success message at the end of the process:   
![console_done](https://github.com/ShopBotTools/FabMo-Engine/wiki/images/image_flashing/console_done.png)

10. When It's done please wait two minutes for the tool to reconfigure itself.  

11. Unplug your Card, plug the ribon cable and usb cables back and put it back in your machine.

**Well done !** you're all set up !