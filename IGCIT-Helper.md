### IGCIT Helper

![](/images/igcithelper/IGCITHelperScr.png)

**IGCIT Helper** is small utility to easily extract all the required device information to submit an issue in **IGCIT**.

Download latest release [here](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/releases/latest).

You can use the copy button to copy a value and paste it in your issue, or you can take a screenshot of _IGCIT Helper_ window thanks to the option found in **Export information** menu, and upload the generated .png image to your issue.

_IGCIT Helper_ generated images have the following name:

**IGCITHelper_deviceInfo-_timestamp_.png**

Example: _IGCITHelper_deviceInfo-637561091612341293.png_

The image will be generated **in the same directory of _IGCIT Helper_ executable**, so make sure you have enough permissions to write a file in that location.

---

## Tools Menu

### Enable small memory dumps

IGCIT Helper makes it easy to enable Windows _Small memory dump_ feature.

Click **Enable Small Memory Dumps** under **Tools**

![](/images/igcithelper/IGCITHelperToolsMdump.jpg)

Since this operation requires Admin rights, Windows will ask you to grant more privileges to IGCIT Helper.

Press **Yes** to run _IGCIT Helper_ as Admin.

If you don't have an active pagefile or it is too small, _IGCIT Helper_ will ask you to set automatic pagefile.

![](/images/igcithelper/igcitHelperEnablePagefile.png)

Press **Yes** to enable automatic pagefile.

**Please note that if you have a more advanced pagefile configuration, you will have to manually edit your configuration and then proceede, since IGCIT Helper has no support for this case**

Once done, _IGCIT Helper_ will ask you to reboot your device to apply the changes.

![](/images/igcithelper/igcitHelperEnableMdumpReboot.png)

### Edit TDR delay values

![](/images/igcithelper/IGCITHelperToolsTDR.jpg)

see [GPU drivers crash with long computations](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/wiki/GPU-drivers-crash-with-long-computations) for more info.
