### IGCIT Driver Switch

[[/images/igcitdrvswitch-ui.png|IGCIT Driver Switch UI]]


This tool aims to make easier to test multiple driver versions for regressions/issues


#### Requirements
* Windows 10 1909 or higher / Windows 11
* 7th generation Intel GPU or above (legacy, Xe, Arc)

#### How to use

_**Note:**_ This program requires Admin rights for drivers restore and load operations

_**Note 2:**_ If you load a driver version higher than the one currently installed, the new driver will replace it

_**Note 3:**_ Downgrades will not replace your installed driver and you can switch back with the **Restore driver** button (in some cases, multiple loads in sequence may overwrite your installed driver with the loaded one)

**Load a driver:**

* Place your _**Intel drivers**_ packages ( _**.exe**_ ) in _**intel_drivers**_ folder
* Run _**IGCIT Driver Switch**_
* Select a driver version from the list
* Click _**Load Driver**_ to load the selected driver ( _**your screen may flicker during the operation**_ )

Currently loaded driver is unpacked in _**extracted_tmp**_ folder.


**Restore your driver:**

* Run _**IGCIT Driver Switch**_
* Click _**Restore Driver**_ to restore your driver to the one installed in your OS ( _**your screen may turn black for a few seconds**_ )


### FAQs

> **Q:**
> 
> My screen is black!
> 
> **A:**
> 
> Detach and re-attach your HDMI/DP/Other video cable, or if the problem persists, reboot in safe mode, uninstall the driver with DDU and perform a clean install

> **Q:**
>
> The application is not working properly, i have errors or other issues
>
> **A:**
>
> Open an issue and explain your problem.
>
> **Do not use a template for this!**
