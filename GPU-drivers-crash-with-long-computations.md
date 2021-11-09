## GPU drivers crash with long computations


_This wiki page describes a workaround that is applicable to all GPU vendors._

Quote from [Adobe Substance 3D Painter docs](https://substance3d.adobe.com/documentation/spdoc/gpu-drivers-crash-with-long-computations-tdr-crash-128745489.html)

> ### Why does the GPU driver crash ?
> In order to prevent any rendering or GPU computation from locking up the system, the Windows operating system kills the GPU driver whenever a rendering takes more than a few seconds. When the driver is killed, the application using it crashes automatically. It is not possible to know how long a rendering task or a computation may take (it depends on the GPU, the drivers, the OS, the mesh size, the texture size, etc.), therefore it is not possible to put a limit on how much the computer should process and avoid the crash from the application level.
>
> On Windows there is a registry key specifying how long the OS should wait before killing the GPU driver. Application are not authorized to modify this setting directly, this procedure has to be done manually.
>
> For more information consult the [official documentation](https://docs.microsoft.com/en-us/windows-hardware/drivers/display/tdr-registry-keys).


Here are two methods to edit **TDR** values.

### 1. IGCIT Helper

Download latest version of **IGCIT Helper** from [Releases](https://github.com/IGCIT/Intel-GPU-Community-Issue-Tracker-IGCIT/releases/latest)

Open **Tools** menu and click **Edit TDR delay values**

![](images/tdrDelayWrkrnd/helpertdrset.jpg)

Change **TdrDelay** and **TdrDdiDelay** value and click **Apply changes**

(_60 is a recommended value, you are free to change that to whatever you need_)

![](images/tdrDelayWrkrnd/helpertdrform.jpg)

Click **Yes** to reboot your system and apply the changes

![](images/tdrDelayWrkrnd/helpertdrrbt.jpg)

### 2. Manually edit Windows registry values

### - If you are using a non-admin Windows account:

Open Windows start menu

![](images/startBtn.jpg)

Type **regedit** and **Run as administrator**

![](images/regeditadmin.jpg)

(screenshot courtesy of Hyatice)

### - If you are using a standard Windows account:

Right click **Windows start button**

![](images/startBtn.jpg)

Open **Run**

![](images/run.jpg)

Type **regedit** and click **Ok**

![](images/tdrDelayWrkrnd/regeditrun.jpg)

---

Go to **HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\GraphicsDrivers**

![](images/tdrDelayWrkrnd/gfxdrvreg.jpg)

If it does not exist, create a new **DWORD** value and name it **TdrDelay**

![](images/tdrDelayWrkrnd/createdword.jpg)

![](images/tdrDelayWrkrnd/tdrkey.jpg)

If it does not exit, create a new **DWORD** value and name it **TdrDdiDelay**

![](images/tdrDelayWrkrnd/createdword.jpg)

![](images/tdrDelayWrkrnd/tdrddikey.jpg)

Edit **TdrDelay** and **TdrDdiDelay** values, change the **Base** to **decimal** and set **60** as value (_60 is a recommended value, you are free to change that to whatever you need_)

![](images/tdrDelayWrkrnd/tdr60.jpg)

![](images/tdrDelayWrkrnd/tdrddi60.jpg)

This is how it should looks like now

![](images/tdrDelayWrkrnd/tdrkeys60.jpg)

**A reboot is now required to apply the changes**


> ### FAQs
>
> **Q:** How do i reset **TdrDelay** and **TdrDdiDelay** to their default?
>
> **A:** You can either:
> * set **TdrDelay** to **2** and **TdrDdiDelay** to **5**
> * or delete **TdrDelay** and **TdrDdiDelay** registry keys


### Credits

* [Saracchini](https://github.com/Saracchini) for finding this
* Abobe for _TDR crash_ documentation page
