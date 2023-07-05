# How to generate Intel System Support Utility report

Download latest version of **Intel System Support Utility** from [here](https://www.intel.com/content/www/us/en/download/18377/25293/intel-system-support-utility-for-windows.html).

Run **ssu.exe** and check **Everything**

![](images/ssu/ssuEverything.jpg)

Click **Scan**

![](images/ssu/ssuscan.jpg)

Wait for it to finish

![](images/ssu/ssuwait.jpg)

Click **Next**

![](images/ssu/ssureview.jpg)

Click **Save**

![](images/ssu/ssusave.jpg)

Give it a name, select the output folder and click **Save**

![](images/ssu/ssusavetodisk.jpg)

![](images/ssu/ssureportfile.jpg)

## Anonymize SSU report

The following data will be removed:

 * MAC addresses
 * IP Addresses
 * Machine ID
 * Machine name
 * Your username
 * Network Name/Profile
 * Serial Numbers

---

Download latest **IGCIT Helper** release from [here](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/releases)

Go to **Tools**, in **SSU report** section, click **Anonymize**

![](images/ssu/ssuanon.png)

Select the SSU output file you generated in previous steps

If no errors occur, you will see a success message

Anonymized report is written to the same directory of your SSU report

![](images/ssu/ssuanonoutf.png)

Upload this file to your issue

_It is recommended to make sure no sensitive data is still present before uploading!_

