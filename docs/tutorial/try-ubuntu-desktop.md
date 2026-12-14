---
myst:
  html_meta:
    description: Try Ubuntu Desktop 26.04 LTS from a USB stick on your computer without making any permanent changes.
sequential_nav: both
---

```{tags} Introduction
```

(try-ubuntu-desktop)=
# Try Ubuntu Desktop

:::{important}
This page will be moved to its new home in the Ubuntu OS documentation in early 2027. Please update your bookmark to point to the [new version of this page](https://ubuntu.com/os/docs/latest/tutorial/try-ubuntu-desktop).
:::

In this tutorial, you'll try Ubuntu Desktop 26.04 LTS on your computer without making any permanent changes. Ubuntu Desktop will run from a USB drive and your data will be safe.


What you’ll need:

* A laptop or PC.

* A flash drive, 8GB or above recommended.


## Will Ubuntu work on my computer?

You can test Ubuntu from a USB drive on any computer to see if it works.

You can also try to find your computer on the [Ubuntu certified hardware](https://ubuntu.com/certified?q=&category=Laptop&category=Desktop&limit=20) page. These devices have been tested and confirmed to work well with Ubuntu.

```{include} /reuse/apple-silicon-disclaimer.txt
```

For guidance on installing Ubuntu on platforms based on architectures other than x86 (including **ARM** or **RISC-V** boards, such as **Raspberry Pi**), see {external+hw:doc}`index`.


<!--
The docs/reuse/boot-ubuntu-from-usb.txt file is reused between the live system tutorial and the installation tutorial.
-->
:::{include} /reuse/boot-ubuntu-from-usb.txt
:::


## Follow the installer

The Ubuntu Desktop installer opens. We'll use it to set a couple of options. Then we'll close it without installing anything on your computer.

1. Choose your language.

    ![The Choose your language page](/images/installer/choose-your-language.png)

1. Select any accessibility settings that your require.

    ![The Accessibility page](/images/installer/accessibility.png)

1. Select your keyboard layout.

    ![The Keyboard layout page](/images/installer/keyboard-layout.png)

1. Connect to your network.

    This allows Ubuntu to download updates and third party drivers, such as NVIDIA graphics drivers, during installation.

    It also allows you to use a web browser in the Ubuntu preview.

    ![The Internet connection page](/images/installer/internet-connection.png)

    The network connection is optional. If you can't connect, the Ubuntu preview will still work.

8. The installer gives you the choice to try or install Ubuntu.

    Click {guilabel}`Try Ubuntu` so that you can preview Ubuntu without making any changes to your PC.

    ![The Try or install Ubuntu page](/images/installer/try-or-install-ubuntu.png)


## Test the Ubuntu preview

The installer closes. Use the preview to test if your hardware works correctly with Ubuntu.

Note that this preview of Ubuntu only uses open-source drivers. If your hardware requires proprietary drivers, such as for NVIDIA graphics cards, they are missing in this environment. You can enable them during the Ubuntu installation or later.

Look around the interface. Try out how Ubuntu is controlled. See what applications are available.


## Install Ubuntu or return to your system

If you decide to install Ubuntu, return to the installer menu at any time by clicking the {guilabel}`Install Ubuntu` shortcut on the desktop. See {ref}`install-ubuntu-desktop` to proceed with the installation. If you have any data on your computer that you want to keep, make sure to {ref}`back up your data <installation-back-up-your-data>` first.

When you're done testing Ubuntu and you don't want to install it, you can reboot the computer and return to your regular system:

1. Click the menu in the upper right corner of the screen on the top bar.

1. Click the power button.

1. Select {guilabel}`Restart` and confirm.

1. Ubuntu asks you to remove your USB flash drive from the device. Once you’ve done this, press {guilabel}`Enter`.

    ![The Remove the installation medium prompt](/images/installer/remove-the-installation-medium.png)

1. Your computer restarts and loads your regular system.
