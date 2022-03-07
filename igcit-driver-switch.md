### IGCIT Driver Switch

[[/images/igcit-driver-switch2.png|IGCIT Driver Switch UI]]

#### Requirements
* A recent version of Windows (64bit)
* Powershell
* 6th+ generation Intel GPU
* Compressed ( _**.zip**_ ) Intel driver packages

#### How to use

**Note**: If _**Powershell**_ is disabled in your OS, you must enable it to use this application.

_**Note 2:**_ This program requires Admin rights!

_**Note 3:**_ If you load a driver version higher than the one currently installed, the new driver will replace it

_**Note 4:**_ Downgrades will not replace your installed driver and you can switch back with the **Restore** button

_**Note 5:**_ Make sure undervolt and similar changes to your OS are not applied when loading a driver!

**Load a driver:**

* Unpack _**IGCIT Driver Switch**_ in your favorite location
* Place your _**Intel drivers**_ packages ( _**.zip**_ ) in _**intel_drivers**_ folder
* Run _**IGCIT Driver Switch**_
* Select a driver version from the list
* Click _**Load Driver**_ to load the selected driver
* Say _**Yes**_, to create a _**System Restore Point**_, when asked, if you want to restore your OS to a working state if something goes wrong
* Wait for _**Success**_ message ( _**your screen may turn black for a few seconds**_ )

Currently loaded driver is unpacked in _**igcit_drv_tmp**_ folder.


**Restore your driver:**

* Run _**IGCIT Driver Switch**_
* Click _**Restore Driver**_ to restore your driver to the one installed in your OS
* Wait for _**Success**_ message ( _**your screen may turn black for a few seconds**_ )


### FAQs

> **Q:**
> 
> HELP! My screen is black and even a reboot did not fix it!!
> 
> **A:**
> 
> You must restore Windows to a previous state.
> 
> A bootable Windows 10 installation media may be required for this!
> 
> If you created a System Restore Point, when asked, you will find _**IGCIT Driver Switch restore point**_


> **Q:**
>
> The application is not working properly, i have errors or other issues
>
> **A:**
>
> Open an issue and explain your problem.
>
> **Do not use a template for this!**
